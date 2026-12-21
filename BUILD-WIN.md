# Windows 构建记录（本分支）

当前基线：上游 `JamesQiu2005/SpektraLab` 分支 `Windows_Linux_v2`，提交 `1546f5fb`（2026-12-13）
= Windows **2.0.0-alpha.3 + alpha4 修复**（alpha.3 发布提交为 `44d05315`，11-23）。

上一版基线（1.3.4，`aaec952`，11-03）保留在标签 `v1.3.4-win64` 上。

## 本分支相对上游的改动

| 文件 | 改动 |
|---|---|
| `engine/setup-codecs.ps1` | libpng-1.6.59 的 SHA-256 换成 GitHub tag 归档的哈希（sourceforge 在本机只返回 HTML 页面） |
| `packaging/` | 免管理员安装/卸载脚本（拷到 `%LOCALAPPDATA%`，建桌面与开始菜单快捷方式） |
| `docs/` | 使用说明、构建说明、对社区维护版的功能对比分析 |
| `BUILD-WIN.md` | 本文件 |

除此之外，渲染、界面与构建逻辑均与上游一致（除下文明确列出的排除目录）。

## 未纳入本分支的目录（有意为之）

为控制仓库体积，以下内容不在 `win-build` 分支上，上游仓库完整保留：

- `modern_UI/`、`screenshots/`、`.github/` —— macOS 界面、宣传图、CI 配置
- `desktop/design/` —— 设计稿 SVG（约 34 MB）
- `desktop/assets/icon/` —— 图标设计源 SVG（约 15 MB；运行所需图标在 `desktop/src-tauri/icons`）
- `engine/resources/DI/*.cube` —— 两张 Cineon DI 色彩表（约 14 MB，仅 DI 视图用）

## 同步方式（2026-12-21）

本次同步时 `github.com` 的 git 传输反复被重置，因此改用 GitHub API 差量同步：
取上游 `Windows_Linux_v2` 的递归树，按 blob 哈希与本地比较，仅拉取 311 个变化的
文件（6.2 MB），并删除上游已移除的 121 个文件（Metal 源码、macOS 专用代码等）。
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

## 构建状态

- 1.3.4（`aaec952`）：已完整构建并验证（CTest 45/45、前端 423 测试、端到端通）。
- 2.0.0-alpha.3（`1546f5f`）：**源码已同步，尚未在本机重新构建**。
  上游此版改动了 `engine/setup-libraw.ps1`、`engine/setup-lens-codecs.py`、
  `engine/setup-codecs.ps1`，并新增 `desktop/crates/spk-library`、`spk-scheduler`，
  重新构建前需要先按新版脚本刷新依赖。构建与验证结果待补。

## 依赖踩坑（1.3.4 时记录，2.0 需复核）

`setup-lens-codecs.py` 默认从 `wrapdb.mesonbuild.org` 取 zlib / pcre2 的补丁包，
该域名在某些网络下完全不可达。当时的手工替代方案：

1. zlib 1.3.1、pcre2 10.44 用 CMake 自行构建到同一前缀
2. libffi 用 git 从 `gitlab.freedesktop.org/gstreamer/meson-ports/libffi` 取（pin `83d0cfd`）
3. `proxy-libintl` 放到 `glib-*/subprojects/proxy-libintl`（pin `33934de`）
4. 额外补一个 `libz.a`（zlib 的 CMake 只产出 `libzlibstatic.a`）

另外 GitHub 的 git 传输在这台机器上需要 `-c http.sslBackend=openssl`，
否则报 `schannel: SEC_E_NO_CREDENTIALS`。

## 已知限制

- `contrast_mask` 在 1.3.4 被引擎拒绝（v2 中相关 Metal/host 代码已移除，需复核现状）
- Nikon HE / HE* 支持取决于上游版本
- 未签名 exe，首次运行需过 SmartScreen
- 不要放在带 `Everyone:(DENY)(DC)` ACL 的目录下，WebView2 会建不了环境
