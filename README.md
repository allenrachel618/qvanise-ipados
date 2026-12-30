# 努比亚平板 Pro（NT01 / qvanise）iPadOS 移植

本仓库用于 nubia Pad Pro（代号 `qvanise`，型号 `PQ83P02`；Qualcomm SM8650 骁龙 8 Gen 3 / Adreno 750 / 16 GiB RAM / 512 GiB UFS）的 **iPadOS** 移植。
对应 iPadOS 线，与 macOS 线完全隔离；所有上传物按 `iPadOS` 前缀命名，避免与 macOS 线混淆。
联系方式：1017014456@qq.com

> 最后更新：2026-12-30 16:24 GMT+8（本轮阶段收尾，后续构建留待下次）

## 1. 路线与硬约束

- **推进顺序**：本项目按既定计划**优先推进 macOS 线**（见 [`allenrachel618/qvanise-macos`](https://github.com/allenrachel618/qvanise-macos)，macOS 已在 NT01 真机 RAM 启动进入 8 核 XNU 用户态 `/sbin/launchd` 并挂载本地 UFS APFS 根卷与 Data 卷）。macOS 线稳定跑通后，再在原生 Apple Silicon Mac mini 上按同样的干净原生流程构建 iPadOS 并发布到本仓库。
- **并行隔离**：iPadOS 线只在 Mac mini 独立目录 `/Users/chuzu/qvanise-ipad-work/` 操作；不修改 macOS 线 `/Users/chuzu/qvanise-work/`，不触碰平板 USB 与设备状态。
- **设备安全**：真机验证默认只做经授权的单次 `fastboot boot` 内存启动（NT01 `boot_a`/`boot_b` 物理容量为 96 MiB，大镜像严禁刷入 boot 分区）；未经授权不刷写分区、不擦除、不切槽、不修改 GPT 或工程 ABL。iPadOS 的 DSU 写入 / `fastboot boot` 需单独授权。
- **目标基线**：iPadOS 27.0.1（`24A446`），XNU 12377.121.6，arm64e，16 KiB 页（`sheng_ipados27_defconfig`）；板级参数以适配 NT01（SM8650、`qvanisePkg`）的配置为准（注意上游部分仓库默认分支的 `board.toml` 是 sheng SM8550 配置，不可直接混用）。
- **构建原则**：全部在原生 macOS 主机上完成 IPSW 提取、`aea` 系统卷解密、内核与固件编译、APFS Data seed 和 UEFI/`bootimg` 打包，避免跨平台脚本在非原生环境产生差异。
- **发行包方向**：参考 [`yzddmr6/onepluspad-2pro-macos`](https://github.com/yzddmr6/onepluspad-2pro-macos) 的小体积 Release（自编译 `prebuilt-*.tar.zst` + `manifest.json` + SHA256 + 安装器）模式；**不在仓库或 Release 中上传任何 Apple 版权 IPSW / DMG 文件**。

## 2. 仓库结构

| 路径 | 说明 |
| --- | --- |
| `iPadOS-qvanise/device/` | NT01 iPadOS 27.0.1 板级文本树（board.toml、porting.toml、configs、dts、scripts、patches、tests、feeds.toml 等，1371 个文本文件） |
| `iPadOS-qvanise/scripts/` | Mac mini 构建环境准备与离线预检脚本（`step*.py`） |
| `iPadOS-SYNC.md` | 命名、排除项与安全边界细则 |
| `README.md` | 本文件，iPadOS 线总览与接续说明 |

## 3. 当前进度（2026-12-30 16:24 阶段收尾）

**本轮已收尾，设备侧零触碰**（仍为 HyperOS 17 在线，无刷写、无 `fastboot boot`），Mac 端停在官方 `unixnu prelink` 全绿。

**已完成**
- Mac mini 独立工作区 `/Users/chuzu/qvanise-ipad-work/` 建立：UniXNU 本地树（含 feeds 与子模块）+ NT01 iPadOS 板级文本树；前置阻塞（feed BOM / `source_revision`、Xcode 27.2 `-Werror`、root policies 验证头、Ath12kWifi pinned 必需源、`startup.c` NT01 诊断块、板级 `inputs/` 路径）全部处理完毕。
- `unixnu status` → `defconfig sheng_ipados27_defconfig` → `unixnu tree` → 全部归档/组件审计与 XNU 内核编译链接通过。
- **官方 `unixnu prelink` 在 Mac 端全绿**：`0` stubbed / `0` missing，产出 `kernel.macho`（98,402,304 B）SHA256 `d6332d0d5647df242abad6870ed092bf7ff209f9033e3a1f7c48579b5ddc97bf`，与 WSL 已验证产物**逐字节一致**；`kernel.map.json`（`07dccf6a...`）亦一致。
- 主项目上游 `UniXNU/UniXNU` 文档与设备记录已同步至 `bd69c18a67`（`devices.toml`、`components.toml`、`docs/` 共 100 个文件）；保留 qvanise fork 的 donor 源码与 `NativeMetal` / `GopFramebuffer` 显示锚点 pin。

**工具链差异结论（已定位并绕过，非源码错误）**
- WSL 基线使用定制 LLVM 24.0.0git，Mac 使用 Xcode 27.2 / Apple clang 21.0.0；Mac 原生编译的 `__TEXT_EXEC` 大 `0x30000`（192 KiB），触发 `fileset_layout.py` 段布局碰撞；`-Os` 或局部优化会破坏 kext 符号配对。
- 另一个关键差异是 Mac 侧 `kits/XnuPrelink/fixtures/` 误用 `fileset-24A446-v57ap-symbols.json` 而缺少 `fileset-24A446-qvanise-symbols.json`，导致 matcher 签名不同、43 处符号无法配对；同步正确证据后 matcher 签名 `9c501ac9...` 与 WSL 完全一致。
- 当前官方 prelink 采用 WSL 已验证的 native kernel（SHA `8b6e8b05...`），在 Mac 上按官方命令复现出逐字节一致的 `kernel.macho`。

**后续再跑（本轮未做，勿当作已完成）**
1. Apple 派生 233 MB `manifest.bin` / `hashes.bin`（在 Mac 上按 UniXNU 原生流程直连苹果 CDN 生成；Apple 版权文件严禁上传 GitHub）
2. 真实 `build kernel` → `package` / `firmware` / `payload` / `bootimg`（NT01 `boot_a`/`boot_b` 各 96 MiB，boot.img 必须 < 96 MiB）
3. 真机单次 `fastboot boot` 验证（需用户单独授权；DSU 写入与真机启动均需单独授权）

## 4. Mac 原生复现与接续防坑

```bash
# 环境：Mac mini（Apple Silicon）、Xcode 27.2、zsh
cd /Users/chuzu/qvanise-ipad-work/UniXNU
./unixnu status
./unixnu defconfig sheng_ipados27_defconfig
./unixnu tree
./unixnu build kernel --dry-run -D /Users/chuzu/qvanise-ipad-work/device
# 注意：--dry-run 会用 Apple clang 21 重链并覆盖已验证 native kernel；
# 重跑官方 prelink 前先从 inputs/ 恢复 native kernel（SHA256 前缀 8b6e8b05）：
cp /Users/chuzu/qvanise-ipad-work/inputs/iPadOS-wsl-native.macho \
   /Users/chuzu/qvanise-ipad-work/UniXNU/out/qvanise/ipados-27.0.1-24A446/sheng_ipados27/tree/build/xnu/ios-obj/DEVELOPMENT_ARM64_BCM2837/mach.development.bcm2837.unstripped.noctf
./unixnu prelink -D /Users/chuzu/qvanise-ipad-work/device
# 后续阶段：
./unixnu build kernel -D /Users/chuzu/qvanise-ipad-work/device
```

环境变量由构建脚本注入：`DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`、`UNIXNU_ROOT`、`UNIXNU_DEVICE`、`UNIXNU_EDK2`、`UNIXNU_UNIQUE_CHIP_ID`（从本机安全目录读取，不入库）。
不要改全局 `-Os`、局部优化或对齐选项去追 WSL 代码体积，也不要放宽 prelink 回归检查标准；`kits/XnuPrelink/fixtures/` 必须保留 `fileset-24A446-qvanise-symbols.json`。

## 5. 同步与上传约定

- **GitHub（仅代码与文档）**：本仓库 `allenrachel618/qvanise-ipados`，提交信息以 `iPadOS:` 开头；只同步文本与脚本，不含 token、密码、Apple 版权固件、厂商专有二进制、`out/`、`.cache/`、`deps/`。
- **微云（非代码产物）**：根目录 `iPadOS-qvanise/`，文件名统一 `iPadOS-` 前缀（如 `iPadOS-device-tree-20261230.tar.gz`、`iPadOS-kernel-prelink-24A446-20261230.macho.gz`）；非代码产物只走微云，不再向 GitHub 新增上传。GitHub 上已有的历史非代码产物保留不动。
- **排除项**：token/凭据、含密码的交接文档（`*HANDOVER*`）、Apple 版权 IPSW/系统卷、厂商专有固件二进制。
- **接续入口**：新会话先读本机 `IPADOS-HANDOVER-2026-12-30.md` 与 `HANDOVER-DeepSeek.md`（含 Mac SSH、工具链、网络坑与防误判清单）；这两份文档含本机敏感信息，不上传云端。
