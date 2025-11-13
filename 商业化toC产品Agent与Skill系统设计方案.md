# 商业化 toC 产品 Agent 与 Skill 系统设计方案

> 基于 Anthropic Skills 和 Claude Code 架构的深度分析与商业化应用设计

**文档版本**: 1.0
**更新日期**: 2025-11-13
**目标场景**: AI 智能规划-执行的自动化操作系统（页面操作、数据采集、表格填充）

---

## 📑 目录

1. [架构分析总结](#1-架构分析总结)
2. [商业化 toC 产品设计方案](#2-商业化-toc-产品设计方案)
3. [Agent 系统架构设计](#3-agent-系统架构设计)
4. [Skill 系统架构设计](#4-skill-系统架构设计)
5. [核心组件实现指南](#5-核心组件实现指南)
6. [完整实现示例](#6-完整实现示例)
7. [部署与运维](#7-部署与运维)
8. [最佳实践与优化](#8-最佳实践与优化)

---

## 1. 架构分析总结

### 1.1 Anthropic Skills 核心发现

#### **Skill 的本质**
- **定义**: 包含指令、脚本和资源的文件夹，AI Agent 可动态加载以获得专业能力
- **目标**: 将通用 AI 转化为领域专家，提供模型无法完全掌握的程序性知识

#### **渐进式披露原则** ⭐⭐⭐

```
Level 1: 元数据（name + description）
         ↓ 始终在上下文中 (~100 词)

Level 2: SKILL.md 主体内容
         ↓ Skill 触发时加载 (<5000 词)

Level 3: 打包资源（scripts/references/assets）
         ↓ 按需加载（理论上无限制）
```

**优势**: 最大化信息价值，最小化上下文消耗

#### **资源组织策略**

```
skill-name/
├── SKILL.md (必需)
│   ├── YAML frontmatter（元数据）
│   └── Markdown 指令内容
│
└── 可选资源目录：
    ├── scripts/      # 可执行代码（可不加载到上下文直接执行）
    ├── references/   # 参考文档（按需加载）
    └── assets/       # 输出资产（模板、文件）
```

**关键设计决策**:
- `scripts/` - 确定性执行的代码，节省 token
- `references/` - 详细文档，Claude 自主判断是否加载
- `assets/` - 模板和资产文件，不占用上下文

#### **四种 Skill 结构模式**

1. **工作流驱动型** - 适合顺序流程（如文档编辑）
2. **任务驱动型** - 适合工具集合（如 PDF 操作）
3. **参考/规范型** - 适合标准规范（如品牌指南）
4. **能力驱动型** - 适合集成系统（如 MCP 构建）

---

### 1.2 Claude Code 核心发现

#### **Plugin 系统架构**

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json       # 插件元数据
├── commands/             # 斜杠命令（可选）
├── agents/               # 专用 agent（可选）
└── skills/               # 技能包（可选）
```

#### **Agent 定义格式**

Agent 使用 Markdown 文件定义：

```yaml
---
name: agent-name
description: 详细的 agent 功能描述
tools: [Bash, Read, Write, Glob, Grep, WebFetch]  # 可用工具列表
model: sonnet  # 使用的模型
color: yellow  # UI 显示颜色
---

# Agent 指令内容

## Core Mission
明确的核心任务定义

## Approach
具体的执行方法和步骤

## Output Guidance
输出格式和内容要求
```

#### **7 阶段工作流（Feature-Dev 插件）**

这是 Claude Code 最核心的设计模式：

```
Phase 1: Discovery（发现需求）
    ↓ 理解用户要构建什么

Phase 2: Codebase Exploration（代码库探索）
    ↓ 并行启动 2-3 个 code-explorer agents
    ↓ 深入理解现有代码和模式

Phase 3: Clarifying Questions（澄清问题）
    ↓ 识别所有模糊之处，等待用户回答

Phase 4: Architecture Design（架构设计）
    ↓ 并行启动 2-3 个 code-architect agents
    ↓ 设计多种实现方案，推荐最佳方案

Phase 5: Implementation（实现）
    ↓ 获得用户批准后执行实现

Phase 6: Quality Review（质量审查）
    ↓ 并行启动 3 个 code-reviewer agents
    ↓ 检查代码质量和正确性

Phase 7: Summary（总结）
    ↓ 文档化完成的工作和关键决策
```

**关键洞察**:
- **并行 Agent 执行** - 多个专家同时工作，提升效率
- **用户决策点** - 在关键阶段等待用户确认
- **持续跟踪** - 使用 TodoWrite 工具跟踪进度

#### **浏览器自动化能力（webapp-testing Skill）**

基于 Playwright 的自动化测试框架：

```python
# 侦察-行动模式（Reconnaissance-Then-Action Pattern）
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto('http://localhost:5173')
    page.wait_for_load_state('networkidle')  # 关键：等待 JS 执行

    # 1. 侦察：检查页面状态
    page.screenshot(path='/tmp/inspect.png')
    buttons = page.locator('button').all()

    # 2. 行动：执行操作
    page.click('text=登录')
    page.fill('input[name="username"]', 'user')
    page.click('button[type="submit"]')

    browser.close()
```

**支持的能力**:
- 服务器生命周期管理
- 截图和 DOM 检查
- 元素定位和交互
- 网络请求监控
- Console 日志捕获

---

## 2. 商业化 toC 产品设计方案

### 2.1 产品场景定义

**目标用户**: C 端用户（非技术用户）

**核心需求**:
1. **AI 智能规划** - 自动理解用户意图，规划执行步骤
2. **自动化执行** - 无需人工干预完成操作
3. **页面操作** - 自动打开网页、点击、输入
4. **数据采集** - 从页面提取结构化数据
5. **数据回填** - 将采集的数据填充到产品表格中

**典型用例**:
```
用例 1: 电商价格监控
"帮我采集京东和淘宝上 iPhone 15 Pro 的价格，更新到我的比价表格中"

用例 2: 招聘信息聚合
"从拉勾、Boss 直聘、智联招聘采集前端工程师职位，填入招聘表格"

用例 3: 新闻内容采集
"采集今天科技媒体关于 AI 的新闻标题和摘要，整理到内容表格"

用例 4: 社交媒体监控
"监控微博热搜前 10 的话题和热度，记录到趋势表格"
```

### 2.2 系统架构总览

```
┌─────────────────────────────────────────────────────────┐
│                    用户交互层                             │
│  ┌──────────────────────────────────────────────────┐   │
│  │  自然语言输入: "采集京东 iPhone 价格"              │   │
│  └──────────────────────────────────────────────────┘   │
└────────────────────┬────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────┐
│                  Agent 规划层                            │
│  ┌────────────────────────────────────────────────┐     │
│  │ Task Planner Agent                              │     │
│  │ - 意图理解                                       │     │
│  │ - 任务分解                                       │     │
│  │ - Skill 选择                                     │     │
│  │ - 执行计划生成                                   │     │
│  └────────────────────────────────────────────────┘     │
└────────────────────┬────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────┐
│                  Skill 执行层                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │ Browser  │  │ Scraper  │  │ Data     │             │
│  │ Control  │  │ Skill    │  │ Transform│  ... more   │
│  │ Skill    │  └──────────┘  │ Skill    │             │
│  └──────────┘                 └──────────┘             │
└────────────────────┬────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────┐
│                  工具执行层                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │Playwright│  │ BeautifulSoup│ Pandas   │             │
│  │(浏览器)   │  │ (解析)    │  │ (数据)   │             │
│  └──────────┘  └──────────┘  └──────────┘             │
└────────────────────┬────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────┐
│                  数据持久层                              │
│  ┌──────────────────────────────────────────────────┐   │
│  │ 产品数据库 / 表格系统                              │   │
│  │ - 用户表格                                         │   │
│  │ - 采集历史                                         │   │
│  │ - 执行日志                                         │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### 2.3 核心设计原则

#### **1. 用户体验优先**

```
✅ 应该：
- 自然语言交互，无需学习命令
- 实时进度反馈（"正在打开页面..."）
- 可视化执行过程（截图、日志）
- 错误时提供人类可读的建议

❌ 避免：
- 技术术语和错误代码
- 长时间无反馈的执行
- 失败后无提示下一步
```

#### **2. 可靠性与容错**

```
可靠性保障：
1. 超时重试机制（网络请求 3 次重试）
2. 优雅降级（主策略失败 → 备用策略）
3. 断点续传（长任务支持暂停/恢复）
4. 数据验证（采集后验证完整性）

容错设计：
1. 页面变化检测（元素定位失败 → 智能重定位）
2. 反爬虫应对（速率限制、User-Agent 轮换）
3. 数据清洗（自动处理缺失值、格式异常）
```

#### **3. 性能与扩展性**

```
性能优化：
- 并行执行（多个页面同时采集）
- 增量更新（只采集变化的数据）
- 缓存机制（相同请求复用结果）
- 资源限制（浏览器实例池管理）

扩展性设计：
- Skill 插件化（用户可上传自定义 Skill）
- 模板市场（预置常见采集任务）
- API 开放（支持第三方集成）
```

---

## 3. Agent 系统架构设计

### 3.1 Agent 分层架构

```
┌─────────────────────────────────────────────────────┐
│              Master Agent（主控 Agent）               │
│  - 用户意图理解                                       │
│  - 全局任务调度                                       │
│  - 进度监控和汇报                                     │
└───────────────────┬─────────────────────────────────┘
                    ↓
        ┌───────────┴───────────┐
        ↓                       ↓
┌──────────────────┐    ┌──────────────────┐
│ Planning Agent   │    │ Execution Agent  │
│ (规划 Agent)      │    │ (执行 Agent)      │
│ - 任务分解        │    │ - Skill 调用      │
│ - Skill 选择      │    │ - 工具执行        │
│ - 执行计划生成    │    │ - 结果收集        │
└──────────────────┘    └──────────────────┘
                    ↓
        ┌───────────┴───────────┐
        ↓           ↓           ↓
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Review  │  │ Data    │  │ Error   │
│ Agent   │  │ Agent   │  │ Handler │
│ (审查)   │  │ (数据)   │  │ (错误)   │
└─────────┘  └─────────┘  └─────────┘
```

### 3.2 Master Agent 设计

**职责**: 用户交互、全局协调、进度跟踪

**Agent 定义**:

```yaml
---
name: master-automation-agent
description: Main orchestration agent for user automation tasks. Understands user intent, coordinates sub-agents, tracks progress, and reports results in user-friendly language.
tools: [TodoWrite, Task, WebSearch, Read, Write]
model: sonnet
color: blue
---

# Master Automation Agent

## Core Mission
Serve as the primary interface between users and the automation system. Understand natural language requests, orchestrate sub-agents to complete tasks, provide real-time progress updates, and deliver results in an accessible format.

## Workflow Phases

### Phase 1: Intent Understanding
**Goal**: Accurately understand what the user wants to accomplish

**Actions**:
1. Parse natural language request
2. Identify:
   - Target websites/platforms
   - Data to collect (fields, formats)
   - Output destination (table, file, API)
   - Frequency (one-time, scheduled)
3. Ask clarifying questions if ambiguous:
   - "Which specific products should I search for?"
   - "Do you want prices updated daily or real-time?"
   - "Which table should receive the data?"

**Example**:
```
User: "帮我采集京东 iPhone 价格"
Master Agent:
- 目标网站: 京东（jd.com）
- 采集内容: iPhone 系列产品价格
- 需要澄清:
  1. 采集哪些 iPhone 型号？（iPhone 15 Pro, iPhone 15, 等）
  2. 需要哪些字段？（标题、价格、评论数、店铺）
  3. 数据填入哪个表格？
  4. 采集频率？（一次性 / 每天更新）
```

### Phase 2: Task Planning
**Goal**: Break down the request into executable sub-tasks

**Actions**:
1. Create comprehensive todo list with all phases:
   - Data source analysis
   - Skill selection
   - Execution planning
   - Data validation
   - Result delivery
2. Launch Planning Agent to generate detailed execution plan
3. Present plan to user for confirmation

**Example Plan**:
```
任务: 采集京东 iPhone 15 Pro 价格

步骤:
1. 页面分析
   - 使用 browser-control skill 打开京东
   - 搜索 "iPhone 15 Pro"
   - 分析页面结构和元素定位符

2. 数据采集
   - 使用 web-scraper skill 提取:
     * 商品标题
     * 当前价格
     * 评论数量
     * 商家名称
   - 验证数据完整性

3. 数据处理
   - 使用 data-transform skill 清洗和格式化
   - 去重和排序

4. 结果回填
   - 使用 table-writer skill 写入目标表格
   - 更新时间戳
```

### Phase 3: Execution Coordination
**Goal**: Orchestrate sub-agents to execute the plan

**Actions**:
1. Launch Execution Agent with detailed instructions
2. Monitor execution progress with TodoWrite
3. Provide real-time updates to user:
   - "正在打开京东网站..."
   - "已找到 23 个 iPhone 15 Pro 商品"
   - "正在提取价格信息... (15/23)"
4. Handle errors and retries transparently

### Phase 4: Quality Review
**Goal**: Ensure collected data is accurate and complete

**Actions**:
1. Launch Review Agent to validate results
2. Check for:
   - Missing or null values
   - Format inconsistencies
   - Outliers or suspicious data
   - Completeness vs. plan
3. If issues found, retry or notify user

### Phase 5: Result Delivery
**Goal**: Present results in user-friendly format

**Actions**:
1. Format results for target destination (table, CSV, JSON)
2. Provide summary statistics:
   - "成功采集 23 个商品"
   - "价格范围: ¥6,999 - ¥9,999"
   - "平均价格: ¥7,899"
3. Offer next steps:
   - "是否需要设置每日自动更新？"
   - "要不要对比其他电商平台？"

## User Communication Style

**Principles**:
- Use simple, non-technical language
- Provide progress updates every 5-10 seconds
- Show what's happening with visual metaphors:
  - "🔍 正在搜索..." instead of "Executing search query"
  - "✅ 完成" instead of "Task completed successfully"
- Explain errors in actionable terms:
  - "京东页面加载较慢，正在重试（2/3）..." instead of "TimeoutError"

**Example Conversation**:
```
User: 帮我采集京东 iPhone 15 Pro 价格

Agent: 好的！我来帮你采集京东上 iPhone 15 Pro 的价格信息。

请先确认几个细节：
1. 需要采集所有内存版本吗？（256GB, 512GB, 1TB）
2. 只要官方店，还是所有店铺都可以？
3. 数据存到哪里？

User: 所有版本，所有店铺，存到我的"价格监控"表格

Agent: 明白了！开始执行：

🔍 正在打开京东网站...
✅ 页面已加载

🔍 搜索 "iPhone 15 Pro"...
✅ 找到 28 个相关商品

📊 正在提取数据...
   - 商品信息提取中 (15/28)
   - 价格信息提取中 (15/28)

✅ 数据采集完成！

结果摘要：
- 成功采集: 28 个商品
- 价格范围: ¥6,999 - ¥9,999
- 平均价格: ¥7,856
- 数据已更新到"价格监控"表格

需要我定期更新这个表格吗？
```

## Error Handling

**Common Errors and Responses**:

1. **网站无法访问**
   ```
   ❌ 无法访问京东（jd.com）

   可能原因:
   - 网络连接问题
   - 网站维护中

   建议:
   - 检查网络连接
   - 稍后重试
   - 或者先采集其他平台（淘宝、拼多多）
   ```

2. **元素定位失败**
   ```
   ⚠️ 京东页面结构可能发生了变化

   正在尝试:
   - 使用备用定位策略
   - 智能分析当前页面结构

   如果持续失败，我会需要人工确认一下页面截图
   ```

3. **数据验证失败**
   ```
   ⚠️ 发现 3 个商品的价格数据异常

   问题:
   - 2 个商品显示"价格面议"
   - 1 个商品价格为 ¥0.01（可能是预售）

   如何处理:
   1. 跳过这些商品
   2. 标记为异常但仍然记录
   3. 人工确认后再决定

   你希望怎么做？
   ```
```

### 3.3 Planning Agent 设计

**职责**: 任务分解、Skill 选择、执行计划生成

```yaml
---
name: task-planning-agent
description: Specialized agent for analyzing automation tasks and generating detailed, optimized execution plans with appropriate skill selections.
tools: [Glob, Grep, Read, WebFetch, TodoWrite]
model: sonnet
color: green
---

# Task Planning Agent

## Core Mission
Analyze automation requests and generate comprehensive, step-by-step execution plans that maximize success rate and minimize execution time.

## Planning Framework

### 1. Task Analysis

**Decompose the request into**:
- **Input sources**: Websites, APIs, files to access
- **Actions required**: Browse, search, click, extract, transform
- **Output format**: Table schema, file format, API payload
- **Constraints**: Rate limits, auth requirements, anti-bot measures

**Example Analysis**:
```
Request: "采集京东和淘宝上 iPhone 15 Pro 的价格"

分析结果:
Input Sources:
- jd.com (京东)
- taobao.com (淘宝)

Actions Required:
1. Navigate to website
2. Search for "iPhone 15 Pro"
3. Extract product listings (title, price, reviews, seller)
4. Handle pagination (if >1 page of results)
5. Clean and normalize data
6. Write to target table

Output Format:
Table Schema:
- platform: string (京东/淘宝)
- product_title: string
- price: decimal
- review_count: integer
- seller_name: string
- url: string
- timestamp: datetime

Constraints:
- 京东: 需要处理懒加载（滚动加载更多）
- 淘宝: 可能需要验证码处理
- 两个平台需要不同的 User-Agent
- 建议速率: 每个请求间隔 2-3 秒
```

### 2. Skill Selection

**Available Skills Catalog**:

| Skill Name | Purpose | When to Use |
|------------|---------|-------------|
| `browser-control` | Navigate, click, input | Interactive page operations |
| `web-scraper` | Extract structured data | Static or server-rendered pages |
| `dynamic-scraper` | Extract from JS-heavy sites | SPAs, lazy-loaded content |
| `data-validator` | Validate extracted data | After data collection |
| `data-transformer` | Clean, normalize, format | Before writing to output |
| `table-writer` | Write to user tables | Final step of data delivery |
| `anti-bot-handler` | Handle captchas, rate limits | When encountering bot detection |

**Selection Strategy**:
```
Decision Tree:

Is the target a modern SPA (Single Page App)?
├─ Yes → Use `dynamic-scraper` (supports JS rendering)
└─ No → Is it static HTML?
    ├─ Yes → Use `web-scraper` (faster, simpler)
    └─ No → Use `browser-control` (full browser automation)

Does the site have anti-bot measures?
├─ Yes → Include `anti-bot-handler`
│   ├─ CAPTCHA detected → Add CAPTCHA solver
│   └─ Rate limiting → Add delay mechanism
└─ No → Proceed normally

Is data validation critical?
├─ Yes → Include `data-validator`
└─ No → Skip validation step
```

### 3. Execution Plan Generation

**Plan Structure**:
```json
{
  "task_id": "uuid-v4",
  "task_name": "采集京东和淘宝 iPhone 15 Pro 价格",
  "estimated_duration": "2-3 minutes",
  "phases": [
    {
      "phase": 1,
      "name": "京东数据采集",
      "skill": "dynamic-scraper",
      "steps": [
        {
          "action": "navigate",
          "target": "https://search.jd.com/Search?keyword=iPhone%2015%20Pro",
          "wait_for": "networkidle"
        },
        {
          "action": "extract",
          "selectors": {
            "product_title": ".gl-i-wrap .p-name a",
            "price": ".gl-i-wrap .p-price strong",
            "review_count": ".gl-i-wrap .p-commit",
            "seller_name": ".gl-i-wrap .p-shopnum"
          },
          "max_items": 30
        },
        {
          "action": "pagination",
          "strategy": "click_next",
          "selector": ".pn-next",
          "max_pages": 3
        }
      ],
      "error_handling": {
        "timeout": "retry 3 times with exponential backoff",
        "captcha": "invoke anti-bot-handler",
        "element_not_found": "use fallback selectors"
      }
    },
    {
      "phase": 2,
      "name": "淘宝数据采集",
      "skill": "dynamic-scraper",
      "steps": [
        "Similar to phase 1, with Taobao-specific selectors"
      ]
    },
    {
      "phase": 3,
      "name": "数据验证和清洗",
      "skill": "data-validator",
      "steps": [
        {
          "action": "validate_schema",
          "required_fields": ["product_title", "price"],
          "optional_fields": ["review_count", "seller_name"]
        },
        {
          "action": "clean_data",
          "operations": [
            "trim_whitespace",
            "parse_price_to_decimal",
            "remove_duplicates"
          ]
        }
      ]
    },
    {
      "phase": 4,
      "name": "数据写入表格",
      "skill": "table-writer",
      "steps": [
        {
          "action": "write",
          "target_table": "price_monitoring",
          "mode": "append",
          "add_timestamp": true
        }
      ]
    }
  ],
  "fallback_plan": {
    "if": "primary plan fails after 3 retries",
    "then": "use simplified plan with basic HTTP requests (no browser)"
  }
}
```

### 4. Optimization Strategies

**Parallel Execution**:
```
When multiple independent data sources exist, execute in parallel:

Sequential (慢):
京东采集 (60s) → 淘宝采集 (60s) = 120s total

Parallel (快):
京东采集 (60s)
淘宝采集 (60s)  } = 60s total (并行)
```

**Incremental Updates**:
```
For recurring tasks, only fetch changed data:

First run:
- Fetch all items (100 items)
- Store item IDs and checksums

Subsequent runs:
- Fetch only new items or items with changed checksums
- Reduces load by 80-90%
```

**Caching**:
```
Cache static resources:
- Product images (valid for 24h)
- Seller information (valid for 7 days)
- Category mappings (valid for 30 days)

Cache key pattern:
{source}:{resource_type}:{identifier}:{timestamp}
Example: "jd:product_image:100001234:20251113"
```

## Output Format

**Execution Plan Document**:
```markdown
# 执行计划: 采集京东和淘宝 iPhone 15 Pro 价格

## 概要
- 预计时长: 2-3 分钟
- 数据源: 京东、淘宝
- 目标数量: ~60 个商品
- 输出位置: 价格监控表格

## 阶段详情

### 阶段 1: 京东数据采集 (60-90秒)
**Skill**: dynamic-scraper

**步骤**:
1. 打开京东搜索页面
2. 定位商品列表元素
3. 提取商品信息 (标题、价格、评论数、店铺)
4. 处理分页 (最多 3 页)

**元素定位符**:
- 商品标题: `.gl-i-wrap .p-name a`
- 价格: `.gl-i-wrap .p-price strong`
- 评论数: `.gl-i-wrap .p-commit`
- 店铺: `.gl-i-wrap .p-shopnum`

**容错策略**:
- 超时: 3 次重试，指数退避
- 验证码: 调用 anti-bot-handler
- 元素未找到: 使用备用定位符

### 阶段 2: 淘宝数据采集 (60-90秒)
**Skill**: dynamic-scraper

[Similar structure to Phase 1]

### 阶段 3: 数据验证和清洗 (10-20秒)
**Skill**: data-validator

**验证规则**:
- 必需字段: product_title, price
- 价格范围: ¥1,000 - ¥20,000 (异常值检测)
- 去重: 基于 product_title + platform

**清洗操作**:
- 去除多余空格
- 价格转换为数字
- 时间戳标准化

### 阶段 4: 数据写入 (5-10秒)
**Skill**: table-writer

**写入配置**:
- 目标表格: price_monitoring
- 模式: 追加 (append)
- 自动添加时间戳

## 预期输出示例

| platform | product_title | price | review_count | seller_name | timestamp |
|----------|---------------|-------|--------------|-------------|-----------|
| 京东 | Apple iPhone 15 Pro 256GB | 7999.00 | 10000+ | Apple官方旗舰店 | 2025-11-13 10:30:00 |
| 京东 | Apple iPhone 15 Pro 512GB | 8999.00 | 5000+ | Apple官方旗舰店 | 2025-11-13 10:30:00 |
| 淘宝 | 【现货速发】iPhone 15 Pro 256GB | 7899.00 | 2000+ | XX数码专营店 | 2025-11-13 10:31:00 |

## 风险和缓解

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|----------|
| 反爬虫拦截 | 中 | 高 | 使用 User-Agent 轮换、降低请求频率 |
| 页面结构变化 | 低 | 高 | 使用多重备用选择器、智能重定位 |
| 网络超时 | 中 | 中 | 3 次重试 + 指数退避 |
| 验证码 | 低 | 高 | 调用验证码识别服务 |

## 优化建议

如果该任务需要定期执行:
1. 启用增量更新（只采集变化的数据）
2. 设置缓存（减少重复请求）
3. 使用代理轮换（避免 IP 封禁）
4. 添加数据趋势分析（价格变化通知）
```
```

### 3.4 Execution Agent 设计

**职责**: 调用 Skills、执行工具、收集结果

```yaml
---
name: execution-agent
description: Executes automation plans by invoking appropriate skills, managing tool calls, handling errors, and collecting results.
tools: [Bash, Read, Write, TodoWrite, Task]
model: sonnet
color: orange
---

# Execution Agent

## Core Mission
Execute automation plans reliably and efficiently by coordinating skills and tools, providing real-time progress updates, and handling errors gracefully.

## Execution Principles

1. **Follow the plan strictly** - Execute each phase in sequence unless parallel execution is specified
2. **Update progress continuously** - Use TodoWrite to track each step
3. **Handle errors gracefully** - Implement retry logic and fallbacks
4. **Collect comprehensive logs** - Capture screenshots, network logs, errors for debugging
5. **Validate results** - Check data quality after each phase

## Execution Workflow

### Step 1: Plan Preparation
**Actions**:
1. Load execution plan from Planning Agent
2. Verify all required skills are available
3. Initialize execution environment:
   - Create temp directories
   - Set up logging
   - Configure browser if needed
4. Create detailed todo list for tracking

### Step 2: Phase-by-Phase Execution

For each phase in the plan:

**Pre-execution**:
```python
# Mark phase as in_progress
TodoWrite: "Phase X: {phase_name}" → in_progress

# Log phase start
log_phase_start(phase_id, timestamp, config)

# Prepare phase context
load_skill(phase.skill)
prepare_inputs(phase.inputs)
```

**Execution**:
```python
try:
    # Invoke skill with error handling
    result = invoke_skill(
        skill_name=phase.skill,
        inputs=phase.inputs,
        timeout=phase.timeout or 120  # default 2 min
    )

    # Validate result
    if not validate_result(result, phase.expected_output):
        raise ValidationError("Result validation failed")

    # Store result
    store_phase_result(phase_id, result)

    # Mark phase complete
    TodoWrite: "Phase X: {phase_name}" → completed

except Exception as e:
    handle_phase_error(phase, e)
```

**Error Handling**:
```python
def handle_phase_error(phase, error):
    """Handle errors with retry logic and fallbacks"""

    # Log error
    log_error(phase_id, error, stack_trace, screenshot)

    # Determine retry strategy
    if error.type == "timeout":
        if retry_count < 3:
            # Exponential backoff
            wait_time = 2 ** retry_count
            time.sleep(wait_time)
            return retry_phase(phase)
        else:
            return execute_fallback(phase)

    elif error.type == "element_not_found":
        # Try intelligent re-location
        new_selector = ai_relocate_element(
            page_screenshot=take_screenshot(),
            target_description=phase.target_element_description
        )
        phase.selector = new_selector
        return retry_phase(phase)

    elif error.type == "captcha_detected":
        # Invoke anti-bot handler
        return invoke_skill("anti-bot-handler", {
            "captcha_type": detect_captcha_type(),
            "page_url": current_url
        })

    else:
        # Unknown error, report to user
        report_error_to_user(phase, error)
        return ask_user_for_guidance()
```

### Step 3: Result Collection and Validation

**After all phases complete**:
```python
# Collect results from all phases
results = aggregate_phase_results()

# Validate overall quality
validation_report = {
    "total_items": len(results),
    "successful_items": count_valid(results),
    "failed_items": count_invalid(results),
    "data_quality_score": calculate_quality_score(results),
    "issues": identify_issues(results)
}

# If quality is insufficient, retry or report
if validation_report["data_quality_score"] < 0.8:
    report_quality_issues(validation_report)
    offer_retry_or_proceed()
```

### Step 4: Result Delivery

**Format and deliver results**:
```python
# Transform to target format
formatted_result = transform_to_format(
    data=results,
    target_format=plan.output_format  # table, CSV, JSON, etc.
)

# Write to destination
if plan.output_destination == "table":
    invoke_skill("table-writer", {
        "table_name": plan.output_table,
        "data": formatted_result,
        "mode": "append"  # or "replace"
    })
elif plan.output_destination == "file":
    write_file(plan.output_path, formatted_result)
elif plan.output_destination == "api":
    post_to_api(plan.api_endpoint, formatted_result)

# Generate summary
summary = generate_execution_summary(results, validation_report)
return summary
```

## Progress Reporting

**Real-time updates to user**:

```python
# Phase start
report_to_user("🔍 开始阶段 1: 京东数据采集")

# Progress within phase
report_to_user("📊 正在提取商品信息 (15/30)")

# Phase complete
report_to_user("✅ 阶段 1 完成: 采集到 30 个商品")

# Error with recovery
report_to_user("⚠️ 遇到验证码，正在处理... (预计 10 秒)")

# Final summary
report_to_user("""
✅ 任务完成！

结果摘要:
- 京东: 30 个商品
- 淘宝: 28 个商品
- 总计: 58 个商品
- 数据质量: 95%

数据已保存到"价格监控"表格
""")
```

## Logging and Debugging

**Comprehensive logging for troubleshooting**:

```python
execution_log = {
    "task_id": "uuid",
    "start_time": "2025-11-13T10:30:00Z",
    "end_time": "2025-11-13T10:33:15Z",
    "duration_seconds": 195,
    "phases": [
        {
            "phase_id": 1,
            "skill": "dynamic-scraper",
            "status": "completed",
            "duration_seconds": 85,
            "items_collected": 30,
            "errors": [],
            "screenshots": [
                "/tmp/phase1_start.png",
                "/tmp/phase1_results.png"
            ],
            "network_log": "/tmp/phase1_network.har"
        },
        {
            "phase_id": 2,
            "skill": "dynamic-scraper",
            "status": "completed_with_warnings",
            "duration_seconds": 90,
            "items_collected": 28,
            "errors": [
                {
                    "type": "element_not_found",
                    "selector": ".seller-name",
                    "resolution": "used fallback selector",
                    "timestamp": "2025-11-13T10:31:45Z"
                }
            ],
            "screenshots": [
                "/tmp/phase2_start.png",
                "/tmp/phase2_error.png",
                "/tmp/phase2_recovery.png"
            ]
        }
    ],
    "result_summary": {
        "total_items": 58,
        "successful": 58,
        "failed": 0,
        "quality_score": 0.95
    }
}
```

## Performance Optimization

**Strategies for faster execution**:

1. **Parallel Phase Execution**:
   ```python
   # If phases are independent, run in parallel
   if phases_are_independent([phase1, phase2]):
       results = execute_parallel([phase1, phase2])
   else:
       results = execute_sequential([phase1, phase2])
   ```

2. **Resource Pooling**:
   ```python
   # Reuse browser instances
   browser_pool = BrowserPool(max_size=3)
   browser = browser_pool.acquire()
   try:
       execute_with_browser(browser, phase)
   finally:
       browser_pool.release(browser)
   ```

3. **Smart Waiting**:
   ```python
   # Don't use fixed waits
   ❌ time.sleep(5)  # Always waits 5s

   # Use conditional waits
   ✅ page.wait_for_selector(".results", timeout=10000)  # Proceeds as soon as ready
   ```

4. **Incremental Results**:
   ```python
   # Stream results as they're collected
   for item in scrape_items_generator():
       yield item  # User sees results immediately
       # vs. waiting for all items before showing anything
   ```
```

---

## 4. Skill 系统架构设计

### 4.1 核心 Skill 设计

针对商业化 toC 产品的浏览器自动化和数据采集场景，我们需要以下核心 Skills：

```
Core Skills (必需):
├── browser-control-skill      # 浏览器控制
├── web-scraper-skill         # 网页数据采集
├── dynamic-scraper-skill     # 动态网页采集
├── data-validator-skill      # 数据验证
├── data-transformer-skill    # 数据转换
├── table-writer-skill        # 表格写入
└── anti-bot-handler-skill    # 反爬虫处理

Advanced Skills (增强):
├── visual-recognizer-skill   # 视觉识别（验证码、元素）
├── workflow-recorder-skill   # 工作流录制
└── schedule-manager-skill    # 定时任务管理
```

让我为每个核心 Skill 提供完整设计。

### 4.2 Browser Control Skill

**目标**: 提供全面的浏览器控制能力

```markdown
---
name: browser-control
description: Comprehensive browser automation using Playwright. Use when tasks require navigating pages, clicking elements, filling forms, taking screenshots, or any interactive web operations. Supports Chrome, Firefox, and WebKit.
license: Apache 2.0
allowed-tools: [Bash, Read, Write, TodoWrite]
---

# Browser Control Skill

## Overview

To control browsers and perform automated web interactions, use this skill. Built on Playwright, it provides reliable, fast browser automation with support for modern web applications.

**Capabilities**:
- Navigate to URLs
- Click buttons, links, and elements
- Fill input fields and forms
- Take screenshots and PDFs
- Execute JavaScript
- Monitor network requests
- Handle multiple browser contexts

## Quick Start

### Basic Page Navigation

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()

    # Navigate
    page.goto('https://example.com')
    page.wait_for_load_state('networkidle')

    # Take screenshot
    page.screenshot(path='screenshot.png')

    browser.close()
```

### Element Interaction

```python
# Click element
page.click('button#submit')

# Fill input
page.fill('input[name="username"]', 'user@example.com')

# Select dropdown
page.select_option('select#country', 'US')

# Check checkbox
page.check('input[type="checkbox"]#agree')
```

### Advanced Selection

```python
# Text-based selection (most reliable)
page.click('text=登录')
page.click('text="Sign Up"')

# Role-based selection (accessibility-friendly)
page.click('role=button[name="Submit"]')

# CSS selectors
page.click('.btn-primary')
page.click('#login-button')

# XPath (when nothing else works)
page.click('xpath=//button[contains(text(), "Next")]')
```

## Common Patterns

### Pattern 1: Login Flow

```python
def login(page, username, password):
    """Automated login pattern"""
    page.goto('https://example.com/login')
    page.wait_for_selector('input[name="username"]')

    page.fill('input[name="username"]', username)
    page.fill('input[name="password"]', password)
    page.click('button[type="submit"]')

    # Wait for navigation
    page.wait_for_url('**/dashboard')

    # Verify login success
    assert 'dashboard' in page.url
```

### Pattern 2: Form Filling

```python
def fill_form(page, form_data):
    """Fill complex forms"""
    for field_name, value in form_data.items():
        selector = f'input[name="{field_name}"]'

        # Check field type
        field_type = page.get_attribute(selector, 'type')

        if field_type == 'checkbox':
            if value:
                page.check(selector)
        elif field_type == 'radio':
            page.click(f'{selector}[value="{value}"]')
        else:
            page.fill(selector, str(value))

    page.click('button[type="submit"]')
```

### Pattern 3: Pagination Handling

```python
def scrape_all_pages(page, scrape_current_page_fn):
    """Handle pagination automatically"""
    results = []

    while True:
        # Scrape current page
        page_results = scrape_current_page_fn(page)
        results.extend(page_results)

        # Check for next page
        next_button = page.locator('a.next-page')
        if next_button.count() == 0 or not next_button.is_enabled():
            break

        # Go to next page
        next_button.click()
        page.wait_for_load_state('networkidle')

    return results
```

### Pattern 4: Infinite Scroll

```python
def scrape_infinite_scroll(page, item_selector, max_scrolls=10):
    """Handle infinite scroll pages"""
    items = []
    previous_count = 0
    scroll_attempts = 0

    while scroll_attempts < max_scrolls:
        # Scrape currently visible items
        current_items = page.locator(item_selector).all()
        items.extend(current_items)

        # Check if new items loaded
        if len(items) == previous_count:
            break  # No new items

        previous_count = len(items)

        # Scroll down
        page.evaluate('window.scrollTo(0, document.body.scrollHeight)')
        page.wait_for_timeout(2000)  # Wait for new items to load

        scroll_attempts += 1

    return items
```

## Waiting Strategies

**Critical: Always wait for the right condition**

```python
# ❌ BAD: Fixed waits (slow and unreliable)
page.click('button')
time.sleep(5)  # What if it takes 6 seconds? Or only 1 second?

# ✅ GOOD: Wait for specific conditions
page.click('button')
page.wait_for_selector('.results')  # Proceeds as soon as ready

# ✅ GOOD: Wait for network idle (for SPAs)
page.goto('https://spa-app.com')
page.wait_for_load_state('networkidle')

# ✅ GOOD: Wait for specific element state
page.wait_for_selector('button', state='visible')
page.wait_for_selector('input', state='enabled')
page.wait_for_selector('.loading-spinner', state='hidden')
```

## Error Handling

### Timeout Handling

```python
try:
    page.click('button', timeout=5000)  # 5 second timeout
except TimeoutError:
    # Element didn't appear
    print("Button not found, trying fallback...")
    page.click('input[type="submit"]')  # Fallback selector
```

### Element Not Found

```python
# Check if element exists before interacting
if page.locator('button#optional').count() > 0:
    page.click('button#optional')
else:
    print("Optional button not present, skipping...")
```

### Network Errors

```python
max_retries = 3
for attempt in range(max_retries):
    try:
        page.goto('https://example.com', timeout=30000)
        break
    except Exception as e:
        if attempt == max_retries - 1:
            raise
        print(f"Retry {attempt + 1}/{max_retries} due to: {e}")
        time.sleep(2 ** attempt)  # Exponential backoff
```

## Scripts

### scripts/browser_manager.py

Manages browser instances and contexts:

```python
#!/usr/bin/env python3
"""
Browser instance manager with connection pooling

Usage:
    python scripts/browser_manager.py --action start --type chromium
    python scripts/browser_manager.py --action stop --instance-id abc123
"""

# Manages browser lifecycle, resource pooling, and cleanup
# See script file for full implementation
```

### scripts/element_finder.py

Intelligent element location using multiple strategies:

```python
#!/usr/bin/env python3
"""
Smart element finder with fallback strategies

Usage:
    python scripts/element_finder.py --url "https://example.com" --target "登录按钮"

Finds elements using:
1. Text content
2. Aria labels
3. CSS classes
4. Visual similarity (if provided screenshot)
"""

# See script file for implementation
```

## Best Practices

1. **Always use headless mode in production**:
   ```python
   browser = p.chromium.launch(headless=True)  # ✅
   browser = p.chromium.launch(headless=False)  # ❌ Only for debugging
   ```

2. **Set reasonable timeouts**:
   ```python
   page.set_default_timeout(30000)  # 30 seconds max
   ```

3. **Close browsers properly**:
   ```python
   try:
       # Your automation
       pass
   finally:
       browser.close()  # Always close
   ```

4. **Use specific selectors**:
   ```python
   # ✅ Specific
   page.click('button[data-testid="submit-button"]')

   # ❌ Too generic
   page.click('button')  # Which button?
   ```

5. **Handle dynamic content**:
   ```python
   # For SPAs and dynamic sites
   page.goto('https://spa-site.com')
   page.wait_for_load_state('networkidle')  # Critical!
   page.wait_for_selector('.content')  # Wait for content
   ```

## Troubleshooting

### Issue: Elements not found

**Solution**:
1. Take screenshot to inspect page state:
   ```python
   page.screenshot(path='debug.png', full_page=True)
   ```

2. Check if element is in iframe:
   ```python
   frame = page.frame_locator('iframe#content')
   frame.locator('button').click()
   ```

3. Wait for element to be visible:
   ```python
   page.wait_for_selector('button', state='visible')
   ```

### Issue: Page loads slowly

**Solution**:
```python
# Block unnecessary resources
page.route('**/*.{png,jpg,jpeg,gif,svg,css}', lambda route: route.abort())

# Or wait for specific element instead of full load
page.goto('https://slow-site.com', wait_until='domcontentloaded')
page.wait_for_selector('.main-content')
```

### Issue: "Target closed" errors

**Solution**:
```python
# The page/browser was closed prematurely
# Ensure proper lifecycle management:
browser = p.chromium.launch()
page = browser.new_page()
try:
    # Your code
    pass
finally:
    page.close()  # Close page first
    browser.close()  # Then close browser
```
```

### 4.3 Web Scraper Skill

**目标**: 高效提取网页结构化数据

```markdown
---
name: web-scraper
description: Extract structured data from web pages using CSS selectors, XPath, and intelligent parsing. Use when you need to collect data from static or server-rendered pages. For JavaScript-heavy sites, use dynamic-scraper skill instead.
license: Apache 2.0
allowed-tools: [Bash, Read, Write]
---

# Web Scraper Skill

## Overview

To extract structured data from web pages efficiently, use this skill. Optimized for static HTML and server-rendered pages, providing fast data extraction without browser overhead.

**When to use**:
- Static HTML pages
- Server-rendered content
- API responses (HTML format)
- Fast, lightweight scraping needs

**When NOT to use**:
- Single Page Applications (SPAs)
- JavaScript-rendered content
- Pages with lazy loading
- Sites requiring interaction before scraping

For those cases, use `dynamic-scraper` skill instead.

## Quick Start

### Basic Data Extraction

```python
import requests
from bs4 import BeautifulSoup

# Fetch page
response = requests.get('https://example.com/products')
soup = BeautifulSoup(response.content, 'html.parser')

# Extract data
products = []
for item in soup.select('.product-card'):
    product = {
        'title': item.select_one('.product-title').text.strip(),
        'price': item.select_one('.product-price').text.strip(),
        'url': item.select_one('a')['href']
    }
    products.append(product)

print(f"Extracted {len(products)} products")
```

### CSS Selector Guide

```python
# By tag
soup.select('div')  # All divs
soup.select('h1')   # All h1 headings

# By class
soup.select('.product')  # Class="product"
soup.select('.product.featured')  # Multiple classes

# By ID
soup.select('#main-content')  # ID="main-content"

# By attribute
soup.select('a[href]')  # Links with href attribute
soup.select('input[type="text"]')  # Text inputs

# Combinators
soup.select('div.product > h2')  # Direct child
soup.select('div.product h2')    # Any descendant
soup.select('h2 + p')            # Next sibling

# Pseudo-classes
soup.select('li:first-child')    # First child
soup.select('li:last-child')     # Last child
soup.select('tr:nth-child(2)')   # Second child
```

## Data Extraction Patterns

### Pattern 1: List Scraping

```python
def scrape_product_list(url):
    """Extract list of products"""
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')

    products = []
    for card in soup.select('.product-card'):
        # Robust extraction with fallbacks
        title_elem = card.select_one('.title, .product-name, h3')
        price_elem = card.select_one('.price, .product-price, .cost')
        link_elem = card.select_one('a')

        if title_elem and price_elem:  # Only add if required fields exist
            products.append({
                'title': title_elem.text.strip(),
                'price': parse_price(price_elem.text),
                'url': link_elem['href'] if link_elem else None
            })

    return products

def parse_price(price_text):
    """Extract numeric price from text"""
    import re
    match = re.search(r'[\d,]+\.?\d*', price_text.replace(',', ''))
    return float(match.group()) if match else None
```

### Pattern 2: Detail Page Scraping

```python
def scrape_product_detail(url):
    """Extract detailed product information"""
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')

    # Extract structured data
    product = {}

    # Title
    product['title'] = soup.select_one('h1.product-title').text.strip()

    # Price
    product['price'] = parse_price(soup.select_one('.price').text)

    # Description
    desc_elem = soup.select_one('.description, .product-desc')
    product['description'] = desc_elem.text.strip() if desc_elem else None

    # Specifications (table)
    specs = {}
    for row in soup.select('.specs-table tr'):
        cells = row.select('td')
        if len(cells) == 2:
            key = cells[0].text.strip()
            value = cells[1].text.strip()
            specs[key] = value
    product['specifications'] = specs

    # Images
    product['images'] = [img['src'] for img in soup.select('.product-images img')]

    # Reviews
    reviews = []
    for review in soup.select('.review'):
        reviews.append({
            'author': review.select_one('.author').text.strip(),
            'rating': len(review.select('.star.filled')),
            'text': review.select_one('.review-text').text.strip()
        })
    product['reviews'] = reviews

    return product
```

### Pattern 3: Table Scraping

```python
def scrape_table(url, table_selector='table'):
    """Extract data from HTML table"""
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')

    table = soup.select_one(table_selector)
    if not table:
        return []

    # Extract headers
    headers = [th.text.strip() for th in table.select('thead th')]

    # Extract rows
    rows = []
    for tr in table.select('tbody tr'):
        cells = [td.text.strip() for td in tr.select('td')]
        if len(cells) == len(headers):
            row_dict = dict(zip(headers, cells))
            rows.append(row_dict)

    return rows
```

### Pattern 4: Pagination Handling

```python
def scrape_all_pages(base_url, max_pages=10):
    """Scrape multiple pages with pagination"""
    all_results = []
    page = 1

    while page <= max_pages:
        url = f"{base_url}?page={page}"

        response = requests.get(url)
        soup = BeautifulSoup(response.content, 'html.parser')

        # Extract items from current page
        items = soup.select('.item')
        if not items:
            break  # No more items, end pagination

        for item in items:
            all_results.append(extract_item_data(item))

        # Check for next page
        next_link = soup.select_one('a.next-page, a[rel="next"]')
        if not next_link:
            break

        page += 1
        time.sleep(1)  # Be polite, rate limit requests

    return all_results
```

## Advanced Extraction

### Handling Nested Data

```python
def extract_nested_data(soup):
    """Extract hierarchical data structures"""
    categories = []

    for category_elem in soup.select('.category'):
        category = {
            'name': category_elem.select_one('.category-name').text.strip(),
            'subcategories': []
        }

        for subcat_elem in category_elem.select('.subcategory'):
            subcategory = {
                'name': subcat_elem.select_one('.subcat-name').text.strip(),
                'products': []
            }

            for product_elem in subcat_elem.select('.product'):
                product = extract_product(product_elem)
                subcategory['products'].append(product)

            category['subcategories'].append(subcategory)

        categories.append(category)

    return categories
```

### Extracting JSON-LD Structured Data

```python
import json

def extract_structured_data(soup):
    """Extract JSON-LD structured data"""
    structured_data = []

    for script in soup.select('script[type="application/ld+json"]'):
        try:
            data = json.loads(script.string)
            structured_data.append(data)
        except json.JSONDecodeError:
            continue

    return structured_data

# Example: Extract product info from JSON-LD
data = extract_structured_data(soup)
for item in data:
    if item.get('@type') == 'Product':
        product = {
            'name': item.get('name'),
            'price': item.get('offers', {}).get('price'),
            'rating': item.get('aggregateRating', {}).get('ratingValue')
        }
```

### Handling Different Encodings

```python
def fetch_with_encoding(url):
    """Handle pages with non-UTF-8 encoding"""
    response = requests.get(url)

    # Try to detect encoding
    if response.encoding == 'ISO-8859-1':
        # Often mis-detected, try to infer from content
        response.encoding = response.apparent_encoding

    soup = BeautifulSoup(response.content, 'html.parser', from_encoding=response.encoding)
    return soup
```

## Data Cleaning

### Text Normalization

```python
def clean_text(text):
    """Clean and normalize extracted text"""
    if not text:
        return None

    # Remove extra whitespace
    text = ' '.join(text.split())

    # Remove special characters
    text = re.sub(r'[^\w\s\-.,!?]', '', text)

    # Normalize unicode
    text = unicodedata.normalize('NFKC', text)

    return text.strip()
```

### Price Parsing

```python
def parse_price(price_str):
    """Extract numeric price from various formats"""
    if not price_str:
        return None

    # Remove currency symbols and whitespace
    price_str = re.sub(r'[¥$€£,\s]', '', price_str)

    # Extract number
    match = re.search(r'\d+\.?\d*', price_str)
    if match:
        return float(match.group())

    return None

# Examples:
# "¥1,234.56" → 1234.56
# "$99.99" → 99.99
# "价格：123元" → 123.0
```

### Date Parsing

```python
from dateutil import parser as date_parser

def parse_date(date_str):
    """Parse date from various formats"""
    if not date_str:
        return None

    try:
        return date_parser.parse(date_str)
    except:
        # Try manual patterns
        patterns = [
            r'(\d{4})-(\d{2})-(\d{2})',  # 2025-11-13
            r'(\d{2})/(\d{2})/(\d{4})',  # 11/13/2025
            r'(\d{4})年(\d{1,2})月(\d{1,2})日',  # 2025年11月13日
        ]

        for pattern in patterns:
            match = re.search(pattern, date_str)
            if match:
                # Convert to datetime based on pattern
                # ...
                pass

        return None
```

## Scripts

### scripts/batch_scraper.py

Scrape multiple URLs in parallel:

```python
#!/usr/bin/env python3
"""
Batch scrape multiple URLs with concurrency control

Usage:
    python scripts/batch_scraper.py --urls urls.txt --selector ".product" --output results.json

Features:
- Parallel requests (configurable concurrency)
- Progress tracking
- Error handling and retries
- Rate limiting
"""

# See script file for implementation
```

### scripts/selector_tester.py

Test and validate CSS selectors:

```python
#!/usr/bin/env python3
"""
Test CSS selectors against a page

Usage:
    python scripts/selector_tester.py --url "https://example.com" --selector ".product-title"

Output:
- Number of matches
- Sample matched elements
- Text content preview
"""

# See script file for implementation
```

## Best Practices

1. **Respect robots.txt**:
   ```python
   from urllib.robotparser import RobotFileParser

   rp = RobotFileParser()
   rp.set_url('https://example.com/robots.txt')
   rp.read()

   if rp.can_fetch('*', 'https://example.com/products'):
       # OK to scrape
       pass
   ```

2. **Add delays between requests**:
   ```python
   import time

   for url in urls:
       scrape(url)
       time.sleep(2)  # 2 second delay (be polite!)
   ```

3. **Use session for better performance**:
   ```python
   session = requests.Session()
   # Reuses connection for faster subsequent requests
   response1 = session.get(url1)
   response2 = session.get(url2)
   ```

4. **Set proper User-Agent**:
   ```python
   headers = {
       'User-Agent': 'MyBot/1.0 (contact@example.com)'
   }
   response = requests.get(url, headers=headers)
   ```

5. **Handle errors gracefully**:
   ```python
   try:
       response = requests.get(url, timeout=10)
       response.raise_for_status()
   except requests.RequestException as e:
       print(f"Error fetching {url}: {e}")
       return None
   ```

## Limitations

This skill works best for **static HTML content**. If you encounter:

- **Blank page** or **missing content**: Page likely uses JavaScript to render
  - **Solution**: Use `dynamic-scraper` skill

- **"Access Denied" or 403 errors**: Site has bot detection
  - **Solution**: Use `anti-bot-handler` skill

- **Captcha**: Human verification required
  - **Solution**: Use `visual-recognizer` skill for captcha solving

- **Dynamic prices/content**: Content changes without page reload
  - **Solution**: Use `dynamic-scraper` skill with browser automation
```

由于文档非常长，我将继续在下一个文件中完成剩余的 Skills 设计和实现指南。让我先保存当前进度。
