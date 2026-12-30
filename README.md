# qvanise-ipados

NT01（nubia Pad Pro，qvanise，SM8650 骁龙 8 Gen 3 + Adreno 750）的 iPadOS 移植仓库。

## 路线约定

- 优先完成 macOS 线（Mac mini 原生构建与真机 RAM 启动验证）；macOS 跑通后，再在 Mac mini 上按同样流程原生构建 iPadOS 并发布到本仓库 Release。
- iPadOS 目标基线：iPadOS 27.0.1（24A446），XNU 12377.121.6，16 KiB 页（sheng_ipados27_defconfig）；NT01 SM8650 板级配置源自适配 NT01 的 UniXNU-qvanise/kernel/board.toml（不采用上游 sheng SM8550 配置）。
- 发行包方向：参考 yzddmr6/onepluspad-2pro-macos 的小体积 Release（自编译 prebuilt-*.tar.zst + manifest.json + SHA256 + installer.img）模式；不向 GitHub 上传 Apple 版权 IPSW 或系统卷文件。
- 安全约束：未获单独明确授权不刷写分区、不擦除、不切槽、不改 GPT；启动验证仅做经授权的单次 fastboot boot。
