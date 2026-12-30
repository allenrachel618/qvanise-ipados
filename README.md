# iPadOS-qvanise：NT01 iPadOS 27.0.1 移植线

NT01（nubia Pad Pro / qvanise，SM8650 骁龙 8 Gen 3 + Adreno 750）的 iPadOS 移植代码与构建说明仓库。
本仓库对应 **iPadOS 线**，与 macOS 线完全隔离；所有上传物按 `iPadOS` 前缀命名，避免与 macOS 线混淆。

> 最后更新：2026-12-30 13:25 GMT+8

## 1. 路线与硬约束

- **顺序**：先在 Mac mini 上完成 macOS 线（含真机单次 `fastboot boot` 验证成功），再在 Mac mini 上按同样流程原生构建 iPadOS 所需产物并上传本仓库。
- **并行隔离**：iPadOS 线只在 Mac mini 独立目录 `/Users/chuzu/qvanise-ipad-work/` 操作；不修改 macOS 线 `/Users/chuzu/qvanise-work/`，不触碰平板 USB 与设备状态。
- **设备安全**：未获单独明确授权，禁止刷写、擦除、切槽、修改 GPT 或工程 ABL；启动验证仅做经授权的单次 `fastboot boot`（iPadOS 的 DSU 写入 / `fastboot boot` 需单独授权）。
- **目标基线**：iPadOS 27.0.1（24A446），XNU 12377.121.6，16 KiB 页（`sheng_ipados27_defconfig`）；NT01 SM8650 板级配置源自适配 NT01 的 `UniXNU-qvanise/kernel/board.toml`（不采用上游 sheng SM8550 配置）。
- **发行包方向**：参考小体积 Release（自编译 `prebuilt-*.tar.zst` + `manifest.json` + SHA256 + `installer.img`）模式；不向 GitHub 上传 Apple 版权 IPSW 或系统卷文件。

## 2. 仓库结构

| 路径 | 说明 |
| --- | --- |
| `iPadOS-qvanise/device/` | NT01 iPadOS 27.0.1 板级文本树（board.toml、porting.toml、configs、dts、scripts、patches、tests、feeds.toml 等，1371 个文本文件） |
| `iPadOS-qvanise/scripts/` | Mac mini 构建环境准备与离线预检脚本（`step*.py`） |
| `iPadOS-SYNC.md` | 命名、排除项与安全边界细则 |
| `README.md` | 本文件，iPadOS 线总览与接续说明 |

仅同步文本与脚本，不含 token、密码、Apple 版权固件、厂商专有二进制（`.mbn` / `.tlv` / `.mdt` / `.bin` 等）、`out/`、`.cache/`、`deps/`。

## 3. 当前进度（2026-12-30 13:25）

**已完成**
- Mac mini 独立工作区 `/Users/chuzu/qvanise-ipad-work/` 建立：UniXNU 本地克隆（871 MB，含 feeds 与子模块）+ NT01 iPadOS 板级文本树
- 前置阻塞处理：feed BOM / `source_revision`、Xcode 27.2 `-Werror` 追加 `-Wno-incompatible-sysroot`（124 文件 / 157 处）、root policies 验证头、Adreno 源与 GPU/厂商固件缓存、`proprietary-files.txt`
- `unixnu status` → `defconfig sheng_ipados27_defconfig` → `unixnu tree` 全通过；kernel dry-run 已过组件审计与归档 16/17（NativeLegacyDisplay、AppleKeyStoreState、NativeGOPPresenter、ShengUfs、ShengHidInput、ShengInputTransport 等）

**当前卡点**
- 归档 19 `build-gop-legacy-display-27` 需要 Ath12kWifi 的 Linux pinned 源（commit `458c6079`）。kernel.org 卡死、GitHub codeload 188 MB 下载截断并触发 429、git fetch 超时；Mac 端已留自动恢复脚本（`logs/step3_ath12k_fetch2.py`，最多 10 次重试），解包成功后自动重启 kernel dry-run。

**未开始**
- Apple 派生 233 MB `manifest.bin` / `hashes.bin`（留待 Mac 直连苹果 CDN 按 UniXNU 原生流程生成）
- dry-run 全绿后的真实 `build kernel` → `package` / `firmware` / `payload` / `bootimg`（boot.img < 96 MiB）

## 4. Mac 原生复现流程

```bash
# 环境：Mac mini（Apple Silicon）、Xcode 27.2、zsh
cd /Users/chuzu/qvanise-ipad-work/UniXNU
./unixnu status
./unixnu defconfig sheng_ipados27_defconfig
./unixnu tree
./unixnu build kernel --dry-run -D /Users/chuzu/qvanise-ipad-work/device
# dry-run 通过后：
./unixnu build kernel -D /Users/chuzu/qvanise-ipad-work/device
```

环境变量由构建脚本注入：`DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`、`UNIXNU_ROOT`、`UNIXNU_DEVICE`、`UNIXNU_EDK2`、`UNIXNU_UNIQUE_CHIP_ID`（从本机安全目录读取，不入库）。详细网络坑与本地路径见本机交接文档 `IPADOS-HANDOVER-2026-12-30.md`（不上云）。

## 5. 同步与上传约定

- **GitHub（代码）**：本仓库 `allenrachel618/qvanise-ipados`，提交信息以 `iPadOS:` 开头；Mac 直连 git 正常，优先在 Mac 上推送。
- **微云（产物）**：根目录 `iPadOS-qvanise/`，文件名统一 `iPadOS-` 前缀（如 `iPadOS-device-tree-20261230.tar.gz`）；上传在 Mac 端执行（zsh 环境 token，实测约 820 KB/s）。
- **排除项**：token/凭据、含密码的交接文档（`*HANDOVER*`）、Apple 版权 IPSW/系统卷、厂商专有固件二进制、构建输出与缓存。
- **接续入口**：新会话先读本机 `IPADOS-HANDOVER-2026-12-30.md` 与 `HANDOVER-DeepSeek.md`（含 Mac SSH、工具链、网络坑与防误判清单）；这两份文档含本机敏感信息，不上传云端。

## 6. Mac 原生重跑结果（2026-12-30 13:56）

- 已从 WSL 精确转移 Ath12k pinned 必需源（16.6 MB，linux commit `458c6079` / freebsd `95719d8a`）、`startup.c` NT01 诊断块（117 行，v16–v26 符号）、`DarwinBoot.efi`（50 KB）与 `fileset-reference` 内核（16.3 MB）；Mac 侧 `board.toml` 两处 WSL 绝对路径已改为 `inputs/` 本地路径。
- `unixnu build kernel --dry-run` 已通过全部归档/组件与 XNU 内核编译链接（`mach.development.bcm2837` built，无未定义符号），推进到 `prelink`。
- **当前卡点**：Xcode 27.2（Apple clang 21.0.0）生成内核 28,575,936 B，比 WSL 工具链基线 28,074,280 B 大 501,656 B；`fileset_layout.py` 判定 `code_end=0xfffffff00b864000 > data_va=0xfffffff00b834000`（excess `0x30000`）。属工具链版本导致的段布局溢出，非源码错误。为节省热点流量，暂不下载对齐的旧版 Xcode 工具链。
