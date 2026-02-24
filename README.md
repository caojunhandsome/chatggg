# Vue 3（最新主线）项目模板

这个项目使用 **Vue 3 + Vite 5** 构建，并针对「不同内置浏览器」做了兼容配置（例如微信、QQ、部分企业 App WebView）。

## 关键兼容策略

- 使用 `@vitejs/plugin-legacy` 生成 legacy 包。
- 启用 `modernPolyfills` 自动注入必要 Polyfill。
- 指定目标浏览器：`iOS >= 11`、`Android >= 7` 与 `defaults`。
- 在 `index.html` 中补充 `viewport-fit=cover` 与 `X-UA-Compatible` 元信息。

## 启动方式

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
npm run preview
```
