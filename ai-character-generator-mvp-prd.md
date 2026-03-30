# AI Character Generator - MVP 需求文档 (PRD)

**项目名称：** AI Character Generator  
**版本：** MVP v1.0  
**文档日期：** 2026-03-30  
**负责人：** Qy

---

## 1. 项目概述

### 1.1 产品定位

一站式 AI 角色生成工具，用户输入描述后，AI 同时生成角色图片和人物设定卡，一键下载完整角色包。

### 1.2 目标用户

- **主要用户：** TRPG 玩家（DnD、跑团）
- **次要用户：** 动漫爱好者、游戏开发者、小说作者
- **用户痛点：**
  - 现有工具需要在多个平台间切换（ChatGPT 写设定 + Midjourney 画图 + 手动整理）
  - CharacterAI 等工具限制多、体验差
  - 缺少完整的角色创建解决方案

### 1.3 核心价值

- **一站式：** 图片 + 文本一次生成
- **快速：** 30 秒内完成角色创建
- **专业：** 针对不同场景（DnD/动漫/奇幻）提供专业模板

---

## 2. MVP 功能范围

### 2.1 核心功能（必做）

#### 功能 1：角色描述输入
- 用户在主页输入角色描述（文本框）
- 支持自由文本输入（100-500 字）
- 提供示例 prompt 引导用户

#### 功能 2：AI 生成角色
- **文本生成：** 调用 OpenAI/Anthropic 生成角色设定卡
  - 包含：姓名、种族、职业、背景故事、性格特点、能力值
  - 输出格式：JSON
- **图片生成：** 调用 fal.ai Flux 生成角色立绘
  - 尺寸：1024x1024 或 768x1024
  - 风格：根据场景自动适配

#### 功能 3：结果展示
- 左侧展示角色图片
- 右侧展示角色设定卡（格式化显示）
- 生成时间：显示进度条

#### 功能 4：下载功能
- 下载角色图片（PNG）
- 下载角色设定卡（JSON 或 PDF）
- 一键下载完整包（ZIP）

### 2.2 场景页面（SEO 优先）

#### 主页（/）
- 目标关键词：AI 角色生成器、AI Character Generator
- 通用输入框，无特定场景限制

#### 动漫页面（/anime）
- 目标关键词：AI 动漫角色生成器
- 独立字段：发色、眼睛颜色、服装风格、动漫风格（少年/少女/热血）

#### DnD 页面（/dnd）
- 目标关键词：龙与地下城角色生成器、DnD Character Generator
- 独立字段：种族（人类/精灵/矮人）、职业（战士/法师/盗贼）、阵营（守序善良/混乱邪恶）

#### 奇幻页面（/fantasy）
- 目标关键词：奇幻角色生成器、Fantasy Character Generator
- 独立字段：魔法系统、世界观、种族特性

### 2.3 不做的功能（MVP 阶段砍掉）

- ❌ 用户注册/登录
- ❌ 社区/评论/分享功能
- ❌ API 接口
- ❌ 移动 App
- ❌ 支付系统（MVP 全免费）
- ❌ 角色一致性生成（多姿态/多角度）
- ❌ 角色编辑功能
- ❌ 历史记录保存

---


## 3. 技术架构

### 3.1 技术栈

#### 前端
- **框架：** Next.js 14 (App Router)
- **UI 库：** Tailwind CSS + shadcn/ui
- **状态管理：** React Hooks
- **部署：** Cloudflare Pages

#### 后端
- **运行时：** Cloudflare Workers
- **数据库：** Cloudflare D1 (SQLite)
- **存储：** Cloudflare R2 (对象存储)

#### AI 服务
- **文本生成：** OpenAI GPT-4 或 Anthropic Claude (JSON 模式)
- **图片生成：** fal.ai Flux ($0.02-0.05/张)

### 3.2 数据库设计 (D1)

#### 表：generations
```sql
CREATE TABLE generations (
  id TEXT PRIMARY KEY,
  ip_hash TEXT NOT NULL,
  prompt TEXT NOT NULL,
  scene_type TEXT,
  image_url TEXT,
  character_data TEXT,
  created_at INTEGER NOT NULL,
  cost REAL
);
```

#### 表：rate_limits
```sql
CREATE TABLE rate_limits (
  ip_hash TEXT PRIMARY KEY,
  count INTEGER DEFAULT 0,
  reset_at INTEGER NOT NULL
);
```

### 3.3 API 设计

#### POST /api/generate
**请求：**
```json
{
  "prompt": "一个勇敢的精灵战士",
  "scene": "dnd",
  "fields": {
    "race": "精灵",
    "class": "战士"
  }
}
```

**响应：**
```json
{
  "id": "gen_abc123",
  "image_url": "https://r2.example.com/abc123.png",
  "character": {
    "name": "艾瑞尔·晨星",
    "race": "精灵",
    "class": "战士",
    "background": "..."
  }
}
```


## 4. UI/UX 设计

### 4.1 主页布局

#### 英雄区（Hero Section）
- **标题：** "AI Character Generator - Create Your Character in Seconds"
- **副标题：** "Generate character art and backstory with AI. Perfect for DnD, anime, and fantasy worlds."
- **核心元素：** 内嵌输入框（不是跳转到其他页面）
- **CTA 按钮：** "Generate Character"

#### 输入区
- 大文本框（textarea）
- 占位符文本：
  - 主页："Describe your character... (e.g., A brave elven warrior with silver hair)"
  - DnD 页："Describe your D&D character... (e.g., A chaotic good halfling rogue)"
  - 动漫页："Describe your anime character... (e.g., A cheerful high school girl with pink hair)"
- 字数提示：100-500 字

#### 示例 Prompts
- 3-4 个示例按钮，点击自动填充
- 示例：
  - "A mysterious wizard with a long beard"
  - "A cyberpunk hacker with neon tattoos"
  - "A cute anime girl with cat ears"

### 4.2 生成结果页

#### 布局（桌面端）
```
+------------------+------------------+
|                  |                  |
|   角色图片       |   角色设定卡     |
|   (左侧)         |   (右侧)         |
|                  |                  |
+------------------+------------------+
|        下载按钮区域                 |
+-------------------------------------+
```

#### 角色设定卡内容
- 姓名
- 种族/职业（DnD）或 风格（动漫）
- 背景故事（3-5 句）
- 性格特点（3-5 个关键词）
- 能力值（DnD 场景）或 特征（其他场景）

#### 下载按钮
- "Download Image" (PNG)
- "Download Character Sheet" (JSON)
- "Download All" (ZIP)

### 4.3 移动端适配
- 图片在上，设定卡在下（垂直布局）
- 输入框占满屏幕宽度
- 下载按钮固定在底部

### 4.4 设计风格
- **色调：** 深色底（#1a1a1a）+ 亮色强调（紫色/蓝色渐变）
- **字体：** 无衬线字体，易读性优先
- **动效：** 生成时显示进度条 + 加载动画


## 5. 用户流程

### 5.1 核心流程

```
用户访问主页
    ↓
输入角色描述（或选择示例）
    ↓
点击 "Generate Character"
    ↓
显示加载动画（预计 20-30 秒）
    ↓
展示生成结果（图片 + 设定卡）
    ↓
用户下载或重新生成
```

### 5.2 场景页面流程

**DnD 页面特殊流程：**
1. 用户选择种族（下拉菜单）
2. 用户选择职业（下拉菜单）
3. 用户选择阵营（下拉菜单）
4. 用户补充描述（可选）
5. 系统自动组合成完整 prompt

**动漫页面特殊流程：**
1. 用户选择发色（色板）
2. 用户选择眼睛颜色（色板）
3. 用户选择服装风格（制服/便服/战斗服）
4. 用户补充描述（可选）
5. 系统自动组合成完整 prompt

### 5.3 错误处理

- **生成失败：** 显示错误提示 + 重试按钮
- **超时：** 30 秒后显示 "生成中，请稍候"
- **限流：** 显示 "今日额度已用完，请明天再试"


## 6. 成本分析

### 6.1 单次生成成本

| 项目 | 成本 |
|------|------|
| 文本生成 (OpenAI GPT-4) | $0.001 - $0.005 |
| 图片生成 (fal.ai Flux) | $0.02 - $0.05 |
| **单次总成本** | **$0.025 - $0.055** |

### 6.2 月度成本预估

#### 免费阶段（MVP）
- 假设：5000 MAU，每用户 5 次/月
- 总生成次数：25,000 次/月
- **月成本：$625 - $1,375**

#### 付费阶段（V2）
- 免费用户：5 次/月
- 付费用户：$9.99/月（100 次）
- 假设 5% 转化率：250 付费用户
- **月收入：$2,497**
- **月利润：$1,122 - $1,872**

### 6.3 限流策略

- **免费用户：** 5 次/天（基于 IP）
- **重度用户检测：** 单 IP 超过 10 次/天触发 Cloudflare Turnstile 验证
- **成本保护：** 月总成本超过 $2000 时暂停服务


## 7. 开发计划

### 7.1 Phase 1: 技术验证（1-2 天）

**目标：** 验证核心技术可行性

- [ ] 注册 fal.ai 账号，测试 Flux 图片生成
- [ ] 测试 OpenAI/Anthropic JSON 模式输出
- [ ] 搭建 Cloudflare 环境（Pages + Workers + D1 + R2）
- [ ] 验证单次生成成本

### 7.2 Phase 2: MVP 开发（2-3 周）

#### Week 1: 基础框架
- [ ] Next.js 项目初始化
- [ ] 主页 UI（英雄区 + 输入框）
- [ ] Tailwind CSS + shadcn/ui 配置
- [ ] Cloudflare Pages 部署

#### Week 2: AI 集成
- [ ] 接入 OpenAI/Anthropic（文本生成）
- [ ] 接入 fal.ai Flux（图片生成）
- [ ] 生成结果展示页
- [ ] 加载动画和进度条

#### Week 3: 下载 + 优化
- [ ] 图片下载功能
- [ ] JSON 下载功能
- [ ] ZIP 打包下载
- [ ] D1 用量统计
- [ ] IP 限流机制

### 7.3 Phase 3: SEO 页面（1-2 周）

- [ ] `/anime` 页面 + 独立字段
- [ ] `/dnd` 页面 + 独立字段
- [ ] `/fantasy` 页面 + 独立字段
- [ ] 每个页面独立 meta 标签和 schema.org 标记

### 7.4 Phase 4: 测试和优化（1 周）

- [ ] 性能优化（图片压缩、CDN）
- [ ] 移动端适配测试
- [ ] 错误处理完善
- [ ] 用户反馈收集


## 8. SEO 策略

### 8.1 关键词规划

| 页面 | 主关键词 | 长尾词 | 月搜索量 |
|------|---------|--------|---------|
| `/` | AI character generator | free AI character creator | 10,000+ |
| `/anime` | AI anime character generator | anime character maker AI | 5,000+ |
| `/dnd` | DnD character generator AI | D&D character creator | 8,000+ |
| `/fantasy` | fantasy character generator | fantasy character creator AI | 3,000+ |

### 8.2 页面优化

#### Meta 标签
```html
<title>AI Character Generator - Create Characters in Seconds</title>
<meta name="description" content="Generate AI character art and backstory instantly. Perfect for DnD, anime, and fantasy. Free online tool.">
```

#### Schema.org 标记
```json
{
  "@type": "WebApplication",
  "name": "AI Character Generator",
  "description": "Generate character art and backstory with AI",
  "applicationCategory": "DesignApplication"
}
```

### 8.3 内容策略

- 每个页面添加 500-800 字的说明文本
- 包含关键词但不堆砌
- 添加 FAQ 部分（常见问题）
- 示例画廊（展示生成效果）


## 9. 风险管理

### 9.1 技术风险

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| AI 生成质量不稳定 | 高 | 中 | 多次生成取最佳；优化 prompt |
| 成本超预算 | 高 | 中 | 严格限流；成本告警 |
| Cloudflare 限制 | 中 | 低 | 监控用量；准备备用方案 |
| API 服务中断 | 高 | 低 | 多 AI 服务商备份 |

### 9.2 市场风险

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| SEO 冷启动慢 | 中 | 高 | Reddit/Discord 手动推广 |
| 竞品抄袭 | 中 | 中 | 快速迭代；建立品牌 |
| 用户需求不匹配 | 高 | 中 | 早期用户访谈；快速调整 |

### 9.3 成本风险

- **风险：** 重度用户刷量导致成本失控
- **缓解：**
  - IP 限流：5 次/天
  - Cloudflare Turnstile 验证
  - 成本告警：日成本超 $100 发送通知


## 10. 成功指标 (KPI)

### 10.1 MVP 阶段（前 3 个月）

| 指标 | 目标 | 衡量方式 |
|------|------|---------|
| 月活用户 (MAU) | 5,000 | Google Analytics |
| 生成次数 | 25,000/月 | D1 数据库统计 |
| 平均生成时间 | < 30 秒 | 后端日志 |
| 用户留存率 | > 20% | 7 天留存 |
| SEO 流量占比 | > 30% | Google Analytics |

### 10.2 增长阶段（6-12 个月）

| 指标 | 目标 | 衡量方式 |
|------|------|---------|
| 月活用户 (MAU) | 20,000 | Google Analytics |
| 付费转化率 | > 5% | 付费系统统计 |
| 月收入 (MRR) | $5,000+ | 财务报表 |
| 自然搜索流量 | > 60% | Google Search Console |


## 11. 附录

### 11.1 示例 Prompt

#### DnD 场景
```
一个守序善良的精灵游侠，有着银色长发和翠绿色的眼睛。
她穿着轻便的皮甲，背着长弓，腰间挂着短剑。
她来自古老的森林，是部落的守护者。
```

#### 动漫场景
```
一个活泼开朗的高中女生，粉色双马尾，大大的蓝色眼睛。
穿着水手服校服，手里拿着便当盒。
她是学校的人气偶像，喜欢唱歌和跳舞。
```

#### 奇幻场景
```
一个神秘的暗影法师，穿着黑色长袍，戴着兜帽。
他的眼睛闪烁着紫色的光芒，手中握着一根古老的法杖。
他掌握着禁忌的暗影魔法，在世界的边缘游荡。
```

### 11.2 技术参考

- **Next.js 文档：** https://nextjs.org/docs
- **Cloudflare Workers：** https://developers.cloudflare.com/workers/
- **fal.ai API：** https://fal.ai/models/flux
- **OpenAI API：** https://platform.openai.com/docs

### 11.3 竞品分析

| 产品 | 优势 | 劣势 |
|------|------|------|
| CharacterAI | 社区大 | 限制多、体验差 |
| Midjourney | 图片质量高 | 只出图、无文本 |
| ChatGPT | 文本质量高 | 只出文、无图片 |
| **我们** | **图文一体** | **新产品、无品牌** |


## 12. 执行摘要

### 12.1 给设计师

**核心要求：**
- 英雄区必须有内嵌输入框（不跳转）
- 角色卡是核心体验，需要精美设计
- 深色底 + 亮色强调（紫色/蓝色渐变）
- 移动优先设计

**交付物：**
- 主页设计稿（桌面 + 移动）
- 结果页设计稿
- 角色卡样式设计

### 12.2 给文案

**核心定位：**
- 这是 "角色创建工具"，不是 "AI 美术生成器"
- 强调 "一站式" 和 "无需切换工具"
- 目标用户：TRPG 玩家、动漫爱好者

**交付物：**
- 主页文案（标题、副标题、CTA）
- 每个场景页面的说明文本（500-800 字）
- FAQ 内容

### 12.3 给开发

**技术要求：**
- Next.js 14 + Cloudflare 全家桶
- 纯 API 架构（文本 + 图片）
- 不需要登录系统
- IP 限流机制

**交付物：**
- 前端页面（主页 + 结果页 + 场景页）
- API 接口（/api/generate）
- D1 数据库 schema
- 部署脚本


## 13. 下一步行动

### 13.1 立即行动（本周）

**优先级 P0：**
1. [ ] 注册 fal.ai 账号，获取 API Key
2. [ ] 注册 OpenAI/Anthropic 账号
3. [ ] 注册 Cloudflare 账号
4. [ ] 测试 AI 生成效果（文本 + 图片）

**优先级 P1：**
5. [ ] 确定域名（建议：aicharacter.io 或 charactergen.ai）
6. [ ] 搭建 Next.js 项目框架
7. [ ] 设计主页 UI 草图

### 13.2 本月目标

- [ ] 完成 MVP 开发
- [ ] 部署到 Cloudflare Pages
- [ ] 在 Reddit r/DnD 和 r/CharacterAI 发帖测试
- [ ] 收集前 100 个用户反馈

### 13.3 3 个月目标

- [ ] 达到 5,000 MAU
- [ ] 完成 4 个场景页面（主页 + anime + dnd + fantasy）
- [ ] SEO 流量占比 > 30%
- [ ] 决定是否引入付费功能

---

## 文档变更记录

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|---------|------|
| v1.0 | 2026-03-30 | 初始版本 | Qy |

---

**文档结束**

