# AGENTS.md

本仓库是 DeepSeek Harness 桌面端的 Linux 打包工程，不含应用源码：上游代码由
`scripts/fetch-upstream.sh` 取到 `upstream/`（不入库），这里只放补丁、PKGBUILD 和脚本。

## 核心规则

- 改代码或文档前先把方案给维护者过目；不要自行 push、打 tag 或改 GitHub release。
- 常规变更（上游同步 `sync/v<上游版本号>`、补丁、构建/CI、新功能、复杂修复）统一从最新 `master` 切短期分支并走 PR；仅明显错别字、格式调整等极小低风险文档修正允许直接提交 `master`。严禁对 `master` 执行 force push；分支前缀与 PR 合并策略以 [CONTRIBUTING.md](CONTRIBUTING.md) 为准。
- [README.md](README.md) 只写重点，如非必要不写讨论、研究、决策或修改等过程；与 [README.en.md](README.en.md) 必须同步修改。

## 发版流程

从跟上游到发版走固定的 14 站（按 `AGENTS.local.md` 走）。两条必须守住：

- **不跨站**：一站做完、判据过了才进下一站；「继续」只表示做完当前这一步。
- **tag 铁律**：上游同步在 `sync/v<上游版本号>` 分支完成空跑 CI 与装机后再合并入 `master`，打 tag 前须核对 `master^{tree}` 与空跑 `headSha^{tree}` 一致（代码树逐字节相同），且 tag 绝不重打。

## 相关文档

- 补丁系列的编号、每块在解决什么、有哪些约束：[patches/README.md](patches/README.md)
- 用户可见行为、支持矩阵、构建方式：[README.md](README.md)
- 分支命名、PR 合并策略与收录边界：[CONTRIBUTING.md](CONTRIBUTING.md)

## 开发须知

- 每个补丁都是相对 [PKGBUILD](PKGBUILD) 里 `_tag` 那个 commit 的 diff；改 `_tag` 就要同步重做补丁，
  否则 `scripts/apply-patches.sh` 直接失败。
- [pkgbuild/](pkgbuild/) 是 `scripts/pkgbuild-dir.sh` 生成的可直接 `makepkg` 的摊平目录
  （makepkg 只在同目录按 basename 找本地 source），不要手改；改了根 PKGBUILD 就重新生成。
- 构建与验证都走 `scripts/`：`fetch-upstream.sh`、`apply-patches.sh`、`build.sh`、`verify.sh`。
  隔离数据目录用 `DSH_DESKTOP_LINUX_HOME`（默认 `/tmp/dsh-desktop-test`），脚本刻意不继承 `DSH_HOME`。
- 结束应用用 `pkill -f '[d]eepseek-harness$'`；`pkill -x deepseek-harness` 打不中（comm 被截成 `deepseek-harnes`）。

## 本 fork 相对原项目的本地改动

同步上游（拿原项目的 `patches/` 与 `PKGBUILD` 当基线）时必须保住下面这些，不能当成旧内容删掉。

| 文件 | 本地修改 |
|---|---|
| `patches/0003-electron-builder-linux-configuration.patch` | **增补**（不是新补丁）：deb/rpm 的 `fpm` 声明 `libdbusmenu-glib4`；接管 `afterInstall` 指向 `apps/desktop/scripts/linux-after-install.sh`（上游模板 + 清掉升级遗留的空 `node_modules` 目录）。补丁里带「本 fork 增补」注释 |
| `patches/0019-desktop-linux-frameless-caption.patch` | **新增**：普通模式主窗 `frame: false`、自绘最小化 / 最大化 / 关闭（`dsh-desktop:window-controls` / `window-controls-state` 两个 IPC，preload 在 caption 座位上画按钮）；玻璃模式保留原生边框。**不要采用原项目同号的 `0019-desktop-linux-frameless.patch`**（`titleBarOverlay` + opt-in 版），两者只能留一个 |
| `patches/0020-desktop-linux-tray-glass-switch.patch` | **新增**：托盘「玻璃模式」勾选项 + 重启确认框，`settings.json` 的 `appearance.glass` 持久化；排在 `0018` / `0019` 之后 |
| `dsh-desktop-linux.install` | `_prune_empty_node_modules` 及其 `post_install` / `post_upgrade` 调用 |
| `scripts/verify.sh` | `PATCH_COVERAGE` 里 `0019` / `0020` 的登记、产物 bundle 断言（窗口控制通道、preload 按钮动作、托盘勾选项）、对应 `0006` 的品牌断言 |
| `README.md` / `README.en.md` | 「这个 fork 与原项目的区别」章节与已知限制里的 NAN 条目，中英必须同步 |
| `docs/screenshot*.png` | 本 fork 实际运行画面 |
| `PKGBUILD` | `source` / `sha256sums` 覆盖 `0020`（其余条目是原项目的） |
| `AGENTS.md` 本文件 | 这一节 |
| `.gitignore` | 忽略本地构建工具链 `/.toolchain/`（本机装 Node/pnpm 与构建日志的地方，不入库） |

已退役、不要恢复：`0021-desktop-linux-official-branding.patch`（官方品牌，原项目 `0006` 已实现）。
原项目的 `0019-desktop-linux-frameless.patch` 也不采用（见上）。编号 `0014` / `0015` 作废，空号不复用。
