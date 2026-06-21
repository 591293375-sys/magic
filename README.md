# 玄夜塔罗 · Arcana Nocturna　—　塔罗 V1.0

一个**完整七十八张韦特塔罗**的在线占卜网页：引导抽牌、翻牌，并依据抽出的牌组综合出一段解读。整站为**单个自包含的 `index.html`**（除 Google Fonts 字体外无其他依赖），可直接部署为静态网站。

## ✦ 功能特性

- **完整 78 张牌**：22 张大阿尔卡那（手绘金线人物）+ 56 张小阿卡纳（权杖／圣杯／宝剑／星币，各 14 张）。
- **四种牌阵**：每日一牌、时光之流（三张）、抉择（三张）、圣三角（五张）。
- **魔法玄幻牌面**：发光金线、元素星云、内嵌星场、神圣几何暗纹、手抄本描金边框；西方秘术风格的卡背。
- **专业内置解读**：大牌主题判断、宫廷牌人物化、数字学、元素生克（相生／相克）、正逆位调性等。
- **AI 深度解读**（可选，见下方说明）。
- 纯前端、无后端、不收集任何数据；支持 `prefers-reduced-motion`。

## ✦ 在线访问

部署到 GitHub Pages 后，访问地址形如：

```
https://<你的用户名>.github.io/<仓库名>/
```

（开启 Pages 后把上面的占位替换成你的实际地址。）

## ✦ 本地运行

无需任何服务器，直接用浏览器打开 `index.html` 即可（Chrome / Edge / Safari / Firefox 均可）。

## ✦ 部署到 GitHub 并开启远程访问（GitHub Pages）

1. 在 GitHub 新建一个仓库（Public，公开），例如 `tarot`。
2. 把本目录中的 `index.html` 和 `README.md` 上传到仓库根目录
   （网页端：仓库页 → **Add file → Upload files** → 拖入文件 → **Commit changes**）。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment → Source** 选择 **Deploy from a branch**，
   Branch 选 `main`、目录选 `/ (root)`，点 **Save**。
5. 等待约 1 分钟，页面顶部会出现你的公开网址：`https://<用户名>.github.io/<仓库名>/`，
   把这个网址发给任何人即可远程访问。

> 因为入口文件名为 `index.html`，GitHub Pages 会自动以它作为站点主页，访问根网址就能直接打开。

## ✦ 关于「AI 深度解读」的重要说明

页面里的 **AI 深度解读** 按钮会调用 Anthropic 的接口生成更深入的解读。它依赖运行环境注入的鉴权，**仅在 Claude 应用内可用**。

- 部署到 **GitHub Pages（纯静态托管）后，这个按钮对访客不会生效**——请求会失败，并优雅回退为一句提示文案。
- **不影响其余所有功能**：抽牌、翻牌，以及**内置的专业综合解读**在静态站点上完全正常。

如果你希望线上也能用 AI 深度解读，需要自行搭一个带密钥的小型后端／Serverless 代理（用你自己的 Anthropic API Key 转发请求），再把页面里的请求地址指向该代理。需要的话我可以帮你写这个代理。

## ✦ 技术说明

- 单文件：HTML + 内联 CSS + 内联 JavaScript，全部矢量 SVG 绘制。
- 外部依赖仅 Google Fonts（Cinzel / Cormorant Garamond / Noto Serif SC），且以**非阻塞**方式加载；无网络时回退到系统衬线字体，页面照常显示。
- 不使用任何浏览器存储（localStorage / sessionStorage），不含表单提交。

## ✦ 许可

可自由用于个人用途。若需公开分发或商用，请自行补充合适的开源许可证（如 MIT）。

---

塔罗 V1.0 · 玄夜塔罗 / Arcana Nocturna
