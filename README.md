# Win App Store

Windows 日常软件商店壳。只走 [winget](https://github.com/microsoft/winget-cli)，货架是自己维护的目录，不是把 `winget search` 整库倒进界面。

当前只是 Tauri 2 空壳：窗口能开、Rust ↔ WebView IPC 能通。界面、目录、安装/升级都还没做。

仓库：https://github.com/InsHomePgup/win-app-store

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

## 技术栈

| 层 | 选择 | 说明 |
|---|---|---|
| 壳 | Tauri 2 + WebView2 / WebKit | 体积小，Windows 上装完能直接 `winget` |
| 前端 | Vite + vanilla TypeScript | 方便后面换成 Vue + TDesign |
| 后端 | Rust（`src-tauri`） | 以后在这里 spawn `winget` |

包标识：`com.inshomepgup.winappstore`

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
win-app-store/
├── index.html          # 前端入口
├── src/                # 页面（现在是模板 greet，可整页替换）
├── src-tauri/
│   ├── src/lib.rs      # Rust 命令，以后接 winget
│   ├── src/main.rs
│   └── tauri.conf.json
└── README.md
```

`src/main.ts` 里的 greet 只用来确认 `invoke` 通了，做界面时删掉即可。
