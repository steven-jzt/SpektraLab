# Windows 构建记录（本分支）

当前基线：上游 `JamesQiu2005/SpektraLab` 分支 `Windows_Linux_v2`，提交 `1546f5fb`（2026-12-13）
= Windows **2.0.0-alpha.3 + alpha4 修复**（alpha.3 发布提交为 `44d05315`，11-23）。

上一版基线（1.3.4，`aaec952`，11-03）保留在标签 `v1.3.4-win64` 上。

## 本分支相对上游的改动

| 文件 | 改动 |
|---|---|
| `engine/setup-codecs.ps1` | libpng-1.6.59 的 SHA-256 换成 GitHub tag 归档的哈希（sourceforge 在本机只返回 HTML 页面） |
| `packaging/` | 免管理员安装/卸载脚本（1.3.4 时期写的，2.0 的可执行文件名与数据目录已变，需按下方说明调整） |
| `docs/` | 使用说明、构建说明、对社区维护版的功能对比分析 |
| `BUILD-WIN.md` | 本文件 |

除此之外，渲染、界面与构建逻辑均与上游一致（除下文明确列出的排除目录）。

## 2.0.0-alpha.3 构建结果（2026-12-21，本机）

| 项 | 结果 |
|---|---|
| 依赖 | LibRaw 换为新 pin `42f89c1`（0.23.0-Snapshot202611，脚本自动下载并校验 SHA-256）；export codecs、input codecs、lens codecs 的 pin 未变，直接复用 1.3.4 时编译好的前缀 |
| 引擎 + 宿主 | 重新配置并编译成功（GCC 16.2 / MinGW，478 s） |
| CTest | **48 / 48 通过**（含 `spk_host_cineon_workflow`、`spk_host_no_film_workflow` 等；前提是 `engine/resources/DI` 两张色彩表存在） |
| 前端 | `npm install` 后 `npm test`：561 通过、1 skipped；`tests/design/tokens.test.ts` 因排除 `desktop/design/` 而失败（该测试读取 34 张设计稿 SVG，见下） |
| 外壳 | `npm run tauri build -- --no-bundle` 成功（3m29s），产物 `spektralab-v2.exe` |
| 运行 | 自建目录启动成功：`SpektraLab 2.0.0-alpha.3 starting on windows`，引擎 Intel Arc 155 ms 就绪；打开 1600×1067 PNG、出图正常；spklib 辅助进程与 scheduler 均正常 |

### 2.0 与 1.3.4 的构建差异（重要）

- 产品名 / 可执行文件：Windows 配置在 `desktop/src-tauri/tauri.windows.conf.json`，
  `productName = "SpektraLab v2"`，`mainBinaryName = "spektralab-v2"`，**数据目录标识改为
  `app.spektralab.desktop.v2`**（与 1.3.4 的设置/图库分开）。
- 新增辅助进程 **`spklib-host.exe`**（图库功能，来自 `vendor/spklib/windows-x64/`），
  必须放在 `spektralab-host.exe` 同目录；本仓库已加入 `vendor/spklib/`。
- `desktop/src-tauri` 现在是 Cargo workspace，额外包含 `desktop/crates/spk-scheduler`、
  `desktop/crates/spk-library`。
- `desktop/tests/design/tokens.test.ts` 需要 `desktop/design/`（34 张 SVG + INDEX.md，约 34 MB）。
  本分支为控制体积没有纳入；若要让该测试通过，从上游取这个目录即可。

## 未纳入本分支的目录（有意为之）

为控制仓库体积，以下内容不在 `win-build` 分支上，上游仓库完整保留：

- `modern_UI/`、`screenshots/`、`.github/` —— macOS 界面、宣传图、CI 配置
- `desktop/design/` —— 设计稿 SVG（约 34 MB；仅 `tokens.test.ts` 需要）
- `desktop/assets/icon/` —— 图标设计源 SVG（约 15 MB；运行所需图标在 `desktop/src-tauri/icons`）
- `engine/resources/DI/*.cube` —— 两张 Cineon DI 色彩表（约 14 MB；CTest 的 DI/无胶片工作流需要，已单独加入本分支）

## 同步方式（2026-12-21）

本次同步时 `github.com` 的 git 传输反复被重置，因此改用 GitHub API 差量同步：
取上游 `Windows_Linux_v2` 的递归树，按 blob 哈希与本地比较，仅拉取变化的文件，
并删除上游已移除的文件（Metal 源码、macOS 专用代码等）。
git 方式可用的环境下直接 `git fetch upstream Windows_Linux_v2` 即可。

## 构建环境（全部装在用户目录，无需管理员）

| 组件 | 版本 | 来源 |
|---|---|---|
| MinGW-w64 | GCC 16.2.0 | w64devkit 2.11 |
| CMake / Ninja | 4.4.4 / 1.13.0 | pip |
| glslangValidator | 16.6.0 | 从源码编译 |
| Rust | 1.99.1 `x86_64-pc-windows-gnu` | rustup |
| Node / npm | 24.15 / 11.x | — |
| Meson | 1.12.1 | pip（GLib 用） |

## 依赖踩坑（1.3.4 时记录，2.0 已确认仍适用）

`setup-lens-codecs.py` 默认从 `wrapdb.mesonbuild.org` 取 zlib / pcre2 的补丁包，
该域名在某些网络下完全不可达。当时的手工替代方案：

1. zlib 1.3.1、pcre2 10.44 用 CMake 自行构建到同一前缀
2. libffi 用 git 从 `gitlab.freedesktop.org/gstreamer/meson-ports/libffi` 取（pin `83d0cfd`）
3. `proxy-libintl` 放到 `glib-*/subprojects/proxy-libintl`（pin `33934de`）
4. 额外补一个 `libz.a`（zlib 的 CMake 只产出 `libzlibstatic.a`）

另外 GitHub 的 git 传输在这台机器上需要 `-c http.sslBackend=openssl`，
否则报 `schannel: SEC_E_NO_CREDENTIALS`。

## 已知限制

- 未签名 exe，首次运行需过 SmartScreen
- 不要放在带 `Everyone:(DENY)(DC)` ACL 的目录下，WebView2 会建不了环境
- 2.0 的完整 NSIS 安装包需要 `makensis` 与 `node scripts/package.mjs windows`，本机尚未验证
