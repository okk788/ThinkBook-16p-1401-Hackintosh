# ThinkBook 16p G6 IAX · 1401 非官方适配记录

> 截至 2026-12-28（北京时间）。面向 Intel 版 ThinkBook 16p 2025 的个人实机适配、故障复盘与社区协作资料。不是 NullMoth 官方分支，不是通用 EFI，更不是保证可启动的自动安装方案。

## 硬件与软件基线

| 项目 | 本机记录 |
|---|---|
| 机型 | Lenovo ThinkBook 16p G6 IAX（2025 Intel 版，非 G6 ADR） |
| CPU | Intel Core Ultra 7 255HX（Arrow Lake-HX） |
| GPU | NVIDIA GeForce RTX 5060 Laptop，8 GB，设备 ID 10de:2d59 |
| 内存 / SSD | 16 GB / 约 1 TB NVMe |
| 无线 | Intel Wi-Fi 7 BE200；蓝牙 USB ID 8087:0036 |
| 系统 | Windows 11 / macOS Tahoe 26.7.5，25G450，x86_64 |
| 1401 / NVIDIA 驱动 | 3.4.1 / 3.4.1 |
| OpenCore | TB4 派生配置，初始调试版 DBG-109-2026-10-21；历史 SMBIOS MacBookPro16,2 |
| 内屏 | 2560×1600，系统报告 240 Hz，Metal 4 |

## 当前兼容性

✅ 真实使用确认；🟡 部分证据或历史可用，仍需独立测试；❌ 未解决或未验证。

| 功能 | 状态 | 说明 |
|---|---|---|
| macOS 启动与桌面 | ✅ | 已进入正常使用；初始独显直连可进入。混合模式启动尚未实测 |
| Windows 双系统 | ✅ | 可进入 Windows，保留原引导 |
| RTX 5060 / 内屏 | ✅ | 2026-12-27 的 macOS 日志确认 3.4.1 及 Metal 4；不能据此声称 AI/CUDA 或游戏性能已验证 |
| CPU 时间同步 | ✅ 阶段性 | 原始 Non-monotonic time 故障已越过，组合变更的独立贡献未知 |
| 恢复环境 USB 鼠标 | ✅ | TB4 后 2.4 GHz 鼠标恢复，所有 USB 端口及盘仍应逐一测试 |
| 触控板 | ✅ | 2026-12-27 冷启动后用户确认 |
| 麦克风权限弹窗 | ✅ | 2026-12-27 用户确认，涉及代码签名恢复；并非重装声卡 |
| Wi-Fi | ✅ | 用户确认正常，保持原驱动 |
| 蓝牙 | ✅ 用户确认 | 2026-12-28 19:18 用户确认正常；成功配置、配对和冷启动日志还需采集，不冒称具体驱动是唯一解 |
| Windows USB-C→DP | ✅ | BIOS Hybrid Graphics 后恢复；同一显示器及线材 |
| macOS USB-C→DP | ❌ | 独显直连下未恢复；混合模式能否启动、外屏能否点亮待实测 |
| 睡眠唤醒、全部 USB、摄像头、音频细项、AI 加速 | 🟡 | 未完成完整回归，不作正常保证 |

## 阅读顺序

- [完整安装与故障复盘](docs/troubleshooting.md)
- [外接屏专项排查与回滚](docs/display-and-rollback.md)
- [发布、授权与脱敏检查](docs/release-checklist.md)
- [版本和实机确认时间线](CHANGELOG.md)

## 上游项目

- [NullMoth 1401](https://github.com/nullmoth/1401)，[3.4.1 发行版](https://github.com/nullmoth/1401/releases/tag/v3.4.1)
- [NullMoth NVIDIA driver](https://github.com/nullmoth/nvidia-macos-driver)
- [OpenCore](https://github.com/acidanthera/OpenCorePkg)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
- [WTLI2CArrowLake](https://github.com/watchthelight-labs/WTLI2CArrowLake)

目前仅整理自主撰写的文档和诊断记录，不分发 macOS 安装镜像、未经授权的驱动二进制或含个人设备身份的 EFI。上游 1401 原代码使用 PolyForm Noncommercial 1.0.0，不等同允许任意商业使用的传统开源许可证；如将来真的 fork 其代码，须保留原许可证和声明并逐项核查依赖授权。
