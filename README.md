# AI Character Generator

一站式 AI 角色生成工具 - 输入描述，AI 同时生成角色图片和人物设定卡

## 项目文档

- [MVP 需求文档 (Markdown)](./ai-character-generator-mvp-prd.md)
- [MVP 需求文档 (PDF)](./ai-character-generator-mvp-prd.pdf)

## 项目概述

**产品定位：** 一站式 AI 角色生成工具，用户输入描述后，AI 同时生成角色图片和人物设定卡，一键下载完整角色包。

**目标用户：** TRPG 玩家（DnD、跑团）、动漫爱好者、游戏开发者、小说作者

**核心价值：**
- 一站式：图片 + 文本一次生成
- 快速：30 秒内完成角色创建
- 专业：针对不同场景提供专业模板

## 技术栈

- **前端：** Next.js 14 + Tailwind CSS
- **部署：** Cloudflare Pages + Workers
- **数据库：** Cloudflare D1
- **存储：** Cloudflare R2
- **AI 服务：** OpenAI/Anthropic (文本) + fal.ai Flux (图片)

## 开发计划

- Phase 1: 技术验证 (1-2 天)
- Phase 2: MVP 开发 (2-3 周)
- Phase 3: SEO 页面 (1-2 周)
- Phase 4: 测试优化 (1 周)

## License

MIT
