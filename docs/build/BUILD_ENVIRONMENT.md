# Xiaomi MIX 2 × HackiOS 16.5
# 构建环境与工具准备

## 一、项目目标

目标设备：Xiaomi Mi MIX 2（chiron）

目标系统：iOS 16.5

处理器平台：Qualcomm Snapdragon 835（MSM8998）

设备架构：ARM64

本阶段主要任务是准备源码、分析设备硬件、研究 XNU 内核和启动环境。

注意：编译出 XNU 内核不等于已经构建出完整的 iOS 16.5 系统。

## 二、推荐开发环境

### 1. macOS 开发环境

推荐使用 macOS 作为主要开发环境。

主要用途：
- 配置 Apple 开发工具链。
- 研究 Darwin 和 XNU 源码。
- 使用 Clang、LLVM 等编译工具。
- 分析内核构建结果和调试信息。

### 2. Linux 开发环境

Linux 可用于：
- 源码管理和编译环境准备。
- 设备树与内核源码分析。
- 镜像解包和文件系统检查。
- ARM64 工具链研究。
- 自动化脚本和构建任务。

### 3. Android / Termux 环境

Termux 主要用于：
- Git 仓库管理。
- 下载和整理源码。
- 执行 Python、Shell 脚本。
- 查看设备信息和测试日志。

Termux 不作为完整 iOS 系统的默认构建环境。

## 三、主要开发工具

| 工具 | 主要用途 |
|---|---|
| Git | 管理源码和版本 |
| Clang / LLVM | C、C++ 编译与分析 |
| Xcode | Apple 开发工具链 |
| Make | 执行构建任务 |
| CMake | 管理部分项目构建 |
| Python 3 | 自动化脚本和数据处理 |
| Device Tree Compiler | 编译与反编译设备树 |
| ADB | Android 环境下读取设备信息 |
| Fastboot | Android Bootloader 通信 |
| LLDB | 调试与分析 |
| 7-Zip | 解包和检查镜像文件 |

## 四、工具如何使用

### 1. Git

用于获取源码和管理项目。

常用命令：

    git clone 仓库地址
    git status
    git add 文件名
    git commit -m "提交说明"
    git push

### 2. Clang / LLVM

用于编译 C、C++ 代码和分析 ARM64 目标文件。

需要根据源码要求准备对应版本的编译器和工具链。

### 3. Xcode

用于提供 Apple 平台开发工具、SDK 和编译环境。

安装后可以使用：

    xcode-select -p
    xcrun --sdk macosx --show-sdk-path
    clang --version

### 4. Python 3

用于处理设备信息、日志、配置文件和自动化任务。

检查版本：

    python3 --version

### 5. Device Tree Compiler

用于处理设备树文件。

常见文件格式：
- DTS
- DTSI
- DTB

### 6. ADB 与 Fastboot

用于 Android 阶段读取设备信息、检查启动状态和获取调试资料。

这些工具不代表进入 iOS 后仍然可以使用 Android 调试接口。

## 五、源码准备

需要逐步收集：

1. Apple XNU 相关公开源码。
2. Xiaomi MIX 2（chiron）设备树。
3. Snapdragon 835 平台相关资料。
4. 设备内核源码。
5. 启动链和固件格式资料。
6. 与目标系统版本相匹配的研究资料。

源码必须记录来源、版本和许可证。

## 六、建议工作流程

第一阶段：开发环境准备

安装 Git、Python、编译工具和必要的分析工具。

第二阶段：设备资料收集

整理 MIX 2 的硬件信息、设备树、内核和分区布局。

第三阶段：源码分析

研究 XNU 内核结构、ARM64 支持和平台适配要求。

第四阶段：构建实验

先进行独立源码构建和编译检查，再研究设备适配。

第五阶段：启动调试

记录启动日志、内核输出、硬件初始化情况和故障信息。

第六阶段：真机验证

逐项记录显示、触控、GPU、网络、音频和其他硬件的实际测试结果。

## 七、重要说明

公开 XNU 源码的构建说明主要描述内核构建过程，并不提供直接面向 Xiaomi MIX 2 的完整 iOS 16.5 构建方案。

目标设备适配、启动链、平台驱动和系统组件仍需独立研究。

目前尚未完成真机启动验证，不应将研究计划描述为已实现功能。

## 八、参考资料

- Apple XNU 源码：
  https://github.com/apple-oss-distributions/xnu

- Apple XNU 构建说明：
  https://github.com/apple-oss-distributions/xnu/blob/main/README.md

- Apple Xcode 命令行工具：
  https://developer.apple.com/documentation/xcode/installing-the-command-line-tools

- Xiaomi MIX 2 设备资料：
  https://wiki.lineageos.org/devices/chiron/

- MIX 2 设备树参考：
  https://github.com/TeamWin/android_device_xiaomi_chiron
