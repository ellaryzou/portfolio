# Ellary Portfolio

这是 Ellary 的个人作品集网站，已整理为适合 GitHub Pages 发布的版本。

## 发布文件

请把本文件夹里的所有内容上传到 GitHub 仓库根目录：

- `index.html`
- `assets/`
- `.nojekyll`
- `.gitignore`
- `README.md`

不要只上传 `index.html`，否则图片会丢失。

## 文件大小

本版本已将原本嵌入在 HTML 里的图片拆分到 `assets/` 文件夹中，没有压缩画质。所有单个文件均低于 GitHub 的 25MB 上传限制。

## GitHub Pages 发布步骤

1. 在 GitHub 新建仓库，例如 `ellary-portfolio`。
2. 上传本文件夹里的所有内容到仓库根目录。
3. 打开仓库 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选择 `main`，文件夹选择 `/root`。
6. 保存后等待部署完成。

## 注意

- 首页文件必须叫 `index.html`。
- `assets/` 必须和 `index.html` 保持同级。
- `.nojekyll` 用于避免 GitHub Pages 误处理静态资源。
- 页面使用 React、ReactDOM、Babel 和 Google Fonts 的在线 CDN，发布后访问网站需要联网加载这些资源。
