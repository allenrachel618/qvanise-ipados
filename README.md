# 努比亚平板 Pro（NT01 / qvanise）iPadOS 移植

本仓库用于 nubia Pad Pro（代号 `qvanise`，型号 `PQ83P02`；Qualcomm SM8650 骁龙 8 Gen 3 / Adreno 750 / 16 GiB RAM / 512 GiB UFS）的 **iPadOS** 移植。

## 路线与状态约定

- **推进顺序**：本项目按既定计划**优先推进 macOS 线**（见 [`allenrachel618/qvanise-macos`](https://github.com/allenrachel618/qvanise-macos)，目前已通过单次 `fastboot boot` 在真机启动至 XNU 内核并输出内核日志）。macOS 线稳定跑通后，再在原生 Apple Silicon Mac mini 上按同样的干净原生流程构建 iPadOS 并发布到本仓库。
- **目标基线**：iPadOS 27.0.1（`24A446`），arm64e，16 KiB 页；板级参数以适配 NT01（SM8650、`qvanisePkg`）的配置为准（注意上游部分仓库默认分支的 `board.toml` 是 sheng SM8550 配置，不可直接混用）。
- **构建原则**：全部在原生 macOS 主机上完成 IPSW 提取、`aea` 系统卷解密、内核与固件编译、APFS Data seed 和 UEFI/`bootimg` 打包，避免跨平台脚本在非原生环境产生差异。
- **发行包方向**：参考 [`yzddmr6/onepluspad-2pro-macos`](https://github.com/yzddmr6/onepluspad-2pro-macos) 的小体积 Release（自编译 `prebuilt-*.tar.zst` + `manifest.json` + SHA256 + 安装器）模式；**不在仓库或 Release 中上传任何 Apple 版权 IPSW / DMG 文件**。
- **安全约束**：真机验证默认只做经授权的单次 `fastboot boot` 内存启动（NT01 `boot_a`/`boot_b` 物理容量为 96 MiB，大镜像严禁刷入 boot 分区）；未经授权不刷写分区、不擦除、不切槽、不修改 GPT。

## 当前状态

- 仓库已初始化；代码配置、构建脚本与 Release 产物将在 macOS 线完成阶段性验证后逐步提交至本仓库。
