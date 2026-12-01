# math-wiki

个人数学题库，使用 MkDocs Material 构建，通过 GitHub Actions 自动部署到 GitHub Pages。

站点地址：https://ljx2013.github.io/math-wiki/

## 本地预览

```bash
pip install -r requirements.txt
mkdocs serve
```

## 部署

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动构建并发布。
首次使用请在仓库 Settings → Pages 中把 Build and deployment 的 Source 设为 **GitHub Actions**。
