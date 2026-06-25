# VS Code × 容器 × 远程 × Codex/Claude Code 教程 PWA

## 上传到 GitHub Pages

1. 新建 GitHub 仓库，例如 `vscode-codex-claude-pwa`。
2. 上传本文件夹内所有文件：`index.html`、`manifest.webmanifest`、`service-worker.js`、`icons/`。
3. 打开仓库 Settings → Pages。
4. Source 选择 `Deploy from a branch`，Branch 选择 `main`，Folder 选择 `/root`。
5. 等待 GitHub Pages 生成网址。

## iPad / iPhone 添加到主屏幕

1. 用 Safari 打开 GitHub Pages 网址。
2. 点击分享按钮。
3. 选择“添加到主屏幕”。
4. 之后可像 App 一样打开，并支持基础离线缓存。

## 更新内容

修改 `index.html` 后，建议同时把 `service-worker.js` 里的 `CACHE_NAME` 版本号改成新版本，例如 `v2`，避免移动端继续使用旧缓存。
