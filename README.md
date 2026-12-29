# 航天基地 · URL生成器（手机版）

单文件静态网页，无构建步骤、无框架依赖。

## 线上地址

**https://space-station-url.onrender.com**

托管在 Render Static Site（免费版），推送到 `main` 自动重新部署。

## 结构

```
site/index.html   页面本体（HTML + 内联 CSS + 原生 JS）
```

## 内容

- 星空背景 + 流星
- 欢迎弹窗「欢迎来到航天基地」
- 随机生成 `www.三位数字 + 两个相同字母.com` 形式的网址
- 点击「验证生成」逐个探测可访问性，通过后可用「进入网址」打开

## 本地预览

直接用浏览器打开 `site/index.html` 即可。

## 部署

- **Render**：New → Static Site → 选本仓库 → Branch `main`、Build Command 留空、Publish Directory `site`。
