# Xiaomi MIX 2 × HackiOS 16.5
# 设备适配研究

## 一、研究目标

目标设备：Xiaomi Mi MIX 2

设备代号：chiron

目标系统：iOS 16.5

处理器平台：Qualcomm Snapdragon 835（MSM8998）

设备架构：ARM64

本阶段重点研究如何让 XNU 内核适配 MIX 2 的硬件平台，并逐步解决启动、存储、显示和硬件驱动等问题。

## 二、设备硬件平台

| 硬件 | 设备规格 |
|---|---|
| SoC | Qualcomm MSM8998 |
| CPU | Kryo 280 八核心 |
| GPU | Adreno 540 |
| 架构 | ARM64 |
| 内存 | 6GB / 8GB |
| 存储 | UFS 2.1 |
| 屏幕 | 5.99 英寸 IPS LCD |
| 分辨率 | 2160 × 1080 |
| 无线网络 | Wi-Fi 802.11 a/b/g/n/ac |
| 蓝牙 | Bluetooth 5.0 |

## 三、主要适配方向

### 1. ARM64 平台适配

研究 Snapdragon 835 的 ARM64 运行环境。

重点内容：
- CPU 初始化与多核启动。
- 异常级别与异常向量。
- 内存映射和页表。
- 中断控制与系统定时器。
- 缓存和内存管理。

### 2. XNU 内核适配

研究 Apple XNU 内核在目标硬件上的运行条件。

重点内容：
- Mach 内核基础功能。
- BSD 子系统。
- ARM64 架构支持。
- 内存管理与进程调度。
- 内核启动和调试输出。

### 3. 启动链研究

分析 MIX 2 原有 Android 启动流程与 XNU 启动所需环境之间的差异。

重点内容：
- Bootloader 启动过程。
- Boot Image 结构。
- 内核加载与入口。
- 设备树和硬件描述。
- 启动参数与内存布局。

### 4. 设备树与硬件描述

收集 chiron 设备树和 MSM8998 平台资料。

重点内容：
- CPU 与内存节点。
- 中断控制器。
- GPIO 与时钟。
- 电源管理。
- 存储控制器。
- 显示和触控硬件。

注意：Android 设备树不能直接视为 XNU 所需的完整硬件描述，需要研究两者之间的转换与适配。

### 5. 硬件驱动适配

| 硬件 | 研究内容 | 当前状态 |
|---|---|---|
| 屏幕 | 显示初始化 | 尚未验证 |
| 触控 | 触摸输入 | 尚未验证 |
| GPU | Adreno 540 | 尚未验证 |
| UFS | 存储访问 | 尚未验证 |
| Wi-Fi | 无线网络 | 尚未验证 |
| 蓝牙 | 蓝牙通信 | 尚未验证 |
| 音频 | 音频输出与输入 | 尚未验证 |
| 传感器 | 传感器接口 | 尚未验证 |
| 电源管理 | 电池与休眠 | 尚未验证 |

## 四、已有社区研究资料

目前公开资料中已经存在针对 Xiaomi MIX 2（chiron）的 XNU 移植研究。

UniXNU 设备页面记录：
- 已有独立社区项目。
- 曾在真实硬件上运行最小化 XNU 内核。
- 已有 PID 1 心跳运行记录。
- 完整 iOS 用户空间和存储路径仍未完成。

参考项目：
https://unixnu.com/devices/chiron

项目仓库：
https://github.com/to-mid/ios-party

以上属于已有社区研究成果，不代表本仓库已经完成相同测试，也不代表完整 iOS 16.5 已经运行。

## 五、建议研究流程

第一阶段：硬件资料收集

整理 CPU、内存、设备树、分区和启动链资料。

第二阶段：XNU 源码分析

研究 ARM64 内核结构、启动入口、内存管理和调试机制。

第三阶段：平台适配

围绕 MSM8998 平台研究 CPU、内存、中断和设备初始化。

第四阶段：启动实验

先验证内核能否加载和运行，再逐步检查系统组件。

第五阶段：存储与用户空间

研究存储访问、根文件系统和用户空间启动条件。

第六阶段：硬件功能验证

逐项测试显示、触控、GPU、网络、音频及其他硬件。

## 六、测试记录规范

每次实验应记录：

- 测试日期和设备版本。
- 使用的源码版本与提交编号。
- 编译环境和工具链版本。
- 启动方式与启动参数。
- 内核日志和错误信息。
- 实际运行结果。
- 已知问题与下一步计划。

没有真机测试记录的功能，不应标记为已实现。

## 七、当前研究状态

| 研究项目 | 状态 |
|---|---|
| 设备硬件资料 | 已整理基础信息 |
| 开发环境说明 | 已建立文档 |
| XNU 源码研究 | 待开展 |
| ARM64 平台适配 | 待研究 |
| 启动链适配 | 待研究 |
| 硬件驱动适配 | 待研究 |
| iOS 16.5 真机启动 | 尚未验证 |

## 八、参考资料

- UniXNU MIX 2 设备研究：
  https://unixnu.com/devices/chiron

- 社区移植项目：
  https://github.com/to-mid/ios-party

- LineageOS MIX 2 设备资料：
  https://wiki.lineageos.org/devices/chiron/

- LineageOS MIX 2 设备树：
  https://github.com/LineageOS/android_device_xiaomi_chiron

- MIX 2 内核源码参考：
  https://github.com/Nanhumly/android_kernel_xiaomi_msm8998/tree/lineage-19.1

- Apple XNU 源码：
  https://github.com/apple-oss-distributions/xnu

---

本文件记录的是 Xiaomi MIX 2 的 HackiOS 16.5 设备适配研究方向。所有适配进展以实际源码、日志和真机测试结果为准。
