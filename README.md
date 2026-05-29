# linux-imx 内核编译与开发指南

这是一个用于编译 **i.MX v7 (32位 ARM)** 架构 Linux 内核的开发工作区。为了简化编译环境配置并保证多平台（X86_64 / ARM64 Apple Silicon）下的行为一致，我们提供了一套完整的 **Docker 编译环境** 以及 **一键编译自动化脚本**。

---

## 🛠️ 快速开始

我们推荐使用项目根目录下的 [`build.sh`](file:///Volumes/LinuxKernelDev/linux-imx/build.sh) 自动化脚本进行编译。该脚本将自动拉取/构建 Docker 镜像、挂载源码，并执行安全隔离的内核编译。

### 1. 一键全量干净编译 (Clean Build)
默认情况下，脚本会先执行深度清理（`make mrproper`），然后载入 `imx_v7_defconfig` 配置文件，并启动多线程编译：
```bash
./build.sh
```

### 2. 极速增量编译 (Incremental Build)
如果您只是修改了部分驱动或源码，无需重新全量构建，可以跳过清理步骤以大幅加快编译速度：
```bash
./build.sh -n
# 或者使用长参数：
./build.sh --no-clean
```

### 3. 强制重建/更新 Docker 编译环境
如果您修改了 [`Dockerfile`](file:///Volumes/LinuxKernelDev/linux-imx/Dockerfile) 并需要更新容器环境：
```bash
./build.sh -r
# 或者使用长参数：
./build.sh --rebuild
```

---

## 📂 编译产物路径

编译成功后，脚本会自动检索并输出目标二进制产物，具体生成路径如下：

*   **内核镜像 (zImage)**: `arch/arm/boot/zImage`
*   **设备树文件 (DTBs)**: `arch/arm/boot/dts/*.dtb`

---

## 💻 高级选项：交互式开发环境

如果您希望进入容器内部手动运行具体的内核命令（例如进行 `menuconfig` 或单独编译某个驱动模块），可以使用交互模式：

1.  **构建环境基础镜像**：
    ```bash
    docker build --target development-env -t linux-imx-builder .
    ```
2.  **挂载当前源码并启动交互终端**：
    ```bash
    docker run -it --rm -v $(pwd):/workspace linux-imx-builder
    ```
3.  **在容器内自由编译**（容器内已自动配置 `ARCH=arm` 和 `CROSS_COMPILE=arm-linux-gnueabihf-`）：
    ```bash
    # 配置内核
    make imx_v7_defconfig
    # 调出图形化配置界面（可选）
    make menuconfig
    # 多线程编译内核及设备树
    make -j$(nproc) zImage dtbs
    ```

---

## 📝 开发配置文件说明

*   **[`Dockerfile`](file:///Volumes/LinuxKernelDev/linux-imx/Dockerfile)**: 基于 `ubuntu:22.04`，配置了国内清华大学 APT 软件源，集成了 ARM 32位交叉编译器（`gcc-arm-linux-gnueabihf`）以及内核编译所需的全套依赖。
*   **[`build.sh`](file:///Volumes/LinuxKernelDev/linux-imx/build.sh)**: 一键构建管理脚本，负责自动调度容器和管理编译流。
*   **[`.dockerignore`](file:///Volumes/LinuxKernelDev/linux-imx/.dockerignore)**: 过滤了 `.git`、中介文件以及大量的 `.o` 文件，避免在 Docker 构建过程中向守护进程传输多余的大体积文件。
