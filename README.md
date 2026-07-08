# edgecube-rootfs

为 [EdgeCube](https://github.com/venti1112/EdgeCube) 构建 proot 容器用的 Linux rootfs。
利用 GitHub Actions 在 x86 runner 上交叉构建 arm64 Debian rootfs，预装多种运行时环境
（Java / PHP / Node / Python，或不含运行时的纯容器），产物为 `rootfs.tar.zst`，可直接导入 EdgeCube。

## 为什么需要这个仓库

EdgeCube 的 proot 集成需要一个 Linux rootfs 来绕开 Android JRE 兼容性问题。
本仓库在 CI 上预制好含不同运行时的 rootfs，下载即可用。每个 rootfs 根目录包含
`edgecube-rootfs.json` 元数据清单，声明环境类型与主程序路径，EdgeCube 导入时
直接读取清单，不再扫描文件系统。

## 支持的环境类型

| envType | 运行时 | 主程序路径 | serverFileHint | 说明 |
| --- | --- | --- | --- | --- |
| `java` | OpenJDK 8/11/17/21/25 | `/usr/bin/java` | `.jar` | JDK 17/21/25 用 Debian 原生包；8/11 用 Adoptium Temurin |
| `php` | PHP CLI | `/usr/bin/php` | `.phar` | Debian 仓库 `php-cli` |
| `node` | Node.js | `/usr/bin/node` | `.js` | Debian 仓库 `nodejs` |
| `python` | Python 3 | `/usr/bin/python3` | `.py` | Debian 仓库 `python3` |
| `generic` | 无（纯容器） | （空） | （空） | 仅基础系统，用户须手动填写启动命令 |

没有 `edgecube-rootfs.json` 的 rootfs 也视为 `generic` 纯容器。

## 元数据清单格式（edgecube-rootfs.json）

每个 rootfs 根目录包含 `edgecube-rootfs.json`，格式如下：

```json
{
  "formatVersion": 2,
  "envType": "java",
  "envName": "OpenJDK 21",
  "envVersionName": "21.0.5+11",
  "envMainBin": "/usr/bin/java",
  "envArgs": ["-jar"],
  "serverFileHint": ".jar",
  "description": "Debian trixie arm64 rootfs with OpenJDK 21",
  "buildDate": "20260101"
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `formatVersion` | number | 清单格式版本，当前为 `2` |
| `envType` | string | 环境类型：`java` / `php` / `node` / `python` / `generic` |
| `envName` | string | 展示名（如 `OpenJDK 21`），用于 UI 显示 |
| `envVersionName` | string | 运行时版本字符串（如 `21.0.5+11`），由 CI 自动检测 |
| `envMainBin` | string | 环境主程序的容器内绝对路径（如 `/usr/bin/java`）；`generic` 时为空串 |
| `envArgs` | string[] | 主程序固定前缀参数（如 Java 的 `["-jar"]`）；`generic` 时为空数组 |
| `serverFileHint` | string | 服务端文件扩展名提示（如 `.jar`、`.phar`），供 UI 筛选文件 |
| `description` | string | 人类可读描述 |
| `buildDate` | string | 构建日期（`YYYYMMDD`） |

EdgeCube 导入 rootfs 时读取该清单：
- `envMainBin` 非空：按元数据启动主程序，追加 `envArgs` + 用户传入的参数
- `envMainBin` 为空或清单缺失：视为纯容器，要求用户在实例配置中手动填写完整启动命令

## 使用方法

### 触发构建

1. Fork 本仓库（或直接在本仓库操作）
2. 进入 GitHub 仓库的 **Actions** 标签页
3. 选择 **Build rootfs** workflow
4. 点击 **Run workflow**，选择环境类型（`java` / `php` / `node` / `python` / `generic`）
   与版本号（如 java 填 21，php 填 8.3）
5. 等待构建完成（约 5-10 分钟）

### 下载产物

- **手动触发**：构建完成后，在对应 Actions 运行页面底部的 **Artifacts** 区域
  下载（如 `edgecube-rootfs-jdk21-arm64-YYYYMMDD.tar.zst`）
- **Release 版本**：推送 `v*` 格式的 tag 会自动构建并发布到 Releases 页面（默认 java 21）

### 导入 EdgeCube

1. 把下载的 `.tar.zst` 传到手机
2. 打开 EdgeCube → 管理 → 运行环境
3. 点击「导入 rootfs.tar.zst」，选择该文件
4. 导入后在服务器页运行环境选「proot（Linux 容器）」
5. 在实例配置中选择导入的 rootfs：
   - 带元数据的 rootfs：选择服务端文件即可启动
   - 纯容器 rootfs：须手动填写完整启动命令（如 `/usr/bin/python3 /mnt/server/main.py`）

## 产物命名

| 环境类型 | 产物文件名示例 |
| --- | --- |
| java | `edgecube-rootfs-jdk21-arm64-YYYYMMDD.tar.zst` |
| php | `edgecube-rootfs-php8.3-arm64-YYYYMMDD.tar.zst` |
| node | `edgecube-rootfs-node22-arm64-YYYYMMDD.tar.zst` |
| python | `edgecube-rootfs-python3.13-arm64-YYYYMMDD.tar.zst` |
| generic | `edgecube-rootfs-generic-arm64-YYYYMMDD.tar.zst` |

- 架构：arm64 (aarch64)
- 基础系统：统一基于 Debian trixie（当前 testing，将成下个稳定版；glibc/工具链最新）
- 打包格式：zstd 压缩的 tar
- 已排除 `dev`/`proc`/`sys` 伪文件系统目录（proot 启动时自动 bind）
- 已清理 apt 缓存与临时文件
- 预装 `locales` 并生成 `zh_CN.UTF-8`，默认中文环境

**为什么 JDK 8/11 用 Adoptium？**

Debian trixie 仓库只提供 JDK 17/21/25。JDK 8/11 用 Adoptium Temurin 的
arm64 预编译二进制（适配新 glibc）。

## 本地构建（可选）

需要 Linux 环境（含 WSL）与 root 权限。脚本不限定工作目录，在任意目录下执行即可：

```bash
sudo apt install -y debootstrap qemu-user-static zstd debian-archive-keyring
sudo docker run --rm --privileged multiarch/qemu-user-static --reset -p yes

# 环境参数：ENV_TYPE=java/php/node/python/generic, ENV_VERSION 如 21/8.3/22/3.13
ENV_TYPE=java
ENV_VERSION=21
SUITE=trixie
[ ! -f /usr/share/debootstrap/scripts/trixie ] && sudo ln -sf sid /usr/share/debootstrap/scripts/trixie

sudo debootstrap --arch=arm64 --variant=minbase --foreign "$SUITE" rootfs http://deb.debian.org/debian
sudo cp /usr/bin/qemu-aarch64-static rootfs/usr/bin/
sudo cp /etc/resolv.conf rootfs/etc/resolv.conf
sudo mount --bind /proc rootfs/proc
sudo mount --bind /sys rootfs/sys
sudo chroot rootfs /debootstrap/debootstrap --second-stage
sudo chroot rootfs apt-get update

# 按环境类型安装运行时
case "$ENV_TYPE" in
  java)   sudo chroot rootfs apt-get install -y "openjdk-${ENV_VERSION}-jre-headless" ;;
  php)    sudo chroot rootfs apt-get install -y php-cli ;;
  node)   sudo chroot rootfs apt-get install -y nodejs ;;
  python) sudo chroot rootfs apt-get install -y python3 ;;
  generic) echo "跳过运行时安装" ;;
esac

# 生成元数据清单（参考 .github/workflows/build-rootfs.yml 中的生成逻辑）
# ...生成 edgecube-rootfs.json 到 rootfs/ 根目录...

# 清理与打包
sudo chroot rootfs apt-get clean
sudo umount rootfs/proc rootfs/sys 2>/dev/null || true
sudo rm -rf rootfs/var/lib/apt/lists/* rootfs/tmp/* rootfs/usr/bin/qemu-aarch64-static rootfs/etc/resolv.conf
sudo tar -C rootfs --exclude=dev --exclude=proc --exclude=sys -I zstd -cpf rootfs.tar.zst .
```

## 技术细节

- **跨架构构建**：x86 runner 上跑 arm64 rootfs 靠 `qemu-user-static` + `binfmt_misc`
  注册（通过 `multiarch/qemu-user-static` docker 镜像一键注册）
- **debootstrap 两阶段**：`--foreign` 解包第一阶段，chroot 内 `--second-stage`
  完成第二阶段配置
- **元数据驱动**：rootfs 根目录的 `edgecube-rootfs.json` 声明环境类型与主程序路径，
  EdgeCube 导入时直接读取，不再扫描文件系统。缺失该文件即视为纯容器
- **纯容器启动**：`generic` rootfs 的用户须在实例配置中填写完整启动命令，
  EdgeCube 用 `sh -c` 包裹执行以支持 shell 语法（管道、重定向等）
- **不预装桌面环境**：EdgeCube 只要命令行，rootfs 保持最小体积
