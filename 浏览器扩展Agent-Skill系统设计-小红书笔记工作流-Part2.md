# 浏览器扩展 Agent-Skill 系统设计 Part 2

> 接续 Part 1，详细设计 Skills、浏览器扩展程序、通信协议和完整实现

---

## 4. Skill 系统设计

### 4.1 Skill 架构

基于浏览器扩展的 Skill 系统与基于 Playwright 的最大区别：

**Playwright 方案（旧）**:
```
Skill (Python) → Playwright API → 独立浏览器 → 网页
```

**Extension 方案（新）**:
```
Skill (Python) → WebSocket → Browser Extension → Content Script → 网页
```

### 4.2 核心 Skills 设计

#### Skill 1: xiaohongshu-search-skill

**目标**: 在小红书搜索关键词并展示结果

```yaml
---
name: xiaohongshu-search-skill
description: Search Xiaohongshu notes by keyword through browser extension. Handles search input, result display, and pagination.
license: Apache 2.0
---

# Xiaohongshu Search Skill

## Overview

To search for Xiaohongshu notes, use this skill. Communicates with browser extension to input search keywords and retrieve search results.

## Usage

### Basic Search

```python
from xiaohongshu_extension import ExtensionClient

client = ExtensionClient()

# Send search command
result = await client.send_command({
    'type': 'SEARCH',
    'params': {
        'keyword': 'AI绘画',
        'sort': 'hot',  # hot, latest
        'page': 1
    }
})

# Wait for results
if result['status'] == 'success':
    print(f"Found {result['total']} notes")
    for note in result['notes']:
        print(f"- {note['title']}")
```

## Extension Command Format

**Request**:
```json
{
  "type": "SEARCH",
  "session_id": "uuid",
  "params": {
    "keyword": "AI绘画",
    "sort": "hot",
    "filters": {
      "has_images": true,
      "min_likes": 1000
    }
  }
}
```

**Response**:
```json
{
  "type": "SEARCH_RESULT",
  "session_id": "uuid",
  "status": "success",
  "data": {
    "keyword": "AI绘画",
    "total": 1250,
    "notes": [
      {
        "note_id": "note-1",
        "title": "AI绘画教程",
        "preview_image": "https://...",
        "author": "用户名",
        "likes": 1234
      }
    ],
    "has_more": true,
    "next_page": 2
  }
}
```

## Content Script Implementation

The extension's content script handles search on Xiaohongshu page:

```javascript
// content-script.js

async function handleSearchCommand(command) {
  const { keyword, sort } = command.params;

  // Find search input
  const searchInput = document.querySelector('input[placeholder*="搜索"]');
  if (!searchInput) {
    return { status: 'error', error: 'Search input not found' };
  }

  // Input keyword
  searchInput.value = keyword;
  searchInput.dispatchEvent(new Event('input', { bubbles: true }));

  // Trigger search
  const searchButton = document.querySelector('button.search-btn');
  if (searchButton) {
    searchButton.click();
  } else {
    // Trigger by Enter key
    searchInput.dispatchEvent(
      new KeyboardEvent('keydown', { key: 'Enter', bubbles: true })
    );
  }

  // Wait for results to load
  await waitForSearchResults();

  // Extract results
  const notes = extractSearchResults();

  return {
    status: 'success',
    data: {
      keyword,
      total: getTotalCount(),
      notes,
      has_more: hasMorePages()
    }
  };
}

function extractSearchResults() {
  const noteCards = document.querySelectorAll('.note-item');
  const notes = [];

  noteCards.forEach(card => {
    notes.push({
      note_id: card.dataset.noteId,
      title: card.querySelector('.title')?.textContent?.trim(),
      preview_image: card.querySelector('img')?.src,
      author: card.querySelector('.author')?.textContent?.trim(),
      likes: parseLikeCount(card.querySelector('.like-count')?.textContent)
    });
  });

  return notes;
}

async function waitForSearchResults() {
  return new Promise(resolve => {
    const observer = new MutationObserver((mutations, obs) => {
      const results = document.querySelector('.search-results');
      if (results && results.children.length > 0) {
        obs.disconnect();
        resolve();
      }
    });

    observer.observe(document.body, {
      childList: true,
      subtree: true
    });

    // Timeout after 10 seconds
    setTimeout(() => {
      observer.disconnect();
      resolve();
    }, 10000);
  });
}
```

## Error Handling

**Search Input Not Found**:
```python
if result['error'] == 'Search input not found':
    # Maybe wrong page, navigate to search page first
    await client.send_command({
        'type': 'NAVIGATE',
        'params': {
            'url': 'https://www.xiaohongshu.com/search_result'
        }
    })
    # Retry search
    result = await client.send_command(search_command)
```

**No Results Found**:
```python
if result['total'] == 0:
    print(f"No notes found for keyword: {keyword}")
    # Suggest related keywords
    suggestions = await client.send_command({
        'type': 'GET_SEARCH_SUGGESTIONS',
        'params': {'keyword': keyword}
    })
```
```

#### Skill 2: xiaohongshu-note-collector-skill

**目标**: 点击笔记卡片并采集笔记详情

```yaml
---
name: xiaohongshu-note-collector-skill
description: Click note cards and collect detailed note content (title, text, images, tags, stats) through browser extension.
license: Apache 2.0
---

# Xiaohongshu Note Collector Skill

## Overview

To collect detailed note information, use this skill. Handles clicking note cards, extracting content from detail pages, and aggregating data.

## Collection Workflow

### Step 1: Click Note Card

```python
# Click specific note
result = await client.send_command({
    'type': 'CLICK_NOTE',
    'params': {
        'note_id': 'note-123',
        # Or by index
        'note_index': 0  # First note in search results
    }
})
```

### Step 2: Wait for Detail Page

The extension automatically waits for the detail page to load and extracts content.

### Step 3: Extract Note Details

**Content Script Implementation**:

```javascript
// content-script.js

async function extractNoteDetails() {
  // Wait for note detail page to load
  await waitForElement('.note-detail');

  const noteDetail = {
    note_id: getNoteIdFromUrl(),
    title: extractTitle(),
    content: extractContent(),
    images: extractImages(),
    author: extractAuthor(),
    tags: extractTags(),
    stats: extractStats(),
    url: window.location.href,
    collected_at: new Date().toISOString()
  };

  return noteDetail;
}

function extractTitle() {
  const titleElement = document.querySelector('.note-title, h1.title');
  return titleElement?.textContent?.trim() || '';
}

function extractContent() {
  const contentElement = document.querySelector('.note-content, .desc');
  if (!contentElement) return '';

  // Get text content, preserve line breaks
  let content = contentElement.innerHTML;
  content = content.replace(/<br\s*\/?>/gi, '\n');
  content = content.replace(/<\/p>/gi, '\n');
  content = content.replace(/<[^>]+>/g, '');
  content = content.replace(/&nbsp;/g, ' ');

  return content.trim();
}

function extractImages() {
  const imageElements = document.querySelectorAll('.note-image, .carousel-image img');
  const images = [];

  imageElements.forEach(img => {
    // Get high-resolution image URL
    const src = img.dataset.src || img.src;
    if (src && !src.includes('placeholder')) {
      images.push(src);
    }
  });

  return images;
}

function extractAuthor() {
  const authorElement = document.querySelector('.author-info');
  if (!authorElement) return null;

  return {
    user_id: authorElement.dataset.userId,
    nickname: authorElement.querySelector('.nickname')?.textContent?.trim(),
    avatar: authorElement.querySelector('.avatar img')?.src,
    follower_count: parseCount(authorElement.querySelector('.follower-count')?.textContent)
  };
}

function extractTags() {
  const tagElements = document.querySelectorAll('.tag, .topic');
  return Array.from(tagElements).map(tag => tag.textContent.trim());
}

function extractStats() {
  return {
    likes: parseCount(document.querySelector('.like-count')?.textContent),
    collects: parseCount(document.querySelector('.collect-count')?.textContent),
    comments: parseCount(document.querySelector('.comment-count')?.textContent),
    shares: parseCount(document.querySelector('.share-count')?.textContent)
  };
}

function parseCount(text) {
  if (!text) return 0;
  text = text.trim();

  // Handle "1.2万" format
  if (text.includes('万')) {
    return parseFloat(text.replace('万', '')) * 10000;
  }
  // Handle "1234" format
  return parseInt(text.replace(/,/g, '')) || 0;
}

function getNoteIdFromUrl() {
  const match = window.location.pathname.match(/\/explore\/([a-zA-Z0-9]+)/);
  return match ? match[1] : null;
}
```

### Step 4: Handle Multiple Notes

**Batch Collection**:

```python
async def collect_multiple_notes(note_ids: List[str]) -> List[Dict]:
    """Collect multiple notes sequentially"""

    collected_notes = []

    for note_id in note_ids:
        try:
            # Click note
            result = await client.send_command({
                'type': 'CLICK_NOTE',
                'params': {'note_id': note_id}
            })

            if result['status'] == 'success':
                note_data = result['data']
                collected_notes.append(note_data)
                print(f"✅ Collected: {note_data['title']}")

                # Close note detail (go back to search)
                await client.send_command({
                    'type': 'CLOSE_NOTE_DETAIL'
                })

                # Wait a bit to avoid rate limiting
                await asyncio.sleep(2)

            else:
                print(f"❌ Failed to collect note {note_id}: {result['error']}")

        except Exception as e:
            print(f"❌ Error collecting note {note_id}: {e}")
            continue

    return collected_notes
```

## Data Validation

**Validate Collected Note**:

```python
def validate_collected_note(note: Dict) -> Dict:
    """Validate note data quality"""

    issues = []

    # Check required fields
    if not note.get('title'):
        issues.append('Missing title')
    if not note.get('content'):
        issues.append('Missing content')
    if not note.get('images') or len(note['images']) == 0:
        issues.append('Missing images')

    # Check content quality
    if len(note.get('content', '')) < 50:
        issues.append('Content too short')

    # Check engagement
    if note.get('stats', {}).get('likes', 0) < 100:
        issues.append('Low engagement')

    return {
        'valid': len(issues) == 0,
        'issues': issues,
        'quality_score': calculate_quality_score(note)
    }

def calculate_quality_score(note: Dict) -> float:
    """Calculate note quality score (0-1)"""

    score = 0.0

    # Content length (max 0.3)
    content_length = len(note.get('content', ''))
    score += min(content_length / 500, 0.3)

    # Image count (max 0.2)
    image_count = len(note.get('images', []))
    score += min(image_count / 9, 0.2)

    # Engagement (max 0.5)
    likes = note.get('stats', {}).get('likes', 0)
    score += min(likes / 10000, 0.5)

    return round(score, 2)
```

## Output Format

**Collected Note Example**:

```json
{
  "note_id": "64a1b2c3d4e5f6",
  "title": "AI绘画教程｜10个Midjourney关键词公式",
  "content": "最近好多姐妹问我，Midjourney怎么写关键词才能出好图？...",
  "images": [
    "https://ci.xiaohongshu.com/xxx1.jpg",
    "https://ci.xiaohongshu.com/xxx2.jpg",
    "https://ci.xiaohongshu.com/xxx3.jpg"
  ],
  "author": {
    "user_id": "user-123",
    "nickname": "AI小助手",
    "avatar": "https://...",
    "follower_count": 12500
  },
  "tags": ["AI绘画", "Midjourney", "教程"],
  "stats": {
    "likes": 1234,
    "collects": 567,
    "comments": 89,
    "shares": 45
  },
  "url": "https://www.xiaohongshu.com/explore/64a1b2c3d4e5f6",
  "collected_at": "2025-11-13T10:30:00Z",
  "quality_score": 0.85
}
```
```

#### Skill 3: table-storage-skill

**目标**: 保存采集的笔记到表格/数据库

```yaml
---
name: table-storage-skill
description: Store collected notes to database or spreadsheet. Supports multiple storage backends (PostgreSQL, MySQL, Google Sheets, Excel).
license: Apache 2.0
---

# Table Storage Skill

## Overview

To store collected notes, use this skill. Supports multiple storage backends with automatic schema management.

## Storage Backends

### 1. PostgreSQL/MySQL

```python
import asyncpg

async def store_notes_to_postgres(notes: List[Dict], table_name: str = 'collected_notes'):
    """Store notes to PostgreSQL"""

    conn = await asyncpg.connect(
        host='localhost',
        database='xiaohongshu',
        user='user',
        password='password'
    )

    # Create table if not exists
    await conn.execute(f"""
        CREATE TABLE IF NOT EXISTS {table_name} (
            note_id VARCHAR(64) PRIMARY KEY,
            title TEXT NOT NULL,
            content TEXT NOT NULL,
            images JSONB,
            author JSONB,
            tags JSONB,
            stats JSONB,
            url TEXT,
            collected_at TIMESTAMP,
            quality_score FLOAT
        )
    """)

    # Insert notes
    for note in notes:
        await conn.execute(f"""
            INSERT INTO {table_name}
            (note_id, title, content, images, author, tags, stats, url, collected_at, quality_score)
            VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)
            ON CONFLICT (note_id) DO UPDATE SET
                title = EXCLUDED.title,
                content = EXCLUDED.content,
                images = EXCLUDED.images,
                stats = EXCLUDED.stats
        """,
            note['note_id'],
            note['title'],
            note['content'],
            json.dumps(note['images']),
            json.dumps(note.get('author')),
            json.dumps(note.get('tags')),
            json.dumps(note.get('stats')),
            note['url'],
            note['collected_at'],
            note.get('quality_score')
        )

    await conn.close()

    return {
        'status': 'success',
        'stored_count': len(notes),
        'table': table_name
    }
```

### 2. Google Sheets

```python
from google.oauth2 import service_account
from googleapiclient.discovery import build

async def store_notes_to_sheets(notes: List[Dict], spreadsheet_id: str, sheet_name: str = 'Collected Notes'):
    """Store notes to Google Sheets"""

    # Authenticate
    creds = service_account.Credentials.from_service_account_file(
        'credentials.json',
        scopes=['https://www.googleapis.com/auth/spreadsheets']
    )

    service = build('sheets', 'v4', credentials=creds)
    sheet = service.spreadsheets()

    # Prepare data
    headers = ['笔记ID', '标题', '正文', '作者', '点赞数', '收藏数', '图片数', '标签', 'URL', '采集时间']

    rows = [headers]
    for note in notes:
        rows.append([
            note['note_id'],
            note['title'],
            note['content'][:500] + '...' if len(note['content']) > 500 else note['content'],
            note.get('author', {}).get('nickname', ''),
            note.get('stats', {}).get('likes', 0),
            note.get('stats', {}).get('collects', 0),
            len(note.get('images', [])),
            ', '.join(note.get('tags', [])),
            note['url'],
            note['collected_at']
        ])

    # Write to sheet
    sheet.values().append(
        spreadsheetId=spreadsheet_id,
        range=f'{sheet_name}!A1',
        valueInputOption='RAW',
        body={'values': rows}
    ).execute()

    return {
        'status': 'success',
        'stored_count': len(notes),
        'spreadsheet_url': f'https://docs.google.com/spreadsheets/d/{spreadsheet_id}'
    }
```

### 3. Excel File

```python
import pandas as pd

async def store_notes_to_excel(notes: List[Dict], file_path: str = 'collected_notes.xlsx'):
    """Store notes to Excel file"""

    # Convert to DataFrame
    df_data = []
    for note in notes:
        df_data.append({
            '笔记ID': note['note_id'],
            '标题': note['title'],
            '正文': note['content'][:500] + '...' if len(note['content']) > 500 else note['content'],
            '作者': note.get('author', {}).get('nickname', ''),
            '点赞数': note.get('stats', {}).get('likes', 0),
            '收藏数': note.get('stats', {}).get('collects', 0),
            '评论数': note.get('stats', {}).get('comments', 0),
            '图片数': len(note.get('images', [])),
            '标签': ', '.join(note.get('tags', [])),
            'URL': note['url'],
            '采集时间': note['collected_at'],
            '质量分数': note.get('quality_score', 0)
        })

    df = pd.DataFrame(df_data)

    # Write to Excel
    with pd.ExcelWriter(file_path, engine='openpyxl') as writer:
        df.to_excel(writer, sheet_name='采集笔记', index=False)

        # Auto-adjust column widths
        worksheet = writer.sheets['采集笔记']
        for column in worksheet.columns:
            max_length = 0
            column_letter = column[0].column_letter
            for cell in column:
                try:
                    if len(str(cell.value)) > max_length:
                        max_length = len(str(cell.value))
                except:
                    pass
            adjusted_width = min(max_length + 2, 50)
            worksheet.column_dimensions[column_letter].width = adjusted_width

    return {
        'status': 'success',
        'stored_count': len(notes),
        'file_path': file_path
    }
```

## Usage Example

```python
# After collecting notes
collected_notes = await collect_multiple_notes(note_ids)

# Store to PostgreSQL
await store_notes_to_postgres(collected_notes, table_name='xiaohongshu_notes')

# Or store to Google Sheets
await store_notes_to_sheets(
    collected_notes,
    spreadsheet_id='your-spreadsheet-id',
    sheet_name='AI绘画笔记'
)

# Or store to Excel
await store_notes_to_excel(collected_notes, file_path='ai_painting_notes.xlsx')
```
```

#### Skill 4: content-analysis-skill

**目标**: 拆解笔记标题、正文、图片，生成 Prompt

```yaml
---
name: content-analysis-skill
description: Analyze collected notes to extract patterns and generate prompts for content generation. Uses LLM to understand successful content structures.
license: Apache 2.0
---

# Content Analysis Skill

## Overview

To analyze collected notes and generate content creation prompts, use this skill. Extracts patterns from successful notes and creates detailed prompts for title, content, and image generation.

## Analysis Workflow

### Step 1: Aggregate Note Patterns

```python
async def analyze_note_patterns(notes: List[Dict]) -> Dict:
    """Analyze patterns from collected notes"""

    analysis = {
        'title_patterns': analyze_titles(notes),
        'content_patterns': analyze_content(notes),
        'image_patterns': analyze_images(notes),
        'tag_patterns': analyze_tags(notes),
        'engagement_patterns': analyze_engagement(notes)
    }

    return analysis

def analyze_titles(notes: List[Dict]) -> Dict:
    """Extract title patterns"""

    titles = [note['title'] for note in notes]

    # Length analysis
    title_lengths = [len(title) for title in titles]

    # Structure analysis (using LLM)
    structure_prompt = f"""
    分析以下小红书笔记标题的结构模式：

    {chr(10).join([f"- {title}" for title in titles[:20]])}

    提取以下信息：
    1. 常见标题结构（例如: "XX教程｜YY"）
    2. 常用开头词（例如: "教程"、"分享"、"避雷"）
    3. 数字使用模式（例如: "10个"、"5分钟"）
    4. Emoji 使用模式
    5. 标点符号使用

    返回 JSON 格式。
    """

    structure_analysis = await call_llm(
        model='deepseek-v3.1',
        prompt=structure_prompt
    )

    return {
        'avg_length': sum(title_lengths) / len(title_lengths),
        'length_range': [min(title_lengths), max(title_lengths)],
        'structures': structure_analysis
    }
```

### Step 2: Generate Content Prompts

**Title Generation Prompt**:

```python
async def generate_title_prompt(theme: str, patterns: Dict) -> str:
    """Generate prompt for title generation"""

    title_prompt = f"""
你是一位专业的小红书内容创作者。

主题: {theme}

参考标题模式:
{json.dumps(patterns['title_patterns'], ensure_ascii=False, indent=2)}

优秀标题示例:
{chr(10).join([f"- {note['title']}" for note in top_notes[:10]])}

任务:
基于参考模式，为主题"{theme}"生成一个吸引人的小红书笔记标题。

要求:
1. 长度: {patterns['title_patterns']['avg_length']:.0f} 字符左右
2. 使用数字或痛点吸引注意
3. 包含 1-2 个合适的 emoji
4. 符合小红书用户阅读习惯
5. 原创且不抄袭参考标题

请直接返回标题，不要其他内容。
"""

    return title_prompt
```

**Content Generation Prompt**:

```python
async def generate_content_prompt(title: str, patterns: Dict) -> str:
    """Generate prompt for content generation"""

    content_prompt = f"""
你是一位专业的小红书内容创作者，擅长写轻松、有趣、实用的内容。

标题: {title}

参考内容模式:
{json.dumps(patterns['content_patterns'], ensure_ascii=False, indent=2)}

优秀内容示例:
{chr(10).join([f"---\n{note['content']}\n---" for note in top_notes[:3]])}

任务:
为标题"{title}"撰写小红书笔记正文。

要求:
1. 长度: {patterns['content_patterns']['avg_length']:.0f} 字左右
2. 结构: 开头(引入痛点) → 正文(3-5个要点) → 结尾(互动引导)
3. 语气: 轻松、口语化、像朋友聊天
4. 适当使用 emoji（密度 {patterns['content_patterns']['emoji_density']:.1%}）
5. 包含具体技巧或步骤
6. 避免使用参考笔记的原文

请直接返回正文内容，不要其他说明。
"""

    return content_prompt
```

**Image Generation Prompt**:

```python
async def generate_image_prompts(title: str, content: str, patterns: Dict, count: int = 6) -> List[Dict]:
    """Generate prompts for image generation"""

    image_prompt_generation = f"""
你是一位 AI 绘画专家，擅长编写 Midjourney/DALL-E 图片生成提示词。

笔记标题: {title}
笔记正文: {content}

参考图片模式:
{json.dumps(patterns['image_patterns'], ensure_ascii=False, indent=2)}

任务:
为这篇小红书笔记生成 {count} 张配图的 Midjourney 提示词。

要求:
1. 第1张必须是吸引人的封面图
2. 其余图片要体现笔记内容（教程步骤、效果展示、对比图等）
3. 图片之间要有关联性和故事性
4. 风格统一: {patterns['image_patterns']['style']}
5. 适合小红书 3:4 比例（--ar 3:4）
6. 使用 Midjourney v6 (--v 6)

请返回 JSON 格式：
{{
  "images": [
    {{
      "index": 1,
      "description": "封面图：展示主题",
      "prompt": "detailed Midjourney prompt",
      "aspect_ratio": "3:4"
    }}
  ]
}}
"""

    image_prompts = await call_llm(
        model='deepseek-v3.1',
        prompt=image_prompt_generation,
        temperature=0.7
    )

    return json.loads(image_prompts)
```

### Step 3: Generate Tags Prompt

```python
async def generate_tags_prompt(title: str, content: str, patterns: Dict) -> str:
    """Generate prompt for tag generation"""

    tags_prompt = f"""
根据以下笔记内容，生成适合小红书的标签。

标题: {title}
正文: {content[:200]}...

参考热门标签:
{", ".join(patterns['tag_patterns']['top_tags'][:20])}

要求:
1. 生成 {patterns['tag_patterns']['avg_count']:.0f} 个标签
2. 混合使用热门标签（3-4个）和精准标签（3-4个）
3. 标签要与内容高度相关
4. 避免过于宽泛的标签（如"生活"）

请返回 JSON 数组: ["标签1", "标签2", ...]
"""

    return tags_prompt
```

## Output Format

**Analysis Result**:

```json
{
  "patterns": {
    "title_patterns": {
      "avg_length": 25,
      "length_range": [18, 35],
      "structures": [
        "XX教程｜YY",
        "避雷！XX",
        "N个XX技巧"
      ],
      "common_emojis": ["✨", "🎨", "💡"]
    },
    "content_patterns": {
      "avg_length": 350,
      "structure": "总-分-总",
      "tone": "casual",
      "emoji_density": 0.05
    },
    "image_patterns": {
      "count_range": [6, 9],
      "types": ["tutorial", "comparison", "showcase"],
      "style": "clean_colorful"
    }
  },
  "prompts": {
    "title_prompt": "你是一位专业的小红书内容创作者...",
    "content_prompt": "你是一位专业的小红书内容创作者...",
    "image_prompts": [
      {
        "index": 1,
        "description": "封面图",
        "prompt": "..."
      }
    ],
    "tags_prompt": "根据以下笔记内容，生成适合小红书的标签..."
  }
}
```
```

#### Skill 5: content-generation-skill

**目标**: 根据 Prompt 生成标题、正文、图片、标签

```yaml
---
name: content-generation-skill
description: Generate complete note content (title, text, images, tags) using multiple LLM APIs based on prompts from content-analysis-skill.
license: Apache 2.0
---

# Content Generation Skill

## Overview

To generate complete Xiaohongshu note content, use this skill. Orchestrates multiple LLM API calls to generate title, content, images, and tags.

## Generation Workflow

### Step 1: Generate Title

```python
async def generate_title(title_prompt: str) -> str:
    """Generate note title"""

    title = await call_llm(
        model='deepseek-v3.1',  # 性价比高
        prompt=title_prompt,
        temperature=0.8,  # 提高创意性
        max_tokens=100
    )

    # Clean title
    title = title.strip().strip('"\'')

    return title
```

### Step 2: Generate Content

```python
async def generate_content(content_prompt: str) -> str:
    """Generate note content"""

    content = await call_llm(
        model='claude-sonnet-4.5',  # 长文本生成能力强
        prompt=content_prompt,
        temperature=0.7,
        max_tokens=1000
    )

    # Clean content
    content = content.strip()

    return content
```

### Step 3: Generate Images (Parallel)

```python
async def generate_images(image_prompts: List[Dict]) -> List[str]:
    """Generate images in parallel"""

    async def generate_single_image(prompt_data: Dict) -> str:
        """Generate single image"""

        try:
            # Call image generation API
            image_url = await call_image_generation_api(
                prompt=prompt_data['prompt'],
                model='dall-e-3',
                size='1024x1792',  # 3:4 ratio
                quality='hd'
            )

            return image_url

        except Exception as e:
            print(f"Image generation failed: {e}")
            # Return placeholder or retry
            return None

    # Generate all images in parallel
    tasks = [generate_single_image(img) for img in image_prompts['images']]
    image_urls = await asyncio.gather(*tasks)

    # Filter out failed images
    image_urls = [url for url in image_urls if url]

    return image_urls

async def call_image_generation_api(prompt: str, model: str, size: str, quality: str) -> str:
    """Call image generation API (DALL-E 3 example)"""

    import openai

    client = openai.OpenAI(api_key=os.environ.get('OPENAI_API_KEY'))

    response = client.images.generate(
        model=model,
        prompt=prompt,
        size=size,
        quality=quality,
        n=1
    )

    image_url = response.data[0].url

    # Download and upload to our storage
    final_url = await download_and_upload_image(image_url)

    return final_url
```

### Step 4: Generate Tags

```python
async def generate_tags(tags_prompt: str) -> List[str]:
    """Generate note tags"""

    tags_json = await call_llm(
        model='kimi-k2',  # 快速生成
        prompt=tags_prompt,
        temperature=0.3,  # 降低创意性，更准确
        max_tokens=200
    )

    # Parse JSON
    tags = json.loads(tags_json)

    # Validate and clean
    tags = [tag.strip() for tag in tags if tag.strip()]
    tags = tags[:10]  # 最多 10 个标签

    return tags
```

### Step 5: Assemble Complete Note

```python
async def generate_complete_note(prompts: Dict) -> Dict:
    """Generate complete note content"""

    # Generate title
    title = await generate_title(prompts['title_prompt'])
    print(f"✅ Generated title: {title}")

    # Generate content
    content = await generate_content(prompts['content_prompt'])
    print(f"✅ Generated content ({len(content)} chars)")

    # Generate images (parallel)
    image_urls = await generate_images(prompts['image_prompts'])
    print(f"✅ Generated {len(image_urls)} images")

    # Generate tags
    tags = await generate_tags(prompts['tags_prompt'])
    print(f"✅ Generated {len(tags)} tags")

    # Assemble note
    note = {
        'note_id': f"generated-{uuid.uuid4()}",
        'title': title,
        'content': content,
        'images': image_urls,
        'tags': tags,
        'generated_at': datetime.now().isoformat(),
        'generation_metadata': {
            'models_used': {
                'title': 'deepseek-v3.1',
                'content': 'claude-sonnet-4.5',
                'images': 'dall-e-3',
                'tags': 'kimi-k2'
            },
            'prompt_count': {
                'title': 1,
                'content': 1,
                'images': len(prompts['image_prompts']['images']),
                'tags': 1
            }
        }
    }

    return note
```

## Error Handling

**Image Generation Failed**:
```python
if len(image_urls) < 3:  # Minimum 3 images
    print("⚠️ Not enough images generated, retrying failed ones...")

    failed_indices = [
        i for i, url in enumerate(image_urls)
        if url is None
    ]

    for idx in failed_indices:
        retry_url = await generate_single_image(
            prompts['image_prompts']['images'][idx]
        )
        if retry_url:
            image_urls[idx] = retry_url
```

**Content Quality Check**:
```python
def check_content_quality(note: Dict) -> Dict:
    """Check generated content quality"""

    issues = []

    # Check title
    if len(note['title']) < 10:
        issues.append('Title too short')
    if len(note['title']) > 50:
        issues.append('Title too long')

    # Check content
    if len(note['content']) < 200:
        issues.append('Content too short')

    # Check images
    if len(note['images']) < 3:
        issues.append('Not enough images')

    # Check tags
    if len(note['tags']) < 3:
        issues.append('Not enough tags')

    return {
        'passed': len(issues) == 0,
        'issues': issues
    }
```

## Output Format

**Generated Note**:

```json
{
  "note_id": "generated-uuid-123",
  "title": "AI绘画｜10个Midjourney关键词公式，新手秒出大片✨",
  "content": "最近好多姐妹问我，Midjourney怎么写关键词...",
  "images": [
    "https://storage.example.com/img1.jpg",
    "https://storage.example.com/img2.jpg",
    "https://storage.example.com/img3.jpg",
    "https://storage.example.com/img4.jpg",
    "https://storage.example.com/img5.jpg",
    "https://storage.example.com/img6.jpg"
  ],
  "tags": ["AI绘画", "Midjourney教程", "绘画技巧", "关键词模板"],
  "generated_at": "2025-11-13T10:35:00Z",
  "generation_metadata": {
    "models_used": {
      "title": "deepseek-v3.1",
      "content": "claude-sonnet-4.5",
      "images": "dall-e-3",
      "tags": "kimi-k2"
    },
    "total_cost_usd": 0.28,
    "generation_time_seconds": 45
  }
}
```
```

---

由于文档太长，让我继续在另一个文件中完成浏览器扩展程序设计和通信协议部分。

