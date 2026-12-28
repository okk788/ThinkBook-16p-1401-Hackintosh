# 完整安装与故障复盘

本记录区分当时配置、观察结果、因果推断。不要在已能启动的机器上重复安装或分区。不同 BIOS、固件、硬件批次不一定适用。

## 1. 安装器启动报错：Non-monotonic time

- 症状：启动早期时间不同步导致内核崩溃。
- 当时采用组合方案：启用 AppleXcpmExtraMsrs；使用 CpuTscSync.kext（历史日志版本 1.1.2）；加入 TSC_sync_margin=0；暂时关闭蓝牙相关 kext。
- 结果：随后成功进入恢复环境。多个因素同时变更，没有逐个排除，因此不应把其中任一项宣传为所有 Arrow Lake 的唯一修法。
- 保留已验证可启动 EFI，排障完成后才逐项回归。不要将历史 boot-args 无条件复制到不同机型。

## 2. 安装器内置磁盘消失

- 历史操作：用 DiskGenius 从约 1 TB NVMe 划出约 100 GB FAT32 卷，安装器一度无法看到整块盘。
- 当时删除的是刚创建的专用测试卷，盘重新出现；在 macOS 恢复环境中用 diskutil 分配 APFS 目标，安装器随后显示目标约 93.29 GB 可用。
- 这是已完成的历史过程，不提供固定盘号的删除、格式化命令。重新安装前应完整备份数据，以 diskutil list 确认目标磁盘/分区；绝不可直接照搬其他机器的 disk 标识，更不能删除 Windows、EFI 或恢复分区。

## 3. 恢复环境无法联网，离线安装

- BE200 在早期恢复环境中无可用网络接口，原方案无法在线安装。
- 通过 1401 Windows 工具准备本地完整安装资源约 18 GB；在历史 Tahoe 安装器中 startosinstall 的原参数方案不可用，改图形安装器选择已准备好的 APFS 卷。
- 使用可信官方安装来源，不分发 macOS 镜像或第三方打包安装资源；已安装的系统无需重走此步骤。
- 安装后实验性 AirportItlwm-Tahoe-BE200 2.4.0 在早期日志中见到注入，后续用户已确认 Wi-Fi 正常。是否所有 Wi-Fi 特性可用未测试。

## 4. 安装环境：USB、触控板、2.4 GHz 鼠标同时异常

### 症状
恢复界面里鼠标接收器通电不能移动，I2C 触控板不响应，U 盘分区一度不见；键盘在终端可用但安装器焦点操作困难。OpenCore 能从同一 U 盘启动不代表 macOS 安装环境能识别该 USB 控制器。

### 从 TB3 到 TB4
- TB3 曾尝试使用静态 DSDT-TB3.aml，固件校验未通过，不能当作有效通用补丁。
- TB4 以原生 DSDT 为基础，禁用固定的 DSDT.aml 和 SSDT-USB-Reset.aml，调整 PC02 作用域补丁（保留原生 MNVB 及包长度）；不再使用将 PC02.I2C0 重定向到 PC00.LPCB 的旧补丁及旧通用条件作用域移除补丁。
- USBToolBox 与 UTBDefault 保留启用；USBInjectAll 停用；XhciPortLimit=false。原有 I2C 与 PS2 驱动继续保留。
- 结果：用户确认 2.4 GHz USB 鼠标恢复。完整 TB4 备份和当时启动介质 EFI 的 162 个文件逐一 SHA-256 一致。
- 多项 ACPI 差异一起发生，不能判断哪一项单独有效。通用 Legion/AMD 机型 DSDT 与本机固件不等价；避免复制整份 ACPI。

## 5. 首次设置严重卡顿

- 联校园网持续转圈，返回按钮及苹果菜单无响应，重启仍卡顿。
- 当时推断：尚未完成 NVIDIA 驱动安装，可能存在纯软件绘制或图形初始化问题。1401 自带首次设置辅助流程，用于在其支持场景下完成本地账户初始设置并随后安装显卡驱动。
- 采用官方 1401 Mac 工具及其驱动包 3.4.1，历史文件名 nullmoth-nvidia-3.4.1.tar.gz；当时记录校验 SHA256 为 10919508bb2e3927e638f90b7b9e95af4aff96107fbd0821dea4c68866d55e2e。
- 2026-12-27 日志见 NVRM/NVRMFB/NVRMAGDC/NVAccel 3.4.1，RTX 5060 Laptop 8GB、Metal 4，内屏正常。用户已表示系统可正常使用，但没有屏幕录制证明具体是哪一步使卡顿消失。
- 若首次设置辅助工具临时开启了自动登录，完成后应关闭并核实，不公开凭据。必要时使用官方日志报告功能，分享前审查个人信息。
- 社区有人调整 nvfbheads 和 -nvkmsnosmooth 改善窗口动画，这不是本机 RTX 5060 经确认的修复，不能直接推荐为默认。

## 6. 触控板：驱动加载，但未绑定

### 观察
12月27日 macOS 26.7.5 中 I2C1@15,1 与 TPD0 已出现，设备识别为 CIRQ1080；VoodooI2C 2.9.1 已加载，但预期的 VoodooI2CPCILakeController 和 HID 接管未出现。原来 EFI 中的 VoodooI2C 二进制虽然显示同一版本号，却缺少配套控制器类。

### 修复
核对官方 VoodooI2C 2.9.1 发行包中的实际二进制与控制器类；以完整匹配的 VoodooI2C、VoodooI2CHID、依赖服务配套替换，保留 Arrow Lake 匹配补丁与原正常启动配置，核对 Kernel/Add 文件实际存在、加载依赖与顺序。不要只看 Info.plist 里的版本号判断二进制兼容。
备份 EFI 后统一应用并冷启动。2026-12-27 12:43 用户确认触控板正常。独立的多指手势、睡眠恢复等仍应单独测试。

## 7. 麦克风权限弹窗无效，但声卡存在

- 症状是应用授权弹窗不能工作，而非 USB 麦克风或声卡无法被识别；当时 HyperX USB 音频设备能枚举。
- 优先检查系统权限与代码签名状态。使用可信的官方 1401 3.4.1，按其支持流程恢复代码签名，并通过系统正常的麦克风/摄像头授权机制处理可信应用；不强行对所有应用开放权限，不以声卡驱动替代权限修复。
- 2026-12-27 12:43 用户冷启动后明确确认麦克风弹窗正常。未要求重装音频 kext。应用级授权、不同输入设备功能另测。

## 8. Intel BE200 蓝牙

- 硬件在 USB 已发现，ID 8087:0036；此前为了启动稳定性停用蓝牙三件套，故出现控制器未初始化。
- 12月27日候选版本：lshbluesky fork 的 IntelBluetoothFirmware 2.5.4（注意不是官方上游发行版）与 BlueToolFixup 2.7.3，先启用两项、保留 IntelBTPatcher 禁用，避免冒险恢复此前可能和启动崩溃有关的组合。
- 当天第一次冷启动用户仍报告不能打开。2026-12-28 19:18 用户确认蓝牙已正常。
- 结论：功能状态已更新为正常（用户实测），但本记录暂缺最后成功的 EFI 差异、确切加载版本和已配对设备类型，不能将前述候选组合写作已证实的最终修复。以后从成功系统读取 kext 版本和 USB/控制器状态，在脱敏后补充确切因果与复现步骤。
- Wi-Fi 正常，不随意改动 Wi-Fi 驱动尝试修复蓝牙。

## 9. 诊断命令（只读；输出须脱敏）

```sh
sw_vers
kmutil showloaded | grep -Ei 'Voodoo|I2C|NVRM|NVAccel|Bluetooth|BlueTool|IntelBTPatcher|CpuTscSync'
ioreg -p IOService -w0 | grep -Ei 'TPD0|I2C1|CIRQ1080|VoodooI2C|I2CHID|Multitouch'
system_profiler SPDisplaysDataType
system_profiler SPBluetoothDataType
```

这些命令用于检查实际绑定和驱动加载，不自动改变系统。提交结果前遮盖设备序列号、账户名、地址、设备 UUID、蓝牙 MAC 和连接设备姓名。
