# 开源教程合集

一个放教程链接的小页面，GitHub Pages 托管：<https://nnkiirue99-maker.github.io/tutorials/>

- 数据都在 `links.json` 里（站点标题、分类、链接）。
- 页面底部点「开发者」，用一个只对本仓库有 Contents 读写权限的 fine-grained 令牌登录，就能在网页上直接增删改链接和分类，每次保存会提交一次 `links.json`。
- 本地预览：`python3 -m http.server`，打开 `http://127.0.0.1:8000/?demo` 可以试编辑（演示模式不保存）。
