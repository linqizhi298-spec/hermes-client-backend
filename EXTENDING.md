# 扩展指南

本项目是一个可扩展的中转代理，连接前端页面与 Hermes AI 服务和 Mamage 文件服务。每个前端页面对应一个独立的对话接口，拥有独立的 API Key 控制访问。

## 架构概览

```
┌─────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  前端页面    │────▶│  Integration Backend │────▶│  Hermes Server  │
│  (Vue 3)    │     │  (FastAPI 代理)       │     │  (AI 服务)      │
└─────────────┘     └──────────────────────┘     └─────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │  Mamage (文件服务)    │
                    └──────────────────────┘
```

- **前端**：Vue 3 + Vue Router，每个页面是一个独立的对话场景
- **后端**：FastAPI，每个 router 是一个独立的对话代理，通过 API Key 控制访问
- **文件服务**：所有页面共享，无需认证

## 快速开始：新增一个对话端点

以新增"翻译助手"为例，完整流程只需 5 步。

### 后端 3 步

**第 1 步：添加配置**

`.env` 文件添加：
```env
API_KEY_TRANSLATION=my-translation-key
```

`app/config.py` 的 `Settings` 类添加：
```python
api_key_translation: str = ""
```

> 命名规则：环境变量 `API_KEY_XXX`（大写），config 字段 `api_key_xxx`（小写下划线）

**第 2 步：创建 Router**

新建 `app/routers/translation.py`：
```python
from fastapi import APIRouter, Depends
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

from ..config import get_settings
from ..dependencies import require_api_key
from ..hermes_client import hermes_request, hermes_stream

router = APIRouter(
    prefix="/api/translation",
    tags=["translation"],
    dependencies=[Depends(require_api_key("translation"))],
)


class TranslationRequest(BaseModel):
    message: str
    conversation: str = ""
    stream: bool = False


@router.post("/send")
async def send_message(req: TranslationRequest):
    settings = get_settings()
    body = {
        "model": settings.hermes_model,
        "input": req.message,
        "conversation": req.conversation or "translation",
        "stream": req.stream,
    }

    if req.stream:
        return StreamingResponse(hermes_stream(body), media_type="text/event-stream")
    return await hermes_request(body)
```

**第 3 步：注册 Router**

`app/main.py` 添加：
```python
from .routers import translation

app.include_router(translation.router)
```

### 前端 2 步

**第 4 步：注册页面**

`src/pages/registry.js` 添加一条：
```javascript
{
  id: 'translation',
  name: '翻译助手',
  path: '/translation',
  component: () => import('./ChatPage.vue'),  // 复用通用页面
  apiEndpoint: '/api/translation/send',
  apiKeyEnv: 'VITE_API_KEY_TRANSLATION',
  defaultConversation: 'translation',
  greeting: '请输入需要翻译的内容。',
},
```

**第 5 步：配置前端环境变量**

前端 `.env` 添加：
```env
VITE_API_KEY_TRANSLATION=my-translation-key
```

完成。导航栏自动出现"翻译助手"入口，点击进入即可使用。

---

## 自定义页面

如果通用的三栏布局（文件 + 对话 + 预览）不满足需求，可以创建自定义页面组件。

新建 `src/pages/TranslationPage.vue`：
```vue
<script setup>
import { useRoute } from 'vue-router'
import { useChat } from '../composables/useChat.js'
import { useFiles } from '../composables/useFiles.js'
import ChatPanel from '../components/ChatPanel.vue'
import PreviewPanel from '../components/PreviewPanel.vue'

const route = useRoute()
const config = route.meta.pageConfig
const apiBase = (import.meta.env.VITE_FILE_API_BASE || 'http://localhost:8090').replace(/\/$/, '')
const apiKey = import.meta.env[config.apiKeyEnv] || ''

const chat = useChat({ apiBase, apiEndpoint: config.apiEndpoint, apiKey, defaultConversation: config.defaultConversation, greeting: config.greeting })
const fileState = useFiles({ apiBase })
</script>

<template>
  <main class="custom-layout">
    <!-- 自定义布局：只要对话和预览，不要文件面板 -->
    <ChatPanel
      :messages="chat.messages.value"
      :draft="chat.draft.value"
      :sending="chat.sending.value"
      :chat-error="chat.chatError.value"
      @send="chat.sendMessage"
      @update:draft="chat.draft.value = $event"
    />
    <PreviewPanel
      :preview-file="fileState.previewFile.value"
      :preview-data="fileState.previewData.value"
      :preview-loading="fileState.previewLoading.value"
      :preview-url="fileState.previewUrl.value"
      :download-url="fileState.downloadUrl.value"
      @close="fileState.closePreview"
    />
  </main>
</template>
```

然后在 registry.js 中将 `component` 指向自定义组件：
```javascript
component: () => import('./TranslationPage.vue'),
```

---

## API 参考

### hermes_client.py

| 函数 | 说明 |
|------|------|
| `hermes_request(body)` | 同步请求 Hermes，返回 JSON dict。自动处理 404 fallback 到 `/v1/chat/completions` |
| `hermes_stream(body)` | 流式请求 Hermes，返回 AsyncGenerator，逐行 yield SSE 数据 |
| `hermes_headers()` | 返回 Hermes 认证头 `{"Authorization": "Bearer ..."}` |

`body` 参数格式：
```python
{
    "model": "hermes-agent",     # 从 settings.hermes_model 获取
    "input": "用户消息",          # 用户输入
    "conversation": "session-id", # 会话标识
    "stream": True/False,         # 是否流式
}
```

### useChat(config) composable

参数：
| 字段 | 类型 | 说明 |
|------|------|------|
| apiBase | string | 后端地址，如 `http://localhost:8090` |
| apiEndpoint | string | 对话接口路径，如 `/api/chat/send` |
| apiKey | string | API Key，为空则不发送 |
| defaultConversation | string | 默认会话 ID |
| greeting | string | 初始欢迎消息 |

返回值：
| 字段 | 类型 | 说明 |
|------|------|------|
| messages | Ref<Array> | 消息列表 `[{role, content}]` |
| draft | Ref<string> | 输入框内容 |
| sending | Ref<boolean> | 是否正在发送 |
| chatError | Ref<string> | 错误信息 |
| sendMessage | Function | 发送消息 |

### useFiles(config) composable

参数：
| 字段 | 类型 | 说明 |
|------|------|------|
| apiBase | string | 后端地址 |

返回值：
| 字段 | 类型 | 说明 |
|------|------|------|
| files | Ref<Array> | 已上传文件列表 |
| uploadFile | Ref | 待上传文件对象 |
| uploadDirectory | Ref<string> | 上传目录名 |
| uploading | Ref<boolean> | 上传中 |
| fileError | Ref<string> | 错误信息 |
| previewFile | Ref | 当前预览的文件 |
| previewData | Ref | 预览内容数据 |
| previewLoading | Ref<boolean> | 预览加载中 |
| previewUrl | Computed<string> | 预览 URL |
| downloadUrl | Computed<string> | 下载 URL |
| setUploadFile(event) | Function | 设置待上传文件 |
| uploadSelectedFile() | Function | 执行上传 |
| viewFile(file) | Function | 查看文件内容 |
| closePreview() | Function | 关闭预览 |
| downloadFile() | Function | 下载当前预览文件 |

---

## 环境变量

### 后端 (.env)

| 变量 | 说明 | 默认值 |
|------|------|--------|
| PORT | 服务端口 | 8090 |
| CORS_ORIGINS | 允许的跨域来源（逗号分隔） | localhost:5173,5174 |
| HERMES_API_URL | Hermes AI 服务地址 | http://14.204.16.34:4189 |
| HERMES_API_KEY | Hermes Bearer token | hermes-server |
| HERMES_MODEL | 模型名称 | hermes-agent |
| MAMAGE_API_URL | Mamage 文件服务地址 | http://localhost:8080 |
| MAMAGE_API_KEY | Mamage API Key | (空) |
| API_KEY_CHAT | 通用对话接口的 Key | (空=不校验) |
| API_KEY_XXX | 新增接口的 Key | (空=不校验) |

### 前端 (.env)

| 变量 | 说明 | 默认值 |
|------|------|--------|
| VITE_FILE_API_BASE | 后端地址 | http://localhost:8090 |
| VITE_API_KEY_CHAT | 通用对话的 Key | (空) |
| VITE_API_KEY_XXX | 新增页面的 Key | (空) |

---

## 文件接口（所有页面共享）

| 接口 | 方法 | 参数 | 说明 |
|------|------|------|------|
| /api/files/upload | POST | file (multipart), directory (form) | 上传文件 |
| /api/files/content | GET | source, path | 获取文件内容/元信息 |
| /api/files/info | GET | source, path | 获取文件属性 |
| /api/files/preview | GET | source, path | 流式预览（PDF） |
| /api/files/download | GET | source, path | 流式下载 |

`source` 可选值：`upload`（上传文件）、`generate`（生成文件）

---

## 认证机制

- 每个对话接口组有独立的 API Key
- 调用方在请求头携带 `X-API-Key: <key>`
- Key 为空时该接口组不校验（开放访问）
- 文件接口不需要认证

详细说明见 `docs/api-auth-guide.md`。

---

## 目录结构

```
hermes-integration-backend/
├── app/
│   ├── main.py              # FastAPI 入口，注册 router
│   ├── config.py            # 配置（环境变量映射）
│   ├── dependencies.py      # 认证依赖
│   ├── hermes_client.py     # Hermes 代理通用逻辑
│   └── routers/
│       ├── chat.py          # 通用对话（模板）
│       └── files.py         # 文件代理
├── frontend/
│   └── src/
│       ├── main.js          # 入口，安装 router
│       ├── styles.css       # 全局样式
│       ├── App.vue          # Shell（导航 + router-view）
│       ├── router/
│       │   └── index.js     # 路由定义（从 registry 生成）
│       ├── pages/
│       │   ├── registry.js  # 页面注册表（单一配置源）
│       │   └── ChatPage.vue # 通用对话页面模板
│       ├── composables/
│       │   ├── useChat.js   # 对话逻辑
│       │   └── useFiles.js  # 文件操作
│       └── components/
│           ├── AppNav.vue      # 导航栏
│           ├── ChatPanel.vue   # 对话面板
│           ├── FilePanel.vue   # 文件面板
│           └── PreviewPanel.vue # 预览面板
├── docs/
│   └── api-auth-guide.md    # API 认证详细文档
├── .env.example             # 环境变量模板
└── EXTENDING.md             # 本文档
```
