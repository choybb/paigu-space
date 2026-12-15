# 我的博客 - AI 协作说明

## 项目概况
- Astro 静态博客，采用 Galley 主题（默认 Almanac 外观，可在 `src/styles/themes/` 切换）
- 部署在 Cloudflare Workers（Static Assets，Worker 名 `paigu-space`），不使用 Pages
- 推送到 GitHub `main` 分支后，Workers Builds 自动构建部署

## 写文章的规矩
- 文章放在 `src/content/blog/`，文件名用英文短横线，如 `my-first-post.md`（纯 Markdown，不使用 MDX）
- 开头 Frontmatter 必须包含：`title`、`description`、`date`（`YYYY-MM-DD`）、`author`（对应 `src/content/authors/` 文件名，默认 `ecc`）、`tags`、`image`、`imageAlt`
- 图片放在 `public/images/blog/` 下，在文章中以 `/images/blog/xxx.webp`（或对应扩展名）引用
- 正文用简体中文；站点界面文案集中在 `src/data/site.json` 与 `src/data/navigation.json`
- 如需使用图表、对比表、时间线、步骤条等嵌入块，字段规范以 `CONTENT-GUIDE.md` 和 `src/content.config.ts` 为准

## 操作规矩
- 改完先运行 `npm run build`，确认没报错再提交
- 不要擅自删除已有文章
- 每次 git 提交的说明用中文
