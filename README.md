# my-docs 开源软件开发课程文档

本项目使用 MkDocs + Material 主题编写技术文档，并通过 GitHub Actions 在代码推送到 `main` 分支后自动构建、部署到 `gh-pages` 分支，最终发布为 GitHub Pages 静态网站。

## 文档目录

- `docs/index.md`：首页（个人信息与导航）
- `docs/about.md`：关于本项目
- `docs/guide.md`：使用指南
- `docs/api.md`：API 参考
- `mkdocs.yml`：站点名称、主题与导航配置
- `.github/workflows/deploy.yml`：自动构建与部署工作流

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

## 网站地址

https://hfauehuoifjoajf.github.io/my-docs/
