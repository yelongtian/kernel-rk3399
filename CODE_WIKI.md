# Kernel Project Code Wiki

## 1. 项目概述

### 1.1 项目简介
这是一个 Linux 内核编译和分发项目，专为 `Armbian`、`OpenWrt` 和 `FnNAS` 等嵌入式系统提供定制内核。项目支持多种硬件平台，包括 Amlogic、Rockchip 和 Allwinner 系列芯片，提供稳定版、测试版和专用版内核。

### 1.2 项目许可证
- **许可证类型**: GPL-2.0
- **许可证文件**: [LICENSE](file:///workspace/LICENSE)

---

## 2. 项目结构

### 2.1 目录结构

```
/workspace/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── bug-report.md
│   └── workflows/
│       ├── compile-allwinner-h6-kernel.yml
│       ├── compile-mainline-beta-kernel.yml
│       ├── compile-mainline-stable-kernel.yml
│       ├── compile-rockchip-rk3588-kernel.yml
│       ├── compile-rockchip-rk35xx-kernel.yml
│       └── delete-older-releases-workflows.yml
├── kernel-config/
│   ├── release/
│   │   ├── h6/
│   │   │   ├── config-6.4
│   │   │   ├── config-6.5
│   │   │   └── config-6.6
│   │   ├── rk3588/
│   │   │   ├── config-5.10
│   │   │   └── config-6.1
│   │   ├── rk35xx/
│   │   │   ├── config-5.10
│   │   │   └── config-6.1
│   │   └── stable/
│   │       ├── config-5.10
│   │       ├── config-5.15
│   │       ├── config-5.4
│   │       ├── config-6.1
│   │       ├── config-6.12
│   │       ├── config-6.18
│   │       └── config-6.6
│   └── README.md
├── kernel-patch/
│   ├── beta/
│   │   ├── common-kernel-patches/
│   │   │   └── 301-dts-add-rockchip-rk3399-mpc1903-dtb.patch
│   │   ├── deprecated-patches/
│   │   │   ├── (多个补丁文件)
│   │   ├── linux-5.15.y/
│   │   │   └── (补丁文件)
│   │   ├── linux-6.1.y/
│   │   │   └── (补丁文件)
│   │   └── linux-6.6.y/
│   │       └── (补丁文件)
│   └── README.md
├── README.md
├── README.cn.md
├── LICENSE
└── .gitignore
```

### 2.2 主要模块职责

| 模块/目录              | 职责描述                                                              |
|----------------------|-----------------------------------------------------------------------|
| `.github/workflows`  | GitHub Actions 工作流配置，用于自动化内核编译和发布                       |
| `kernel-config`      | 各平台和内核版本的配置文件                                            |
| `kernel-patch`       | 内核补丁集合，分为通用补丁和特定系列补丁                               |
| `README.md`          | 项目英文说明文档                                                      |
| `README.cn.md`       | 项目中文说明文档                                                      |

---

## 3. 内核版本与平台支持

### 3.1 内核类型

| 内核标签              | 类型         | 特点描述                                                                 |
|----------------------|-------------|-------------------------------------------------------------------------|
| `kernel_stable`      | 稳定版       | 根据用户需求启用更多支持选项的主线稳定内核                               |
| `kernel_flippy`      | 稳定版       | 由 flippy 制作并分享的系列内核                                          |
| `kernel_beta`        | 测试版       | 支持自定义添加第三方驱动补丁和自定义配置编译                             |
| `kernel_rk3588`      | 专用版       | Rockchip RK3588 系列专用内核，与其他系列不通用                           |
| `kernel_rk35xx`      | 专用版       | Rockchip RK3528/RK3566/RK3568 系列专用内核，与其他系列不通用             |
| `kernel_h6`          | 专用版       | 全志 H6 (TQC-A01) 设备专用内核，与其他系列不通用                         |
| `dev`                | 开发工具     | 提供交叉编译工具链下载                                                  |
| `tools`              | 工具         | 提供常见电视盒子的安卓系统镜像                                          |

### 3.2 支持的内核版本
- 5.4.y
- 5.10.y
- 5.15.y
- 6.1.y
- 6.6.y
- 6.12.y
- 6.18.y

### 3.3 支持的硬件平台
- **Amlogic** 系列
- **Rockchip** 系列 (RK3528、RK3566、RK3568、RK3588)
- **Allwinner** 系列 (H6)

---

## 4. 核心文件说明

### 4.1 GitHub Actions 工作流

#### 4.1.1 [compile-mainline-stable-kernel.yml](file:///workspace/.github/workflows/compile-mainline-stable-kernel.yml)
- **功能**: 编译主线稳定内核
- **支持的内核版本**: 5.10.y、5.15.y、6.1.y、6.6.y、6.12.y、6.18.y
- **配置选项**:
  - 内核源选择 (unifreq/ophub)
  - 内核版本选择
  - 工具链选择 (gcc/clang)
  - Docker 镜像选择
  - 自定义签名
  - 自定义内核配置
- **输出**: 发布到 `kernel_stable` 标签

#### 4.1.2 [compile-mainline-beta-kernel.yml](file:///workspace/.github/workflows/compile-mainline-beta-kernel.yml)
- **功能**: 编译主线测试内核
- **特点**: 支持内核补丁自动应用
- **输出**: 发布到 `kernel_beta` 标签

#### 4.1.3 [compile-rockchip-rk3588-kernel.yml](file:///workspace/.github/workflows/compile-rockchip-rk3588-kernel.yml)
- **功能**: 编译 Rockchip RK3588 专用内核
- **支持版本**: 5.10.y、6.1.y
- **输出**: 发布到 `kernel_rk3588` 标签

#### 4.1.4 [compile-rockchip-rk35xx-kernel.yml](file:///workspace/.github/workflows/compile-rockchip-rk35xx-kernel.yml)
- **功能**: 编译 Rockchip RK3528/RK3566/RK3568 专用内核
- **输出**: 发布到 `kernel_rk35xx` 标签

#### 4.1.5 [compile-allwinner-h6-kernel.yml](file:///workspace/.github/workflows/compile-allwinner-h6-kernel.yml)
- **功能**: 编译 Allwinner H6 专用内核
- **输出**: 发布到 `kernel_h6` 标签

### 4.2 内核配置文件

内核配置文件位于 [kernel-config/release/](file:///workspace/kernel-config/release/) 目录下，按系列和版本组织：

| 配置文件路径                          | 适用平台/版本         |
|------------------------------------|---------------------|
| `stable/config-6.1`                | 主线稳定版 6.1.y     |
| `rk3588/config-6.1`                | RK3588 6.1.y        |
| `rk35xx/config-6.1`                | RK35xx 6.1.y        |
| `h6/config-6.6`                    | H6 6.6.y            |

配置文件使用说明详见 [kernel-config/README.md](file:///workspace/kernel-config/README.md)。

### 4.3 内核补丁

内核补丁位于 [kernel-patch/](file:///workspace/kernel-patch/) 目录下，分为以下类别：

- **common-kernel-patches**: 通用补丁，适用于所有内核版本
- **linux-*.y**: 特定内核版本专用补丁
- **deprecated-patches**: 已弃用的补丁

补丁使用说明详见 [kernel-patch/README.md](file:///workspace/kernel-patch/README.md)。

---

## 5. 内核源码来源

| 内核标签              | 源码仓库                                                                 |
|----------------------|-------------------------------------------------------------------------|
| kernel_stable/beta   | unifreq/linux-5.10.y<br>unifreq/linux-5.15.y<br>unifreq/linux-6.1.y<br>unifreq/linux-6.6.y<br>unifreq/linux-6.12.y<br>unifreq/linux-6.18.y |
| kernel_rk3588        | unifreq/linux-5.10.y-rk35xx<br>unifreq/linux-6.1.y-rockchip<br>armbian/linux-rockchip |
| kernel_rk35xx        | unifreq/linux-5.10.y-rk35xx<br>unifreq/linux-6.1.y-rockchip<br>armbian/linux-rockchip |
| kernel_h6            | 13584452567/linux-6.4.y<br>13584452567/linux-6.5.y<br>13584452567/linux-6.6.y |

---

## 6. 编译流程

### 6.1 使用 GitHub Actions 编译

1. 进入仓库的 Actions 页面
2. 选择要编译的内核工作流
3. 配置编译参数（内核版本、工具链、签名等）
4. 运行工作流
5. 等待编译完成，内核将自动发布到 Releases

### 6.2 编译环境

工作流使用以下环境：
- **操作系统**: Ubuntu 24.04 (ARM)
- **Docker 镜像**: ophub/armbian-${distro}:arm64
- **工具链**: GCC 或 Clang

### 6.3 自定义内核编译

#### 自定义内核配置
1. 修改 [kernel-config/](file:///workspace/kernel-config/) 目录下的配置文件
2. 在工作流中通过 `kernel_config` 参数指定配置路径

#### 添加内核补丁
1. 将补丁文件放置在 [kernel-patch/](file:///workspace/kernel-patch/) 相应目录
2. 通用补丁放在 `common-kernel-patches`
3. 特定版本补丁放在同名目录（如 `linux-6.1.y`）
4. 在工作流中通过 `kernel_patch` 和 `auto_patch` 参数启用

---

## 7. 依赖关系

### 7.1 外部工具与服务

| 依赖项                 | 用途                         | 来源                                    |
|-----------------------|------------------------------|----------------------------------------|
| ophub/amlogic-s9xxx-armbian Action | 内核编译主要工具 | [ophub/amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian) |
| ncipollo/release-action | Release 上传工具 | [ncipollo/release-action](https://github.com/ncipollo/release-action) |
| GitHub Actions Cache | 加速编译缓存 | GitHub 官方 |
| Docker | 构建环境容器化 | - |

### 7.2 编译依赖

工作流自动安装的依赖包：
```
https://ophub.org/ubuntu2404-build-armbian-depends
```

---

## 8. 项目运行方式

### 8.1 内核使用

1. **固件集成**: 在编译 Armbian/OpenWrt/FnNAS 固件时集成
2. **系统安装**: 安装到现有系统中

具体使用方法详见 [内核使用说明](https://github.com/ophub/amlogic-s9xxx-armbian/tree/main/compile-kernel)。

### 8.2 配置示例

使用 GitHub Action 编译内核的 YAML 配置示例：

```yaml
- name: Compile the kernel
  uses: ophub/amlogic-s9xxx-armbian@main
  with:
    build_target: kernel
    kernel_version: 6.1.y_6.12.y
    kernel_auto: true
    kernel_sign: -yourname
    kernel_config: kernel-config/release/stable
    kernel_patch: kernel-patch/beta
    auto_patch: true
```

---

## 9. 相关项目链接

- [amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian)
- [amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt)
- [flippy-openwrt-actions](https://github.com/ophub/flippy-openwrt-actions)
- [fnnas](https://github.com/ophub/fnnas)
- [unifreq/openwrt_packit](https://github.com/unifreq/openwrt_packit)

---

## 10. 维护者与贡献者

- 主要维护: OPHUB
- 内核源码维护: unifreq、13584452567、chewitt 等
