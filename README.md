# WinAppShelf

Windows 日常软件货架。只走 [winget](https://github.com/microsoft/winget-cli)，目录自己维护，不是把 `winget search` 整库倒进界面。

仓库：https://github.com/InsHomePgup/WinAppShelf

## 技术栈（已定）

仓里现在仍是 Tauri 2 + vanilla-ts 空壳。下面是动工后要用的栈，**尚未接入**。

| 层 | 选择 | 说明 |
|---|---|---|
| 壳 | Tauri 2 + Rust | WebView2 |
| 前端 | Vue 3 + Vite + TypeScript | 替换现在的 vanilla `src/` |
| UI | [shadcn-vue](https://www.shadcn-vue.com/) | 组件拷进仓库；底层 [Reka UI](https://reka-ui.com/) + Tailwind CSS v4 |
| 状态 | Pinia | 货架、已装、安装队列 |
| 路由 | Vue Router（`createWebHashHistory`） | 货架 / 详情 / 更新；Tauri 用 hash，不要 history |
| winget | Rust `std::process::Command` | 只在 `#[tauri::command]` 里 spawn；进度用 `emit` |
| 数据 | 无数据库 | 货架 `catalog.json`；已装/更新以 `winget` 为准；设置用本地 JSON |
| 包管理 | pnpm | |
| IPC | `@tauri-apps/api` | `invoke` / `listen`，前端不直接跑进程 |

明确不用：TDesign、Naive UI、Element Plus、Ant Design Vue、UnoCSS、`tauri-plugin-shell`（前端 spawn）、SQLite / 其它数据库。

包标识：`com.inshomepgup.winappshelf`

## 产品边界

做：

- 只管理 winget
- 只展示 curated 日常软件（微信 / QQ / Chrome / Telegram …）
- 商店卡片：浏览、筛选、详情、安装队列
- 升级只动货架里已装的包

不做：

- 再做一个 UniGetUI（全包管理器 + 全库搜索）
- 默认 `winget upgrade --all`
- Scoop / Chocolatey / pip / npm

## 开发

需要：Rust stable、Node 18+、pnpm、系统 WebView（Windows 上是 WebView2，Linux 上是 webkit2gtk-4.1）。

```bash
pnpm install
pnpm tauri dev
```

发布构建：

```bash
pnpm tauri build
```

目标机是 Windows。在 WSL 里 `tauri dev` 会出 Linux 窗口，只能验壳，不能验 winget。

## 目录

```
WinAppShelf/
├── index.html          # 前端入口
├── src/                # 页面（现在是模板 greet，可整页替换）
├── src-tauri/
│   ├── src/lib.rs      # Rust 命令，以后接 winget
│   ├── src/main.rs
│   └── tauri.conf.json
└── README.md
```

`src/main.ts` 里的 greet 只用来确认 `invoke` 通了，做界面时删掉即可。
