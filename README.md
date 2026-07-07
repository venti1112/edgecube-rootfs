# edgecube-rootfs

为 [EdgeCube](https://github.com/venti1112/EdgeCube) 构建 proot 容器用的 Linux rootfs。
利用 GitHub Actions 在 x86 runner 上交叉构建 arm64 Debian rootfs，预装原版 OpenJDK，
产物为 `rootfs.tar.zst`，可直接导入 EdgeCube。

## 为什么需要这个仓库

EdgeCube 的 proot 集成需要一个含原版（未打补丁）OpenJDK 的 Linux rootfs 来绕开
Android JRE 兼容性问题。tiny-computer/images 提供的现成 rootfs 不预装 Java，
在手机上进 shell 装 Java 又慢又费流量。本仓库在 CI 上预制好含 Java 的 rootfs，
下载即可用。

## 使用方法

### 触发构建

1. Fork 本仓库（或直接在本仓库操作）
2. 进入 GitHub 仓库的 **Actions** 标签页
3. 选择 **Build rootfs** workflow
4. 点击 **Run workflow**，选择 OpenJDK 版本（17 或 21，默认 21）
5. 等待构建完成（约 5-10 分钟）

### 下载产物

- **手动触发**：构建完成后，在对应 Actions 运行页面底部的 **Artifacts** 区域
  下载 `edgecube-rootfs-jdkXX-arm64-YYYYMMDD.tar.zst`
- **Release 版本**：推送 `v*` 格式的 tag（如 `git tag v1 && git push origin v1`）
  会自动构建并发布到 Releases 页面

### 导入 EdgeCube

1. 把下载的 `.tar.zst` 传到手机
2. 打开 EdgeCube → 管理 → 运行环境
3. 点击「导入 rootfs.tar.zst」，选择该文件
4. 导入后在服务器页运行环境选「proot（原版 Java）」即可

## 产物说明

统一基于 Debian trixie（当前 testing，将成下个稳定版；glibc/工具链最新）。

| 文件 | JDK 来源 | 说明 |
| --- | --- | --- |
| `edgecube-rootfs-jdk8-arm64-*.tar.zst` | Adoptium Temurin 8 | trixie 仓库不含 JDK 8 |
| `edgecube-rootfs-jdk11-arm64-*.tar.zst` | Adoptium Temurin 11 | trixie 仓库不含 JDK 11 |
| `edgecube-rootfs-jdk17-arm64-*.tar.zst` | Debian openjdk-17-jre-headless | 原生包 |
| `edgecube-rootfs-jdk21-arm64-*.tar.zst` | Debian openjdk-21-jre-headless | 原生包 |
| `edgecube-rootfs-jdk25-arm64-*.tar.zst` | Debian openjdk-25-jre-headless | 原生包 |

- 架构：arm64 (aarch64)
- 打包格式：zstd 压缩的 tar
- 已排除 `dev`/`proc`/`sys` 伪文件系统目录（proot 启动时自动 bind）
- 已清理 apt 缓存与临时文件，体积约 200-300 MB
- 预装 `locales` 并生成 `zh_CN.UTF-8`，默认中文环境

**为什么 JDK 8/11 用 Adoptium？**

Debian trixie 仓库只提供 JDK 17/21/25。JDK 8/11 用 Adoptium Temurin 的
arm64 预编译二进制（适配新 glibc）。不在 jessie/buster 上构建是因为
jessie 的 glibc 2.19 在 qemu-user-static 下 ldconfig 会段错误，
buster 的 archive.debian.org 签名密钥已失效。统一用 trixie 保证了
base 版本最新，且避开了老 Debian 的所有兼容性问题。

## 本地构建（可选）

需要 Linux 环境（含 WSL）与 root 权限：

```bash
sudo apt install -y debootstrap qemu-user-static zstd debian-archive-keyring
sudo docker run --rm --privileged multiarch/qemu-user-static --reset -p yes

JAVA=21
[ "$JAVA" = "17" ] && SUITE=bookworm || SUITE=trixie
[ ! -f /usr/share/debootstrap/scripts/trixie ] && sudo ln -sf sid /usr/share/debootstrap/scripts/trixie

sudo debootstrap --arch=arm64 --foreign "$SUITE" rootfs http://deb.debian.org/debian
sudo cp /usr/bin/qemu-aarch64-static rootfs/usr/bin/
sudo chroot rootfs /debootstrap/debootstrap --second-stage
sudo cp /etc/resolv.conf rootfs/etc/resolv.conf
sudo chroot rootfs apt-get update
sudo chroot rootfs apt-get install -y "openjdk-${JAVA}-jre-headless"
sudo chroot rootfs apt-get clean
sudo rm -rf rootfs/var/lib/apt/lists/* rootfs/tmp/* rootfs/usr/bin/qemu-aarch64-static rootfs/etc/resolv.conf

sudo tar -C rootfs --exclude=dev --exclude=proc --exclude=sys -I zstd -cpf rootfs.tar.zst .
```

## 技术细节

- **跨架构构建**：x86 runner 上跑 arm64 rootfs 靠 `qemu-user-static` + `binfmt_misc`
  注册（通过 `multiarch/qemu-user-static` docker 镜像一键注册）
- **debootstrap 两阶段**：`--foreign` 解包第一阶段，chroot 内 `--second-stage`
  完成第二阶段配置
- **Java 版本与 Debian 版本对应**：JDK 17 用 Bookworm（稳定），JDK 21 用 Trixie
  （testing，原生含 openjdk-21）
- **不预装桌面环境**：EdgeCube 只要命令行，rootfs 保持最小体积
