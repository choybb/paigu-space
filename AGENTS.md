# 我的博客 - AI 协作说明

## 项目概况
- Astro 静态博客，部署在 Cloudflare Workers（Static Assets），不使用 Pages
- 推送到 GitHub main 分支后，Workers Builds 自动部署

## 写文章的规矩
- 文章放在 src/content/blog/，文件名用英文短横线，如 my-first-post.md
- 开头必须有：title、description、pubDate、tags
- 图片放在 src/assets/文章名/ 下
- 正文用简体中文

## 操作规矩
- 改完先运行 npm run build，确认没报错再提交
- 不要擅自删除已有文章
- 每次 git 提交的说明用中文
