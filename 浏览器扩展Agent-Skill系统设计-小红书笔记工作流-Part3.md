# 浏览器扩展 Agent-Skill 系统设计 Part 3

> 发布 Skill、浏览器扩展程序详细设计、通信协议、完整实现示例

---

## 4.3 Publishing Skill (继续)

#### Skill 6: xiaohongshu-publishing-skill

**目标**: 通过浏览器扩展程序发布笔记到小红书

```yaml
---
name: xiaohongshu-publishing-skill
description: Publish generated notes to Xiaohongshu through browser extension. Handles navigation to publish page, form filling, image upload, and submission.
license: Apache 2.0
---

# Xiaohongshu Publishing Skill

## Overview

To publish notes to Xiaohongshu, use this skill. Automates the entire publishing workflow through browser extension.

## Publishing Workflow

### Step 1: Navigate to Publish Page

```python
async def navigate_to_publish_page() -> Dict:
    """Navigate to Xiaohongshu publish page"""

    result = await client.send_command({
        'type': 'NAVIGATE_TO_PUBLISH',
        'params': {
            'url': 'https://creator.xiaohongshu.com/publish/publish'
        }
    })

    return result
```

**Extension Implementation**:

```javascript
// background.js

async function handleNavigateToPublish(command) {
  // Open or focus publish page
  const tabs = await chrome.tabs.query({
    url: 'https://creator.xiaohongshu.com/publish/*'
  });

  let publishTab;
  if (tabs.length > 0) {
    // Already has publish page open, focus it
    publishTab = tabs[0];
    await chrome.tabs.update(publishTab.id, { active: true });
  } else {
    // Open new publish page
    publishTab = await chrome.tabs.create({
      url: command.params.url
    });
  }

  // Wait for page to load
  await waitForTabLoad(publishTab.id);

  return {
    status: 'success',
    tab_id: publishTab.id
  };
}

function waitForTabLoad(tabId) {
  return new Promise(resolve => {
    chrome.tabs.onUpdated.addListener(function listener(updatedTabId, changeInfo) {
      if (updatedTabId === tabId && changeInfo.status === 'complete') {
        chrome.tabs.onUpdated.removeListener(listener);
        resolve();
      }
    });
  });
}
```

### Step 2: Upload Images

```python
async def upload_images(image_urls: List[str]) -> Dict:
    """Upload images to publish form"""

    result = await client.send_command({
        'type': 'UPLOAD_IMAGES',
        'params': {
            'image_urls': image_urls
        }
    })

    return result
```

**Extension Implementation**:

```javascript
// content-script.js (on publish page)

async function handleUploadImages(command) {
  const { image_urls } = command.params;

  // Find upload area
  const uploadArea = document.querySelector('.upload-wrapper, [class*="upload"]');
  if (!uploadArea) {
    return { status: 'error', error: 'Upload area not found' };
  }

  const uploadedImages = [];
  const failedImages = [];

  for (let i = 0; i < image_urls.length; i++) {
    try {
      // Send progress update
      sendProgressUpdate({
        step: 'uploading_images',
        progress: { current: i + 1, total: image_urls.length }
      });

      // Download image as blob
      const blob = await fetch Image(image_urls[i]);

      // Create File object
      const file = new File([blob], `image-${i}.jpg`, { type: 'image/jpeg' });

      // Upload image
      const uploadResult = await uploadImageToXiaohongshu(file);

      if (uploadResult.success) {
        uploadedImages.push({
          index: i,
          url: image_urls[i],
          uploaded_url: uploadResult.uploaded_url
        });
      } else {
        failedImages.push({
          index: i,
          url: image_urls[i],
          error: uploadResult.error
        });
      }

    } catch (error) {
      failedImages.push({
        index: i,
        url: image_urls[i],
        error: error.message
      });
    }
  }

  return {
    status: failedImages.length === 0 ? 'success' : 'partial_success',
    uploaded: uploadedImages,
    failed: failedImages
  };
}

async function fetchImage(url) {
  const response = await fetch(url);
  return await response.blob();
}

async function uploadImageToXiaohongshu(file) {
  // Find file input
  const fileInput = document.querySelector('input[type="file"][accept*="image"]');
  if (!fileInput) {
    return { success: false, error: 'File input not found' };
  }

  // Create DataTransfer and set file
  const dataTransfer = new DataTransfer();
  dataTransfer.items.add(file);
  fileInput.files = dataTransfer.files;

  // Trigger change event
  fileInput.dispatchEvent(new Event('change', { bubbles: true }));

  // Wait for upload to complete
  const uploadedUrl = await waitForImageUpload();

  return {
    success: true,
    uploaded_url: uploadedUrl
  };
}

function waitForImageUpload() {
  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => reject('Upload timeout'), 30000);

    const observer = new MutationObserver((mutations, obs) => {
      // Check if image appears in preview area
      const preview = document.querySelector('.image-preview img');
      if (preview && preview.src) {
        clearTimeout(timeout);
        obs.disconnect();
        resolve(preview.src);
      }
    });

    observer.observe(document.body, {
      childList: true,
      subtree: true
    });
  });
}
```

### Step 3: Fill Title and Content

```python
async def fill_title_and_content(title: str, content: str) -> Dict:
    """Fill title and content fields"""

    result = await client.send_command({
        'type': 'FILL_CONTENT',
        'params': {
            'title': title,
            'content': content
        }
    })

    return result
```

**Extension Implementation**:

```javascript
// content-script.js

async function handleFillContent(command) {
  const { title, content } = command.params;

  // Fill title
  const titleInput = document.querySelector('input[placeholder*="标题"], [class*="title"] input');
  if (titleInput) {
    // Clear existing content
    titleInput.value = '';
    titleInput.focus();

    // Simulate typing (more natural)
    await simulateTyping(titleInput, title);

    // Trigger input event
    titleInput.dispatchEvent(new Event('input', { bubbles: true }));
    titleInput.dispatchEvent(new Event('change', { bubbles: true }));
  } else {
    return { status: 'error', error: 'Title input not found' };
  }

  // Fill content
  const contentArea = document.querySelector('textarea, [contenteditable="true"]');
  if (contentArea) {
    if (contentArea.tagName === 'TEXTAREA') {
      contentArea.value = content;
      contentArea.dispatchEvent(new Event('input', { bubbles: true }));
    } else {
      // contenteditable div
      contentArea.textContent = content;
      contentArea.dispatchEvent(new Event('input', { bubbles: true }));
    }
  } else {
    return { status: 'error', error: 'Content area not found' };
  }

  return { status: 'success' };
}

async function simulateTyping(element, text, delay = 50) {
  """Simulate natural typing"""
  for (const char of text) {
    element.value += char;
    element.dispatchEvent(new Event('input', { bubbles: true }));
    await sleep(delay);
  }
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

### Step 4: Add Tags

```python
async def add_tags(tags: List[str]) -> Dict:
    """Add tags to note"""

    result = await client.send_command({
        'type': 'ADD_TAGS',
        'params': {
            'tags': tags
        }
    })

    return result
```

**Extension Implementation**:

```javascript
// content-script.js

async function handleAddTags(command) {
  const { tags } = command.params;

  // Find tag input
  const tagInput = document.querySelector('input[placeholder*="标签"], [class*="tag"] input');
  if (!tagInput) {
    return { status: 'error', error: 'Tag input not found' };
  }

  const addedTags = [];

  for (const tag of tags) {
    try {
      // Input tag
      tagInput.value = tag;
      tagInput.focus();
      tagInput.dispatchEvent(new Event('input', { bubbles: true }));

      // Wait a bit
      await sleep(300);

      // Press Enter to confirm tag
      tagInput.dispatchEvent(
        new KeyboardEvent('keydown', {
          key: 'Enter',
          keyCode: 13,
          bubbles: true
        })
      );

      // Check if tag was added
      await sleep(500);
      const tagElements = document.querySelectorAll('.tag-item, [class*="tag"]');
      const lastTag = tagElements[tagElements.length - 1];

      if (lastTag && lastTag.textContent.includes(tag)) {
        addedTags.push(tag);
      }

    } catch (error) {
      console.error(`Failed to add tag: ${tag}`, error);
    }
  }

  return {
    status: 'success',
    added_tags: addedTags,
    failed_count: tags.length - addedTags.length
  };
}
```

### Step 5: Set Cover Image

```python
async def set_cover_image(cover_index: int = 0) -> Dict:
    """Set cover image"""

    result = await client.send_command({
        'type': 'SET_COVER',
        'params': {
            'cover_index': cover_index
        }
    })

    return result
```

**Extension Implementation**:

```javascript
// content-script.js

async function handleSetCover(command) {
  const { cover_index } = command.params;

  // Find image previews
  const imagePreviews = document.querySelectorAll('.image-preview-item, [class*="image"]');

  if (cover_index >= imagePreviews.length) {
    return { status: 'error', error: 'Invalid cover index' };
  }

  const coverImage = imagePreviews[cover_index];

  // Click on image to select it
  coverImage.click();

  // Find "Set as Cover" button
  const setCoverButton = document.querySelector('button:contains("设为封面"), [class*="cover-button"]');
  if (setCoverButton) {
    setCoverButton.click();
  }

  return { status: 'success' };
}
```

### Step 6: Publish

```python
async def publish_note() -> Dict:
    """Click publish button"""

    result = await client.send_command({
        'type': 'PUBLISH',
        'params': {}
    })

    return result
```

**Extension Implementation**:

```javascript
// content-script.js

async function handlePublish(command) {
  // Find publish button
  const publishButton = document.querySelector(
    'button:contains("发布"), button[class*="publish"], button[class*="submit"]'
  );

  if (!publishButton) {
    return { status: 'error', error: 'Publish button not found' };
  }

  // Check if button is disabled
  if (publishButton.disabled || publishButton.classList.contains('disabled')) {
    return { status: 'error', error: 'Publish button is disabled' };
  }

  // Click publish
  publishButton.click();

  // Wait for publish to complete
  const publishResult = await waitForPublishComplete();

  return publishResult;
}

function waitForPublishComplete() {
  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => {
      reject({ status: 'error', error: 'Publish timeout' });
    }, 30000);

    // Watch for success indicators
    const observer = new MutationObserver((mutations, obs) => {
      // Check for success message
      const successMsg = document.querySelector('[class*="success"], .toast-success');
      if (successMsg) {
        clearTimeout(timeout);
        obs.disconnect();

        // Extract published note URL
        const noteUrl = extractPublishedNoteUrl();

        resolve({
          status: 'success',
          note_url: noteUrl,
          published_at: new Date().toISOString()
        });
      }

      // Check for error message
      const errorMsg = document.querySelector('[class*="error"], .toast-error');
      if (errorMsg) {
        clearTimeout(timeout);
        obs.disconnect();
        resolve({
          status: 'error',
          error: errorMsg.textContent.trim()
        });
      }
    });

    observer.observe(document.body, {
      childList: true,
      subtree: true
    });
  });
}

function extractPublishedNoteUrl() {
  // Try to find note URL in success message or redirect
  const urlElement = document.querySelector('a[href*="/explore/"]');
  if (urlElement) {
    return urlElement.href;
  }

  // Or construct from note ID
  const noteIdMatch = window.location.search.match(/note_id=([a-zA-Z0-9]+)/);
  if (noteIdMatch) {
    return `https://www.xiaohongshu.com/explore/${noteIdMatch[1]}`;
  }

  return null;
}
```

### Complete Publishing Flow

```python
async def publish_complete_note(note: Dict) -> Dict:
    """Complete publishing workflow"""

    try:
        # Step 1: Navigate to publish page
        print("📝 Opening publish page...")
        await navigate_to_publish_page()
        await asyncio.sleep(2)

        # Step 2: Upload images
        print(f"📸 Uploading {len(note['images'])} images...")
        upload_result = await upload_images(note['images'])

        if upload_result['status'] != 'success':
            if len(upload_result.get('failed', [])) > 0:
                print(f"⚠️  {len(upload_result['failed'])} images failed to upload")
                # Could retry here

        # Step 3: Fill title and content
        print("✍️  Filling title and content...")
        await fill_title_and_content(note['title'], note['content'])

        # Step 4: Add tags
        print(f"🏷️  Adding {len(note['tags'])} tags...")
        await add_tags(note['tags'])

        # Step 5: Set cover image
        print("🖼️  Setting cover image...")
        await set_cover_image(cover_index=0)

        # Step 6: Publish
        print("🚀 Publishing...")
        publish_result = await publish_note()

        if publish_result['status'] == 'success':
            print(f"✅ Published successfully!")
            print(f"📱 Note URL: {publish_result['note_url']}")

            return {
                'status': 'success',
                'note_id': note['note_id'],
                'note_url': publish_result['note_url'],
                'published_at': publish_result['published_at']
            }
        else:
            return {
                'status': 'failed',
                'error': publish_result.get('error', 'Unknown error')
            }

    except Exception as e:
        return {
            'status': 'failed',
            'error': str(e)
        }
```
```

---

## 5. 浏览器扩展程序设计

### 5.1 扩展程序架构

**Manifest V3 结构**:

```
xiaohongshu-extension/
├── manifest.json                    # 扩展配置
├── background/
│   └── service-worker.js           # 后台服务
├── content/
│   ├── content-script.js           # 页面注入脚本
│   └── content-style.css           # 样式
├── popup/
│   ├── popup.html                  # 弹出页面
│   ├── popup.js                    # 弹出逻辑
│   └── popup.css                   # 样式
├── options/
│   ├── options.html                # 设置页面
│   └── options.js                  # 设置逻辑
├── lib/
│   ├── websocket-client.js         # WebSocket 客户端
│   └── message-handler.js          # 消息处理
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

### 5.2 manifest.json 配置

```json
{
  "manifest_version": 3,
  "name": "Xiaohongshu Agent Extension",
  "version": "1.0.0",
  "description": "浏览器扩展，支持小红书笔记采集、生成和发布的 Agent 自动化",

  "permissions": [
    "activeTab",
    "tabs",
    "storage",
    "webRequest"
  ],

  "host_permissions": [
    "https://www.xiaohongshu.com/*",
    "https://creator.xiaohongshu.com/*",
    "https://*.xiaohongshu.com/*"
  ],

  "background": {
    "service_worker": "background/service-worker.js",
    "type": "module"
  },

  "content_scripts": [
    {
      "matches": [
        "https://www.xiaohongshu.com/*",
        "https://creator.xiaohongshu.com/*"
      ],
      "js": ["content/content-script.js"],
      "css": ["content/content-style.css"],
      "run_at": "document_end"
    }
  ],

  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },

  "options_page": "options/options.html",

  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  },

  "web_accessible_resources": [
    {
      "resources": ["lib/*.js"],
      "matches": ["https://*.xiaohongshu.com/*"]
    }
  ]
}
```

### 5.3 Background Service Worker

**功能**:
- 与 Agent 后端建立 WebSocket 连接
- 接收来自 Agent 的命令
- 转发命令到 Content Script
- 管理扩展状态

```javascript
// background/service-worker.js

import WebSocketClient from '../lib/websocket-client.js';
import MessageHandler from '../lib/message-handler.js';

class BackgroundService {
  constructor() {
    this.wsClient = null;
    this.messageHandler = new MessageHandler();
    this.connectionStatus = 'disconnected';
    this.activeSessions = new Map();

    this.init();
  }

  async init() {
    // Load saved settings
    const settings = await chrome.storage.sync.get(['agentServerUrl', 'apiKey']);

    if (settings.agentServerUrl) {
      this.connectToAgentServer(settings.agentServerUrl, settings.apiKey);
    }

    // Listen for messages from Content Scripts
    chrome.runtime.onMessage.addListener(this.handleContentScriptMessage.bind(this));

    // Listen for tab updates
    chrome.tabs.onUpdated.addListener(this.handleTabUpdated.bind(this));

    console.log('Background service initialized');
  }

  connectToAgentServer(serverUrl, apiKey) {
    this.wsClient = new WebSocketClient(serverUrl, apiKey);

    this.wsClient.on('connected', () => {
      console.log('Connected to Agent server');
      this.connectionStatus = 'connected';
      this.broadcastConnectionStatus();
    });

    this.wsClient.on('disconnected', () => {
      console.log('Disconnected from Agent server');
      this.connectionStatus = 'disconnected';
      this.broadcastConnectionStatus();
    });

    this.wsClient.on('message', this.handleAgentCommand.bind(this));

    this.wsClient.connect();
  }

  async handleAgentCommand(command) {
    console.log('Received command from Agent:', command);

    const { type, session_id, params } = command;

    // Store session
    this.activeSessions.set(session_id, {
      type,
      started_at: Date.now(),
      status: 'running'
    });

    // Route command based on type
    switch (type) {
      case 'SEARCH':
        return await this.handleSearchCommand(session_id, params);

      case 'CLICK_NOTE':
        return await this.handleClickNoteCommand(session_id, params);

      case 'NAVIGATE_TO_PUBLISH':
        return await this.handleNavigateToPublishCommand(session_id, params);

      case 'UPLOAD_IMAGES':
        return await this.handleUploadImagesCommand(session_id, params);

      case 'FILL_CONTENT':
        return await this.handleFillContentCommand(session_id, params);

      case 'ADD_TAGS':
        return await this.handleAddTagsCommand(session_id, params);

      case 'PUBLISH':
        return await this.handlePublishCommand(session_id, params);

      default:
        console.error('Unknown command type:', type);
        return { status: 'error', error: 'Unknown command type' };
    }
  }

  async handleSearchCommand(sessionId, params) {
    // Find or create Xiaohongshu tab
    const tab = await this.getOrCreateXiaohongshuTab();

    // Send command to Content Script
    const result = await chrome.tabs.sendMessage(tab.id, {
      type: 'SEARCH',
      session_id: sessionId,
      params
    });

    // Send result back to Agent
    this.wsClient.send({
      type: 'SEARCH_RESULT',
      session_id: sessionId,
      ...result
    });

    return result;
  }

  async getOrCreateXiaohongshuTab() {
    // Check if Xiaohongshu tab is already open
    const tabs = await chrome.tabs.query({
      url: 'https://www.xiaohongshu.com/*'
    });

    if (tabs.length > 0) {
      // Focus existing tab
      await chrome.tabs.update(tabs[0].id, { active: true });
      return tabs[0];
    } else {
      // Create new tab
      return await chrome.tabs.create({
        url: 'https://www.xiaohongshu.com'
      });
    }
  }

  handleContentScriptMessage(message, sender, sendResponse) {
    console.log('Message from Content Script:', message);

    // Forward progress updates to Agent
    if (message.type === 'PROGRESS_UPDATE') {
      this.wsClient.send(message);
    }

    // Handle other messages
    // ...

    return true; // Keep message channel open for async response
  }

  handleTabUpdated(tabId, changeInfo, tab) {
    // Notify when tab finishes loading
    if (changeInfo.status === 'complete') {
      console.log('Tab loaded:', tab.url);
    }
  }

  broadcastConnectionStatus() {
    // Notify popup and content scripts about connection status
    chrome.runtime.sendMessage({
      type: 'CONNECTION_STATUS',
      status: this.connectionStatus
    });
  }
}

// Initialize background service
const backgroundService = new BackgroundService();
```

### 5.4 WebSocket Client

```javascript
// lib/websocket-client.js

export default class WebSocketClient {
  constructor(serverUrl, apiKey) {
    this.serverUrl = serverUrl;
    this.apiKey = apiKey;
    this.ws = null;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 5;
    this.reconnectDelay = 2000;
    this.listeners = {
      connected: [],
      disconnected: [],
      message: [],
      error: []
    };
  }

  connect() {
    try {
      this.ws = new WebSocket(this.serverUrl);

      this.ws.onopen = () => {
        console.log('WebSocket connected');
        this.reconnectAttempts = 0;

        // Send authentication
        this.send({
          type: 'AUTH',
          api_key: this.apiKey,
          extension_version: chrome.runtime.getManifest().version
        });

        this.emit('connected');
      };

      this.ws.onmessage = (event) => {
        try {
          const message = JSON.parse(event.data);
          this.emit('message', message);
        } catch (error) {
          console.error('Failed to parse message:', error);
        }
      };

      this.ws.onerror = (error) => {
        console.error('WebSocket error:', error);
        this.emit('error', error);
      };

      this.ws.onclose = () => {
        console.log('WebSocket closed');
        this.emit('disconnected');

        // Attempt to reconnect
        if (this.reconnectAttempts < this.maxReconnectAttempts) {
          this.reconnectAttempts++;
          console.log(`Reconnecting in ${this.reconnectDelay}ms (attempt ${this.reconnectAttempts})...`);

          setTimeout(() => {
            this.connect();
          }, this.reconnectDelay);

          // Exponential backoff
          this.reconnectDelay = Math.min(this.reconnectDelay * 2, 30000);
        }
      };

    } catch (error) {
      console.error('Failed to connect:', error);
      this.emit('error', error);
    }
  }

  send(message) {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(message));
    } else {
      console.error('WebSocket not connected');
    }
  }

  disconnect() {
    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
  }

  on(event, callback) {
    if (this.listeners[event]) {
      this.listeners[event].push(callback);
    }
  }

  emit(event, data) {
    if (this.listeners[event]) {
      this.listeners[event].forEach(callback => callback(data));
    }
  }
}
```

### 5.5 Content Script

**功能**:
- 注入到小红书页面
- 接收 Background 发来的命令
- 操作页面 DOM
- 提取页面数据

```javascript
// content/content-script.js

class XiaohongshuContentScript {
  constructor() {
    this.sessionId = null;
    this.init();
  }

  init() {
    console.log('Xiaohongshu Content Script loaded');

    // Listen for messages from Background
    chrome.runtime.onMessage.addListener(this.handleMessage.bind(this));

    // Inject helper functions
    this.injectHelpers();
  }

  async handleMessage(message, sender, sendResponse) {
    console.log('Received message:', message);

    const { type, session_id, params } = message;
    this.sessionId = session_id;

    try {
      let result;

      switch (type) {
        case 'SEARCH':
          result = await this.handleSearch(params);
          break;

        case 'CLICK_NOTE':
          result = await this.handleClickNote(params);
          break;

        case 'UPLOAD_IMAGES':
          result = await this.handleUploadImages(params);
          break;

        case 'FILL_CONTENT':
          result = await this.handleFillContent(params);
          break;

        case 'ADD_TAGS':
          result = await this.handleAddTags(params);
          break;

        case 'PUBLISH':
          result = await this.handlePublish(params);
          break;

        default:
          result = { status: 'error', error: 'Unknown command' };
      }

      sendResponse(result);

    } catch (error) {
      console.error('Error handling message:', error);
      sendResponse({
        status: 'error',
        error: error.message
      });
    }

    return true; // Keep message channel open
  }

  async handleSearch(params) {
    const { keyword, sort } = params;

    // Find search input
    const searchInput = document.querySelector('input[placeholder*="搜索"]');
    if (!searchInput) {
      return { status: 'error', error: 'Search input not found' };
    }

    // Input keyword
    searchInput.value = keyword;
    searchInput.dispatchEvent(new Event('input', { bubbles: true }));

    // Wait a bit
    await this.sleep(500);

    // Trigger search
    const searchButton = document.querySelector('button.search-btn');
    if (searchButton) {
      searchButton.click();
    } else {
      searchInput.dispatchEvent(
        new KeyboardEvent('keydown', { key: 'Enter', bubbles: true })
      );
    }

    // Wait for results
    await this.waitForElement('.search-results', 10000);

    // Extract results
    const notes = this.extractSearchResults();

    return {
      status: 'success',
      data: {
        keyword,
        total: this.getTotalCount(),
        notes,
        has_more: this.hasMorePages()
      }
    };
  }

  extractSearchResults() {
    const noteCards = document.querySelectorAll('.note-item, [class*="note-card"]');
    const notes = [];

    noteCards.forEach(card => {
      notes.push({
        note_id: card.dataset.noteId || this.extractNoteIdFromCard(card),
        title: card.querySelector('.title, .note-title')?.textContent?.trim() || '',
        preview_image: card.querySelector('img')?.src || '',
        author: card.querySelector('.author, .username')?.textContent?.trim() || '',
        likes: this.parseLikeCount(card.querySelector('.like-count, [class*="like"]')?.textContent)
      });
    });

    return notes;
  }

  async handleClickNote(params) {
    const { note_id, note_index } = params;

    let noteCard;

    if (note_id) {
      // Find by note ID
      noteCard = document.querySelector(`[data-note-id="${note_id}"]`);
    } else if (note_index !== undefined) {
      // Find by index
      const allCards = document.querySelectorAll('.note-item, [class*="note-card"]');
      noteCard = allCards[note_index];
    }

    if (!noteCard) {
      return { status: 'error', error: 'Note card not found' };
    }

    // Click note card
    noteCard.click();

    // Wait for note detail page
    await this.waitForElement('.note-detail', 10000);

    // Extract note details
    const noteDetails = await this.extractNoteDetails();

    return {
      status: 'success',
      data: noteDetails
    };
  }

  async extractNoteDetails() {
    await this.waitForElement('.note-content', 5000);

    return {
      note_id: this.getNoteIdFromUrl(),
      title: this.extractTitle(),
      content: this.extractContent(),
      images: this.extractImages(),
      author: this.extractAuthor(),
      tags: this.extractTags(),
      stats: this.extractStats(),
      url: window.location.href,
      collected_at: new Date().toISOString()
    };
  }

  // Helper methods
  waitForElement(selector, timeout = 10000) {
    return new Promise((resolve, reject) => {
      const element = document.querySelector(selector);
      if (element) {
        resolve(element);
        return;
      }

      const observer = new MutationObserver((mutations, obs) => {
        const element = document.querySelector(selector);
        if (element) {
          obs.disconnect();
          clearTimeout(timeoutId);
          resolve(element);
        }
      });

      observer.observe(document.body, {
        childList: true,
        subtree: true
      });

      const timeoutId = setTimeout(() => {
        observer.disconnect();
        reject(new Error(`Timeout waiting for ${selector}`));
      }, timeout);
    });
  }

  sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  sendProgressUpdate(update) {
    chrome.runtime.sendMessage({
      type: 'PROGRESS_UPDATE',
      session_id: this.sessionId,
      ...update
    });
  }

  injectHelpers() {
    // Inject helper functions into page context if needed
  }
}

// Initialize content script
const contentScript = new XiaohongshuContentScript();
```

---

由于内容太长，让我创建最后一部分，包含完整的端到端实现示例。

