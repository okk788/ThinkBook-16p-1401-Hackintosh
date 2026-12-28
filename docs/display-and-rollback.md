# 外接屏专项与安全回滚

## 已知状态（2026-12-28）
同一台 G24H2 外屏及原 USB-C→DP 连接曾在 Windows / macOS 两边均不识别。Windows 设备中独显与 USB4 控制器未见错误，最初仅内屏存在；历史显示设备记录表明外屏经 Intel 显示路径。切到 BIOS Hybrid Graphics 后 Windows 外屏恢复，用户确认可用。macOS 现有独显直连配置未确认 USB-C→DP 恢复。用户只有 C 转 DP 线，不将更换 HDMI 当作解决方案。

## 原因判断与后续方向
- 已验证 Windows 混合模式可用，说明同一线材/显示器在该模式下工作。
- 此接口可能依赖 Intel 核显显示输出；在 macOS 独显直连环境中，RTX 能渲染内屏不代表可通过该接口输出。具体接口物理路由、MUX 状态、Intel 图形及 USB-C 热插拔支持需要逐项查证。
- 不能断言仅靠改 OpenCore 能修好，也不能绝对排除；当前混合模式 Mac 能否启动尚未验证。官方实验支持与其他 Legion 型号成功不能直接套用到 Arrow Lake-HX ThinkBook。
- 优先关注上游真实兼容性证据：[NVIDIA driver](https://github.com/nullmoth/nvidia-macos-driver)、[1401](https://github.com/nullmoth/1401)、[WTLIntelGfx](https://github.com/watchthelight-labs/WTLIntelGfx)、[XeMac](https://github.com/hepengfei00/XeMac)、[LYLegionHybrid](https://github.com/KSLengYu/LYLegionHybrid)。参考 Lenovo [机型规格](https://psref.lenovo.com/syspool/Sys/PDF/ThinkBook/ThinkBook_16p_G6_IAX/ThinkBook_16p_G6_IAX_Spec.html)。

### 建议测试矩阵（尚未执行）
| 系统 | BIOS 图形模式 | USB-C→DP | 启动 |
|---|---|---|---|
| Windows | Hybrid | 已工作 | 已确认 |
| Windows | Discrete | 历史曾可用，最近故障 | 不上升为永久不支持 |
| macOS | Discrete | 未识别 | 已确认曾能正常进入 |
| macOS | Hybrid | 未验证 | 未验证 |

在已知良好配置上只做无侵入检查；通过另一 C 口、显示器输入选项、连接时机及系统显示枚举交叉验证。若需要 BIOS/EFI 或驱动调整，先完整保存已验证版本并明确风险、回滚路径，用户确认后再做单变量测试。不要为了试 macOS 外屏而让已正常工作的 Windows 外屏或 macOS 触控板、麦克风、无线回归。

## EFI 回滚记录

- 2026-12-26：保存完整 TB4 鼠标恢复版，162 文件与当时 U 盘 EFI 逐一校验相同。旧项目 EFI 和 Before-TB4.bak 并非当时生效的 TB4，不能任意覆盖。
- 2026-12-27：在升级触控板、蓝牙候选配置和签名恢复前保存第二份完整 EFI（315 文件、约 72 MB），并在内置 EFI 内保留 Windows 可读取的回退副本。该版本是修改前回滚，不等于当前已正常的最终 EFI。
- 回滚时先认清真实卷标、分区与启动目标，保留 Windows Boot Manager/Microsoft 目录及 OpenCore 已知良好配置。出现黑屏、启动崩溃或丢失内置输入设备，停止反复重启并返回应急引导或 Windows。
- 准备发布前，需要从当前成功的 macOS 系统另行收集无隐私的版本指纹和配置差异，再制作只包含可公开适配补丁的候选版本。不要上传原 EFI 备份。
