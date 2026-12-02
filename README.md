# Harness 商业化计费模型 V2.6

这是一个可直接在浏览器中打开的单页 HTML 测算工具。

## 在线访问

GitHub Pages 发布完成后：

https://zhengxianlu181-blip.github.io/token/

## 发布方式

仓库通过 GitHub Actions 自动发布 GitHub Pages。首次启用时，请进入：

**Settings → Pages → Build and deployment → Source → GitHub Actions**

保存后，在 **Actions** 页面运行工作流 Deploy Harness calculator to GitHub Pages；之后每次更新 index.html 并推送到 main，都会自动重新部署。

## 文件

- index.html：V2.6 交互式测算页面
- .github/workflows/deploy-pages.yml：GitHub Pages 自动部署工作流

本工具为内部测算稿。页面中的默认用量、成本及价格假设应结合真实供应商账单和业务数据校准。
