# Dunova AI Brand Diagnosis

静态品牌 GMV 异动诊断展示页，使用脱敏模拟数据，不含数据库、后端或外部字体/CDN 依赖。

## 本地预览

直接双击 `index.html`，或在项目目录运行 `npx serve .`。

## 部署到 Vercel

将此目录推送至 GitHub 后，在 Vercel 选择 **Add New → Project** 并导入仓库。框架预设选择 **Other**，无需填写构建命令或输出目录，点击 Deploy 即可。

## 内容修改

`app.js` 顶部的 `DATA` 保存所有脱敏模拟数据；`styles.css` 控制视觉样式；页面结构在 `index.html`。
