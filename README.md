# 开源教程合集

一个放教程链接的小页面，GitHub Pages 托管：<https://nnkiirue99-maker.github.io/tutorials/>

- 数据都在 `links.json` 里（站点标题、分类、链接）。
- 页面底部点「开发者」，用一个只对本仓库有 Contents 读写权限的 fine-grained 令牌登录（Contents 加上时默认只读，要改成 Read and write），就能在网页上直接增删改链接和分类，每次保存会提交一次 `links.json`。
- 点卡片会在站内打开阅读页：GitHub 仓库显示 README，PDF 和 `.md` 链接直接在站内看（PDF 用 pdf.js 渲染）；开发者模式下能上传本地 PDF / `.md`，存进 `docs/`。Claude 分享页这类不允许嵌入的网址会在新标签页打开。
- 开发者模式只认仓库主人的令牌（登录时会核对 GitHub 账号）。
- 本地预览：`python3 -m http.server`，打开 `http://127.0.0.1:8000/?demo` 可以试编辑（演示模式不保存）。
- 排版和交互参考 Native 风格（见 `DESIGN.md`），颜色用自己的玫瑰粉色板；所有颜色、圆角、间距、字号、动效都在 `tokens.css` 里统一定义，自带深色模式。
