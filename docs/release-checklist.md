# 开源发布前清单

## 项目定位
建议先发布独立的 ThinkBook 16p G6 IAX 非官方 1401 适配与故障知识库，保留上游项目链接。若随后在 GitHub 建立实际 1401 fork，另建机型适配分支，并使变更以可审阅的文档或小补丁提交。当前目录是发布草稿，不是官方源码 fork；目前为私有审核仓库。

## 授权
- [1401 LICENSE](https://github.com/nullmoth/1401/blob/main/LICENSE) 为 [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)，允许其条件内的非商业修改/分发；实际分发源码及派生代码需保留原许可与 Required Notice。不要擅自把上游代码改成 MIT、Apache 或 GPL，不把该非商业许可称为 OSI 意义的开源。
- 1401 上游声明：Required Notice: Copyright (c) 2026 NullMoth Systems (https://nullmothsystems.com)
- [NVIDIA driver 上游](https://github.com/nullmoth/nvidia-macos-driver) 显示 GPL-3.0；不同依赖、固件、预编译包须各自审查授权、源码义务和声明。独立文档可待所有者决定授权；本草稿未擅自指定。
- 不分发 Apple macOS 安装镜像、系统组件、许可受限的第三方包或个人使用的完整 EFI。

## 脱敏和发布验收

- [ ] 审查 README、历史记录、脚本、截图、崩溃日志、Git 历史中是否含有个人资料或访问凭据。
- [ ] 不发布真实 SystemSerialNumber、MLB、SystemUUID、ROM/MAC、NVRAM 标识、Wi-Fi SSID、IP、系统登录名或磁盘卷 UUID；不发布个性化 SMBIOS。
- [ ] 不上传原始 EFI 或隐藏备份，必要时仅发布明确授权的最小配置差异、校验值及说明。
- [ ] 用成功系统确认蓝牙最终 kext、配对、冷启动日志，区分当时尝试与最终配置。
- [ ] 验证新旧配置差异及机型/BIOS 适用范围；保持已知正常的开机、Wi-Fi、触控板、麦克风和 Windows 外屏。
- [ ] 使用实际截图、脱敏日志、版本标签，标明什么已实测、什么仅为推断，避免把当前外接屏故障描述成修复。
- [ ] 经所有者最终审阅后才公开；不得冒用上游维护者身份或宣称官方支持。

## 参考资料
[1401](https://github.com/nullmoth/1401) · [1401 贡献指南](https://github.com/nullmoth/1401/blob/main/CONTRIBUTING.md) · [WTLLegionOpenCore](https://github.com/watchthelight-labs/WTLLegionOpenCore) · [WTLI2CArrowLake](https://github.com/watchthelight-labs/WTLI2CArrowLake) · [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) · [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) · [BE200 候选 fork](https://github.com/lshbluesky/IntelBluetoothFirmware) · [BrcmPatchRAM / BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)。同系列 [AMD G6 ADR](https://github.com/Yangcheng811/ThinkBook-16p-2025-G6-ADR-Hackintosh) 只供参考，不直接复用 EFI。
