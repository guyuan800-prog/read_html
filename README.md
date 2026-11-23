# 小说阅读器

单页 HTML 小说阅读器（记事本风格），支持导入文本 / docx 阅读。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `novel-reader`），设为 Public
2. 把本文件夹里的所有文件（`index.html`、`README.md`、`.nojekyll`）上传到仓库根目录
   - 网页端：仓库页面点 **Add file → Upload files**，拖入文件后 Commit
3. 进入仓库 **Settings → Pages**
4. **Source** 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/ (root)`，点 Save
5. 等 1～2 分钟，访问 `https://你的用户名.github.io/仓库名/`

> 注意：`.nojekyll` 是隐藏文件，上传时别漏掉（不传也能正常访问）。
