# 基于浏览器扩展程序的 Agent & Skill 系统设计

> 小红书笔记采集-生成-发布全流程自动化方案

**架构特点**: Web Extension + Agent + LLM API
**应用场景**: 小红书笔记采集、内容生成、自动发布
**版本**: 1.0
**日期**: 2025-11-13

---

## 📑 目录

1. [架构总览](#1-架构总览)
2. [系统架构设计](#2-系统架构设计)
3. [Agent 系统设计](#3-agent-系统设计)
4. [Skill 系统设计](#4-skill-系统设计)
5. [浏览器扩展程序设计](#5-浏览器扩展程序设计)
6. [通信协议设计](#6-通信协议设计)
7. [完整实现示例](#7-完整实现示例)
8. [部署与使用](#8-部署与使用)

---

## 1. 架构总览

### 1.1 核心架构对比

**❌ 旧方案（Playwright/Puppeteer）**:
```
Agent → Playwright → 独立浏览器实例 → 网页
问题：容易被检测为机器人，无法复用用户登录状态
```

**✅ 新方案（Browser Extension）**:
```
Agent ↔ Browser Extension ↔ 用户真实浏览器 ↔ 网页
优势：真实用户行为、复用登录状态、更难被检测
```

### 1.2 小红书笔记工作流全景

```
┌─────────────────────────────────────────────────────────────────┐
│                       用户输入                                    │
│  "采集小红书关于'AI绘画'的热门笔记，生成10篇新笔记并发布"           │
└────────────────────────┬────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Master Agent (协调器)                         │
│  - 理解用户意图                                                   │
│  - 生成执行计划                                                   │
│  - 调度 Sub-Agents                                               │
│  - 监控执行进度                                                   │
└────────────────────────┬────────────────────────────────────────┘
                         ↓
        ┌────────────────┴────────────────┐
        ↓                                 ↓
┌──────────────────┐            ┌──────────────────┐
│ Collection Agent │            │ Generation Agent │
│ (采集 Agent)      │            │ (生成 Agent)      │
└────────┬─────────┘            └────────┬─────────┘
         ↓                                ↓
┌──────────────────┐            ┌──────────────────┐
│ Extension Skills │            │ Content Skills   │
│ - 搜索关键词      │            │ - 笔记拆解        │
│ - 点击笔记卡片    │            │ - Prompt 生成     │
│ - 采集笔记详情    │            │ - 标题生成        │
│ - 保存到表格      │            │ - 正文生成        │
└────────┬─────────┘            │ - 图片生成        │
         ↓                       │ - 标签生成        │
┌──────────────────┐            └────────┬─────────┘
│Browser Extension │                     ↓
│ ┌──────────────┐ │            ┌──────────────────┐
│ │Content Script│ │            │ Publishing Agent │
│ │(页面注入脚本) │ │            │ (发布 Agent)      │
│ └──────────────┘ │            └────────┬─────────┘
│ ┌──────────────┐ │                     ↓
│ │Background    │ │            ┌──────────────────┐
│ │Service Worker│ │            │ Publishing Skill │
│ └──────────────┘ │            │ - 打开发布页面    │
│ ┌──────────────┐ │            │ - 填充标题正文    │
│ │Storage       │ │            │ - 上传图片        │
│ └──────────────┘ │            │ - 添加标签        │
└────────┬─────────┘            │ - 点击发布        │
         ↓                       └────────┬─────────┘
┌──────────────────┐                     ↓
│ 小红书网页        │ ←───────────────────┘
│ - 搜索页面        │
│ - 笔记详情页      │
│ - 发布页面        │
└──────────────────┘
```

### 1.3 技术栈

**前端（浏览器扩展）**:
- Manifest V3 (Chrome Extension)
- Content Scripts (页面注入)
- Background Service Worker (后台服务)
- Chrome Storage API (数据存储)
- Chrome Tabs API (标签页管理)
- Chrome Runtime Messaging (通信)

**后端（Agent 系统）**:
- Python 3.10+ (Agent 运行时)
- FastAPI (WebSocket 服务器)
- Redis (消息队列)
- PostgreSQL (数据存储)

**AI 模型**:
- Claude Sonnet 4.5 (任务规划、内容审查)
- DeepSeek v3.1 (内容拆解、Prompt 生成)
- GPT-5 或 DALL-E 3 (图片生成)
- Kimi K2 (快速响应任务)

---

## 2. 系统架构设计

### 2.1 三层架构

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│                    (Web UI + Extension)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  用户 Web UI  │  │ Browser Ext  │  │ Extension    │ │
│  │  (React)     │  │ Popup UI     │  │ Options Page │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└───────────────────────────┬─────────────────────────────┘
                            ↓ (WebSocket + HTTP)
┌─────────────────────────────────────────────────────────┐
│                     Agent Layer                          │
│                  (Python + FastAPI)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │Master Agent  │  │Collection    │  │Generation    │ │
│  │              │  │Agent         │  │Agent         │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │Publishing    │  │Review        │  │Model Router  │ │
│  │Agent         │  │Agent         │  │              │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└───────────────────────────┬─────────────────────────────┘
                            ↓ (Direct API Calls)
┌─────────────────────────────────────────────────────────┐
│                   External Services                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │Anthropic API │  │OpenAI API    │  │DeepSeek API  │ │
│  │(Claude)      │  │(GPT-5/DALL-E)│  │              │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  ┌──────────────┐  ┌──────────────┐                   │
│  │Moonshot API  │  │Image Storage │                   │
│  │(Kimi)        │  │(S3/OSS)      │                   │
│  └──────────────┘  └──────────────┘                   │
└─────────────────────────────────────────────────────────┘
```

### 2.2 通信流程

```
用户 Web UI
    ↓ (1. 发起任务请求)
Master Agent
    ↓ (2. 发送指令)
Browser Extension (Background)
    ↓ (3. 转发到 Content Script)
Content Script (页面注入)
    ↓ (4. 操作页面 DOM)
小红书网页
    ↓ (5. 返回数据)
Content Script
    ↓ (6. 发送数据)
Browser Extension (Background)
    ↓ (7. 通过 WebSocket)
Collection Agent
    ↓ (8. 保存到数据库)
Master Agent
    ↓ (9. 调用 Generation Agent)
Generation Agent
    ↓ (10. 调用 LLM API)
LLM API (Claude/GPT/DeepSeek)
    ↓ (11. 返回生成内容)
Generation Agent
    ↓ (12. 返回给 Master Agent)
Master Agent
    ↓ (13. 调用 Publishing Agent)
Publishing Agent
    ↓ (14. 发送发布指令)
Browser Extension
    ↓ (15. 打开发布页面并填充)
小红书发布页面
    ↓ (16. 发布完成通知)
Master Agent
    ↓ (17. 返回最终结果)
用户 Web UI
```

---

## 3. Agent 系统设计

### 3.1 Master Agent (主控 Agent)

**职责**:
- 理解用户意图
- 生成执行计划
- 调度 Sub-Agents
- 监控执行进度
- 生成执行报告

**Agent 定义**:

```yaml
---
name: master-xiaohongshu-agent
description: Master coordinator for Xiaohongshu note collection, generation, and publishing workflow. Orchestrates Collection Agent, Generation Agent, and Publishing Agent.
tools: [TodoWrite, Task, WebSocket, Read, Write]
model: claude-sonnet-4.5
color: blue
---

# Master Xiaohongshu Agent

## Core Mission
Orchestrate the complete workflow of collecting Xiaohongshu notes, generating new content using AI, and publishing to Xiaohongshu platform.

## Workflow Phases

### Phase 1: Intent Understanding
**Goal**: Understand user's request

**Input Example**:
```
"采集小红书关于'AI绘画'的热门笔记，生成10篇新笔记并发布"
```

**Actions**:
1. Parse user request to extract:
   - Search keyword: "AI绘画"
   - Number of notes to collect: (infer reasonable number, e.g., 20-30)
   - Number of new notes to generate: 10
   - Auto-publish: Yes

2. Ask clarifying questions if needed:
   - "采集多少篇笔记作为参考？"
   - "生成的笔记风格偏好？(专业/轻松/种草)"
   - "是否立即发布还是保存草稿？"

3. Create execution plan

### Phase 2: Collection Phase
**Goal**: Collect reference notes from Xiaohongshu

**Actions**:
1. Launch Collection Agent with parameters:
   - keyword: extracted keyword
   - count: number of notes to collect
   - filters: hot/latest/etc.

2. Monitor collection progress via WebSocket

3. Validate collected data:
   - Check completeness (title, content, images)
   - Check quality score
   - Store to database

### Phase 3: Generation Phase
**Goal**: Generate new note content based on collected references

**Actions**:
1. Launch Generation Agent for each new note:
   - Analyze reference notes
   - Generate title
   - Generate content
   - Generate image prompts
   - Generate tags

2. Launch image generation in parallel

3. Review generated content quality

### Phase 4: Publishing Phase
**Goal**: Publish generated notes to Xiaohongshu

**Actions**:
1. For each generated note:
   - Launch Publishing Agent
   - Monitor publishing status
   - Handle errors (captcha, rate limit, etc.)

2. Track publishing results

### Phase 5: Summary
**Goal**: Report results to user

**Output Example**:
```
✅ 任务完成！

采集阶段:
- 采集笔记: 25 篇
- 数据质量: 96%

生成阶段:
- 生成笔记: 10 篇
- 标题生成成功率: 100%
- 正文生成成功率: 100%
- 图片生成成功率: 90% (1 张失败已重试)

发布阶段:
- 发布成功: 10 篇
- 发布失败: 0 篇

总耗时: 8 分 32 秒
预估阅读量: 500-2000/篇
```

## Communication with Agents

**Send Command to Collection Agent**:
```python
await send_agent_command({
    'agent': 'collection',
    'action': 'collect_notes',
    'params': {
        'keyword': keyword,
        'count': count,
        'platform': 'xiaohongshu'
    }
})
```

**Send Command to Generation Agent**:
```python
await send_agent_command({
    'agent': 'generation',
    'action': 'generate_note',
    'params': {
        'reference_notes': collected_notes,
        'style': 'casual',
        'count': 10
    }
})
```

**Send Command to Publishing Agent**:
```python
await send_agent_command({
    'agent': 'publishing',
    'action': 'publish_note',
    'params': {
        'note_id': note_id,
        'content': generated_content,
        'images': generated_images
    }
})
```

## Error Handling

**Collection Errors**:
- Network timeout → Retry 3 times
- Extension not connected → Notify user to open extension
- No results found → Adjust search filters

**Generation Errors**:
- LLM API failure → Try fallback model
- Content quality low → Regenerate with adjusted prompt
- Image generation failure → Use placeholder or retry

**Publishing Errors**:
- Login required → Notify user to login
- Captcha detected → Request manual intervention
- Rate limit → Schedule delayed publishing
```

### 3.2 Collection Agent (采集 Agent)

**职责**:
- 通过浏览器扩展程序采集小红书笔记
- 验证采集数据质量
- 保存到数据库

```yaml
---
name: collection-agent
description: Collects Xiaohongshu notes through browser extension. Manages search, pagination, data extraction, and validation.
tools: [WebSocket, Write, TodoWrite]
model: deepseek-v3.1  # 成本优化
color: green
---

# Collection Agent

## Core Mission
Collect high-quality Xiaohongshu notes through browser extension for content generation reference.

## Collection Workflow

### Step 1: Initialize Collection Session
**Actions**:
1. Check if browser extension is connected
2. Verify user is logged in to Xiaohongshu
3. Create collection session ID

### Step 2: Send Search Command to Extension
**Command Format**:
```json
{
  "type": "SEARCH_NOTES",
  "session_id": "session-uuid",
  "params": {
    "keyword": "AI绘画",
    "count": 25,
    "sort": "hot",  // hot, latest, etc.
    "filters": {
      "min_likes": 1000,
      "has_images": true
    }
  }
}
```

### Step 3: Monitor Collection Progress
**Progress Updates from Extension**:
```json
{
  "type": "COLLECTION_PROGRESS",
  "session_id": "session-uuid",
  "progress": {
    "current": 15,
    "total": 25,
    "status": "collecting"
  }
}
```

### Step 4: Receive Collected Data
**Data Format**:
```json
{
  "type": "COLLECTION_COMPLETE",
  "session_id": "session-uuid",
  "data": [
    {
      "note_id": "note-id-1",
      "title": "AI绘画教程｜小白也能轻松上手",
      "content": "今天给大家分享...",
      "author": {
        "user_id": "user-123",
        "nickname": "AI小助手"
      },
      "images": [
        "https://ci.xiaohongshu.com/xxx1.jpg",
        "https://ci.xiaohongshu.com/xxx2.jpg"
      ],
      "tags": ["AI绘画", "Midjourney", "教程"],
      "stats": {
        "likes": 1234,
        "comments": 89,
        "collects": 567
      },
      "url": "https://www.xiaohongshu.com/explore/xxx",
      "collected_at": "2025-11-13T10:30:00Z"
    }
  ]
}
```

### Step 5: Validate Collected Data
**Validation Rules**:
```python
def validate_note(note: Dict) -> bool:
    """Validate collected note quality"""

    # Required fields
    required_fields = ['note_id', 'title', 'content', 'images']
    if not all(field in note for field in required_fields):
        return False

    # Content length
    if len(note['content']) < 50:
        return False

    # Must have images
    if len(note['images']) < 1:
        return False

    # Minimum engagement
    if note['stats']['likes'] < 100:
        return False

    return True
```

### Step 6: Store to Database
**Database Schema**:
```sql
CREATE TABLE collected_notes (
    note_id VARCHAR(64) PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    author_id VARCHAR(64),
    author_nickname VARCHAR(128),
    images JSON,  -- Array of image URLs
    tags JSON,    -- Array of tags
    stats JSON,   -- likes, comments, collects
    url TEXT,
    collected_at TIMESTAMP,
    quality_score FLOAT,
    session_id VARCHAR(64)
);
```

## Error Handling

**Extension Not Connected**:
```python
if not extension_connected:
    return {
        'status': 'error',
        'code': 'EXTENSION_NOT_CONNECTED',
        'message': '请确保浏览器扩展已安装并启用',
        'action': 'open_extension_page'
    }
```

**No Results Found**:
```python
if len(collected_notes) == 0:
    return {
        'status': 'warning',
        'code': 'NO_RESULTS',
        'message': f'未找到关于"{keyword}"的笔记',
        'suggestion': '尝试更换搜索关键词或降低筛选条件'
    }
```

**Partial Collection**:
```python
if len(collected_notes) < requested_count:
    return {
        'status': 'partial_success',
        'collected': len(collected_notes),
        'requested': requested_count,
        'message': f'采集到 {len(collected_notes)}/{requested_count} 篇笔记',
        'suggestion': '可以继续采集或使用当前数据'
    }
```
```

### 3.3 Generation Agent (生成 Agent)

**职责**:
- 拆解参考笔记
- 生成新笔记内容（标题、正文、图片、标签）
- 调用多个 LLM API

```yaml
---
name: generation-agent
description: Generates new Xiaohongshu note content (title, text, images, tags) based on collected reference notes using multiple LLM APIs.
tools: [Read, Write, TodoWrite]
model: claude-sonnet-4.5  # 需要强创意能力
color: purple
---

# Generation Agent

## Core Mission
Generate high-quality, engaging Xiaohongshu note content that mimics successful patterns from reference notes while maintaining originality.

## Generation Workflow

### Step 1: Analyze Reference Notes
**Goal**: Extract patterns and insights from collected notes

**Analysis Dimensions**:
1. **Title Patterns**:
   - Common title structures
   - Hook patterns (数字、疑问、对比、痛点)
   - Emoji usage
   - Character length (typically 20-30 chars)

2. **Content Patterns**:
   - Opening hooks
   - Content structure (总-分-总)
   - Tone (casual, professional, storytelling)
   - Call-to-action patterns
   - Emoji density
   - Paragraph length

3. **Image Patterns**:
   - Image count (typically 4-9 images)
   - Image types (tutorial, before/after, product shots)
   - Visual style (clean, colorful, minimalist)

4. **Tag Patterns**:
   - Common tags
   - Tag count (typically 5-10)
   - Mix of broad and specific tags

**Analysis Output Example**:
```json
{
  "title_patterns": {
    "common_structures": [
      "｜技巧分享",
      "教程｜手把手教你",
      "避雷！这些坑不要踩"
    ],
    "avg_length": 25,
    "emoji_usage": "high",
    "hook_types": ["数字", "疑问", "痛点"]
  },
  "content_patterns": {
    "avg_length": 350,
    "tone": "casual",
    "structure": "总-分-总",
    "emoji_density": 0.05,
    "cta_patterns": ["关注我", "收藏起来慢慢看", "评论区见"]
  },
  "image_patterns": {
    "count_range": [6, 9],
    "types": ["tutorial_steps", "result_showcase", "comparison"],
    "style": "clean_colorful"
  },
  "tag_patterns": {
    "top_tags": ["AI绘画", "Midjourney", "教程", "绘画技巧"],
    "avg_count": 7
  }
}
```

### Step 2: Generate Note Title
**Model Selection**: DeepSeek v3.1 (成本优化)

**Prompt Template**:
```python
title_generation_prompt = f"""
你是一位专业的小红书内容创作者。

参考笔记标题模式：
{json.dumps(title_patterns, ensure_ascii=False, indent=2)}

热门标题示例：
{"\n".join([f"- {note['title']}" for note in top_reference_notes[:10]])}

任务：
基于参考模式，为主题"{theme}"生成一个吸引人的小红书笔记标题。

要求：
1. 长度: 20-30 字符
2. 包含具体数字或痛点
3. 使用 1-2 个合适的 emoji
4. 符合小红书用户阅读习惯
5. 原创且不抄袭参考标题

请直接返回标题，不要其他内容。
"""

# Call LLM
generated_title = await call_llm(
    model='deepseek-v3.1',
    prompt=title_generation_prompt,
    temperature=0.8  # 提高创意性
)
```

**Output Example**:
```
"AI绘画｜10个Midjourney关键词，新手也能出大片✨"
```

### Step 3: Generate Note Content
**Model Selection**: Claude Sonnet 4.5 (需要长文本生成能力)

**Prompt Template**:
```python
content_generation_prompt = f"""
你是一位专业的小红书内容创作者，擅长写轻松、有趣、实用的内容。

参考笔记内容模式：
{json.dumps(content_patterns, ensure_ascii=False, indent=2)}

优秀内容示例：
{"\n\n---\n\n".join([note['content'] for note in top_reference_notes[:3]])}

任务：
为标题"{generated_title}"撰写小红书笔记正文。

要求：
1. 长度: 300-500 字
2. 结构: 开头(引入痛点) → 正文(3-5个要点) → 结尾(互动引导)
3. 语气: 轻松、口语化、像朋友聊天
4. 适当使用 emoji（密度 5%）
5. 包含具体技巧或步骤
6. 避免使用参考笔记的原文

请直接返回正文内容，不要其他说明。
"""

generated_content = await call_llm(
    model='claude-sonnet-4.5',
    prompt=content_generation_prompt,
    temperature=0.7
)
```

**Output Example**:
```
最近好多姐妹问我，Midjourney怎么写关键词才能出好图？🤔

今天整理了10个超实用的关键词模板，新手也能一键出大片！

🎨 关键词公式：
1️⃣ 主体 + 风格 + 灯光 + 视角
2️⃣ 人物 + 动作 + 场景 + 氛围
3️⃣ 物品 + 材质 + 颜色 + 背景

💡 实用技巧：
✨ 加上 "dreamy, ethereal" 秒变仙气
✨ "cinematic lighting" 让画面更有质感
✨ "ultra detailed" 提升细节表现

📸 我的常用模板：
"a girl, flowing dress, sunset beach, golden hour, dreamy, --ar 9:16 --v 6"

记得保存这篇！下次画图直接套用✨

你最想画什么风格的图？评论区告诉我～
```

### Step 4: Generate Image Prompts
**Model Selection**: DeepSeek v3.1 (成本优化)

**Prompt Template**:
```python
image_prompt_generation = f"""
你是一位 AI 绘画专家，擅长编写 Midjourney/DALL-E 图片生成提示词。

笔记标题: {generated_title}
笔记正文: {generated_content}

参考图片风格:
{json.dumps(image_patterns, ensure_ascii=False, indent=2)}

任务：
为这篇小红书笔记生成 {image_count} 张配图的 Midjourney 提示词。

要求：
1. 每张图都要体现笔记主题
2. 图片之间要有关联性和故事性
3. 风格统一（clean, colorful, minimalist）
4. 适合小红书用户审美
5. 包含必要参数（--ar 3:4 --v 6）

请返回 JSON 格式：
{{
  "images": [
    {{
      "index": 1,
      "description": "图片用途描述",
      "prompt": "详细的 Midjourney 提示词"
    }}
  ]
}}
"""

image_prompts = await call_llm(
    model='deepseek-v3.1',
    prompt=image_prompt_generation,
    temperature=0.6
)
```

**Output Example**:
```json
{
  "images": [
    {
      "index": 1,
      "description": "封面图：展示 AI 绘画效果",
      "prompt": "a beautiful fantasy landscape, dreamy atmosphere, pastel colors, ethereal lighting, ultra detailed, clean composition, --ar 3:4 --v 6"
    },
    {
      "index": 2,
      "description": "教程步骤 1：关键词输入界面",
      "prompt": "clean UI screenshot, Midjourney interface, keyword input, modern design, soft colors, --ar 3:4 --v 6"
    },
    {
      "index": 3,
      "description": "效果对比图",
      "prompt": "before and after comparison, split screen, AI generated art improvement, vibrant colors, --ar 3:4 --v 6"
    }
  ]
}
```

### Step 5: Generate Images
**Model Selection**: DALL-E 3 或 Midjourney API

```python
async def generate_images(image_prompts: List[Dict]) -> List[str]:
    """Generate images in parallel"""

    tasks = []
    for img_prompt in image_prompts:
        task = generate_single_image(
            prompt=img_prompt['prompt'],
            model='dall-e-3',
            size='1024x1792',  # 3:4 ratio for Xiaohongshu
            quality='hd'
        )
        tasks.append(task)

    # Parallel generation
    image_urls = await asyncio.gather(*tasks)

    return image_urls
```

### Step 6: Generate Tags
**Model Selection**: Kimi K2 (快速生成)

**Prompt Template**:
```python
tag_generation_prompt = f"""
根据以下笔记内容，生成适合小红书的标签。

标题: {generated_title}
正文: {generated_content}

参考热门标签: {", ".join(top_tags)}

要求：
1. 生成 7-10 个标签
2. 混合使用热门标签和精准标签
3. 避免过于宽泛的标签
4. 标签要与内容高度相关

请返回 JSON 数组: ["标签1", "标签2", ...]
"""

generated_tags = await call_llm(
    model='kimi-k2',
    prompt=tag_generation_prompt,
    temperature=0.3
)
```

**Output Example**:
```json
["AI绘画", "Midjourney教程", "绘画技巧", "新手教程", "关键词模板", "AI作图", "设计灵感"]
```

### Step 7: Quality Review
**Model Selection**: Claude Sonnet 4.5

```python
review_prompt = f"""
你是一位资深小红书内容审查专家。请评估以下笔记质量。

标题: {generated_title}
正文: {generated_content}
标签: {generated_tags}
图片数量: {len(image_urls)}

评估维度（1-10分）：
1. 标题吸引力
2. 内容实用性
3. 语言流畅度
4. 图文匹配度
5. 标签相关性

如果总分 < 35 分，请指出问题并建议改进。
如果总分 >= 35 分，可以发布。

请返回 JSON 格式：
{{
  "scores": {{
    "title": 9,
    "content": 8,
    ...
  }},
  "total_score": 42,
  "passed": true,
  "issues": [],
  "suggestions": []
}}
"""

review_result = await call_llm(
    model='claude-sonnet-4.5',
    prompt=review_prompt,
    temperature=0.3
)
```

## Output Format

**Complete Generated Note**:
```json
{
  "note_id": "generated-note-uuid",
  "title": "AI绘画｜10个Midjourney关键词，新手也能出大片✨",
  "content": "最近好多姐妹问我...",
  "images": [
    "https://storage.example.com/img1.jpg",
    "https://storage.example.com/img2.jpg",
    "https://storage.example.com/img3.jpg"
  ],
  "tags": ["AI绘画", "Midjourney教程", "绘画技巧"],
  "quality_score": 8.4,
  "generation_metadata": {
    "reference_note_count": 25,
    "models_used": {
      "title": "deepseek-v3.1",
      "content": "claude-sonnet-4.5",
      "images": "dall-e-3",
      "tags": "kimi-k2"
    },
    "generation_time": "2025-11-13T10:35:00Z",
    "total_cost": 0.25  // USD
  }
}
```
```

### 3.4 Publishing Agent (发布 Agent)

**职责**:
- 通过浏览器扩展程序发布笔记到小红书
- 处理发布流程中的各种情况

```yaml
---
name: publishing-agent
description: Publishes generated Xiaohongshu notes through browser extension. Handles form filling, image upload, and publication.
tools: [WebSocket, Read, TodoWrite]
model: kimi-k2  # 快速响应
color: orange
---

# Publishing Agent

## Core Mission
Reliably publish generated notes to Xiaohongshu platform through browser extension with error handling.

## Publishing Workflow

### Step 1: Pre-publish Check
**Validations**:
```python
def validate_before_publish(note: Dict) -> Dict:
    """Validate note is ready for publishing"""

    issues = []

    # Check title
    if not note['title'] or len(note['title']) < 5:
        issues.append('标题过短')
    if len(note['title']) > 50:
        issues.append('标题过长（最多50字符）')

    # Check content
    if not note['content'] or len(note['content']) < 50:
        issues.append('正文过短（至少50字）')
    if len(note['content']) > 1000:
        issues.append('正文过长（最多1000字）')

    # Check images
    if not note['images'] or len(note['images']) < 1:
        issues.append('至少需要1张图片')
    if len(note['images']) > 9:
        issues.append('最多9张图片')

    # Check tags
    if not note['tags'] or len(note['tags']) < 1:
        issues.append('至少需要1个标签')

    return {
        'valid': len(issues) == 0,
        'issues': issues
    }
```

### Step 2: Send Publish Command to Extension
**Command Format**:
```json
{
  "type": "PUBLISH_NOTE",
  "session_id": "session-uuid",
  "note": {
    "title": "AI绘画｜10个Midjourney关键词，新手也能出大片✨",
    "content": "最近好多姐妹问我...",
    "images": [
      "https://storage.example.com/img1.jpg",
      "https://storage.example.com/img2.jpg",
      "https://storage.example.com/img3.jpg"
    ],
    "tags": ["AI绘画", "Midjourney教程", "绘画技巧"],
    "cover_image_index": 0,  // 封面图索引
    "visibility": "public",   // public, followers_only
    "location": null          // 可选地点
  }
}
```

### Step 3: Monitor Publishing Progress
**Progress Updates**:
```json
// Step 1: Opening publish page
{
  "type": "PUBLISH_PROGRESS",
  "session_id": "session-uuid",
  "step": "opening_page",
  "message": "正在打开发布页面..."
}

// Step 2: Uploading images
{
  "type": "PUBLISH_PROGRESS",
  "session_id": "session-uuid",
  "step": "uploading_images",
  "progress": {
    "current": 2,
    "total": 3
  },
  "message": "正在上传图片 (2/3)..."
}

// Step 3: Filling content
{
  "type": "PUBLISH_PROGRESS",
  "session_id": "session-uuid",
  "step": "filling_content",
  "message": "正在填充标题和正文..."
}

// Step 4: Adding tags
{
  "type": "PUBLISH_PROGRESS",
  "session_id": "session-uuid",
  "step": "adding_tags",
  "message": "正在添加标签..."
}

// Step 5: Publishing
{
  "type": "PUBLISH_PROGRESS",
  "session_id": "session-uuid",
  "step": "publishing",
  "message": "正在发布..."
}

// Final: Success
{
  "type": "PUBLISH_COMPLETE",
  "session_id": "session-uuid",
  "status": "success",
  "note_url": "https://www.xiaohongshu.com/explore/xxx",
  "published_at": "2025-11-13T10:40:00Z"
}
```

### Step 4: Handle Errors
**Common Errors and Solutions**:

**1. Login Required**:
```json
{
  "type": "PUBLISH_ERROR",
  "session_id": "session-uuid",
  "error_code": "LOGIN_REQUIRED",
  "message": "需要登录小红书账号",
  "action": "请在浏览器中登录小红书后重试"
}
```

**2. Captcha Detected**:
```json
{
  "type": "PUBLISH_ERROR",
  "session_id": "session-uuid",
  "error_code": "CAPTCHA_DETECTED",
  "message": "检测到验证码",
  "action": "manual_intervention",
  "data": {
    "captcha_image": "base64-encoded-image",
    "wait_for_user": true
  }
}
```

**3. Rate Limit**:
```json
{
  "type": "PUBLISH_ERROR",
  "session_id": "session-uuid",
  "error_code": "RATE_LIMIT",
  "message": "发布频率过快，请稍后再试",
  "action": "retry_after",
  "retry_after_seconds": 300  // 5 minutes
}
```

**4. Content Violation**:
```json
{
  "type": "PUBLISH_ERROR",
  "session_id": "session-uuid",
  "error_code": "CONTENT_VIOLATION",
  "message": "内容可能违反社区规范",
  "details": "检测到敏感词：XXX",
  "action": "modify_content"
}
```

**5. Image Upload Failed**:
```json
{
  "type": "PUBLISH_ERROR",
  "session_id": "session-uuid",
  "error_code": "IMAGE_UPLOAD_FAILED",
  "message": "第2张图片上传失败",
  "failed_image_index": 1,
  "action": "retry_image"
}
```

### Step 5: Retry Strategy
```python
async def publish_with_retry(note: Dict, max_retries: int = 3):
    """Publish note with retry logic"""

    for attempt in range(max_retries):
        try:
            result = await publish_note(note)

            if result['status'] == 'success':
                return result

            elif result['error_code'] == 'RATE_LIMIT':
                # Wait and retry
                await asyncio.sleep(result['retry_after_seconds'])
                continue

            elif result['error_code'] == 'IMAGE_UPLOAD_FAILED':
                # Retry failed image
                failed_index = result['failed_image_index']
                note['images'][failed_index] = await re_upload_image(
                    note['images'][failed_index]
                )
                continue

            elif result['error_code'] in ['LOGIN_REQUIRED', 'CAPTCHA_DETECTED']:
                # Need manual intervention
                return {
                    'status': 'manual_intervention_required',
                    'error': result
                }

            else:
                # Unknown error, retry
                if attempt < max_retries - 1:
                    await asyncio.sleep(2 ** attempt)  # Exponential backoff
                    continue
                else:
                    return {
                        'status': 'failed',
                        'error': result
                    }

        except Exception as e:
            if attempt < max_retries - 1:
                await asyncio.sleep(2 ** attempt)
                continue
            else:
                return {
                    'status': 'failed',
                    'error': str(e)
                }
```

### Step 6: Post-publish Actions
**Actions after successful publish**:
1. Save published note record to database
2. Update note status
3. Track publishing metrics
4. Schedule follow-up actions (e.g., engage with comments)

```python
async def post_publish_actions(note_id: str, publish_result: Dict):
    """Actions after successful publish"""

    # Save to database
    await db.published_notes.insert({
        'note_id': note_id,
        'xiaohongshu_url': publish_result['note_url'],
        'published_at': publish_result['published_at'],
        'status': 'published'
    })

    # Track metrics
    await metrics.increment('notes_published_total')

    # Schedule engagement check (after 1 hour)
    await schedule_task(
        task='check_engagement',
        note_id=note_id,
        delay_seconds=3600
    )

    return {
        'status': 'success',
        'note_url': publish_result['note_url']
    }
```

## Output Format

**Publishing Result**:
```json
{
  "status": "success",
  "note_id": "generated-note-uuid",
  "xiaohongshu_note_id": "64a1b2c3d4e5f6",
  "note_url": "https://www.xiaohongshu.com/explore/64a1b2c3d4e5f6",
  "published_at": "2025-11-13T10:40:00Z",
  "publish_duration_seconds": 45,
  "retries": 0
}
```
```

---

由于文档很长，我将继续在下一个文件中完成浏览器扩展程序设计和通信协议部分。让我先保存当前进度。

