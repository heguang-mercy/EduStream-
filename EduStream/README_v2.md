# EduShorts AI

![Version](https://img.shields.io/badge/version-v2.2-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Stack](https://img.shields.io/badge/stack-Vue3%20%7C%20Node.js%20%7C%20Express%20%7C%20FFmpeg-orange)

> 面向教学场景的 AI 备课与短视频生成工作站。输入一个主题，即可生成教案、PPT 大纲，并在后台异步渲染讲解视频。

---

## 项目简介

EduShorts AI 旨在把“备课、课件整理、口播脚本生成、短视频渲染”串成一条完整工作流。

当前版本的核心特征是：

- 前端输入主题后调用 `POST /api/generate`
- 后端先请求 DeepSeek 生成教案、PPT 和分镜脚本
- 接口返回结构化内容与 `taskId`
- 视频渲染在后台异步执行
- 前端通过 `GET /api/videos` 轮询视频状态
- 视频完成后通过 `/videos/*.mp4` 直接访问与下载

这版实现已经从“同步生成整段视频再返回”改成了“内容先返回，视频后台渲染”的模式，明显降低了前端等待压力。

---

## 当前功能

### 1. AI 结构化备课
输入一个教学主题后，系统会生成：

- Markdown 教案
- PPT 大纲数组
- 视频分镜脚本 `video_bundle.scenes`

后端会对大模型输出做兼容解析，降低字段波动带来的失败概率。

### 2. 后台异步视频渲染
接口返回后，服务端继续执行：

- TTS 语音生成
- 分镜图片获取
- FFmpeg 分段视频渲染
- 音视频合并
- 生成完成标记文件

### 3. 视频轮询与下载
前端会根据 `taskId` 轮询 `/api/videos`，当对应视频状态变为 `ready` 后，页面自动展示播放器，并支持下载生成结果。

### 4. 素材获取兜底
系统优先根据分镜关键词访问 Pexels 获取配图；如果图片下载失败，会自动生成黑色占位图，避免渲染链路中断。

### 5. 统一协议与容错处理
后端当前兼容以下视频字段来源：

- `video_bundle`
- `video_script`
- `video`
- `scenes`

PPT 数据也兼容多种字段结构，便于适配不同模型输出。

---

## 技术栈

### Frontend
- Vue 3
- Vite
- Axios

### Backend
- Node.js
- Express
- UUID
- Axios

### Media / AI
- DeepSeek Chat API
- FFmpeg
- TTS Microservice
- Pexels API

### Deployment
- Docker
- Docker Compose
- Nginx

---

## 当前架构

```text
Browser
  -> Nginx :8899
    -> /            -> edu-shorts-front/dist
    -> /api/*       -> trendscraper:3000
    -> /videos/*    -> host videos directory

trendscraper
  -> DeepSeek API
  -> tts-service:5050
  -> FFmpeg
  -> /app/videos
```

---

## 目录结构

```text
edu-shorts-generator/
├── edu-shorts-front/          # 前端项目（Vue 3 + Vite）
│   ├── src/views/
│   │   ├── Workspace.vue      # 当前备课工作站页面
│   │   ├── Dashboard.vue      # 仪表盘页面（偏管理台草稿态）
│   │   ├── Create.vue         # 创建页（趋势/自定义工作流草稿态）
│   │   └── History.vue        # 历史页（展示层为主）
│   └── dist/                  # Nginx 实际挂载的静态产物
├── trendscraper/
│   └── src/index.js           # 后端主入口
├── tts_service/               # TTS 微服务
├── videos/                    # 视频输出目录
├── nginx.conf                 # Nginx 反向代理配置
├── docker-compose.yml         # 容器编排
└── .env                       # 环境变量（不要提交真实密钥）
```

---

## 核心接口（v2.2 任务制）

### 1. 创建视频生成任务

**接口路径**：`POST /api/generate`

**功能描述**：创建新的视频生成任务，立即返回结构化内容和任务 ID，视频在后台异步渲染。

**请求示例**：

```bash
curl -X POST http://localhost:3000/api/generate \
  -H "Content-Type: application/json" \
  -d '{"topic": "光合作用"}'
```

**成功响应**：

```json
{
  "success": true,
  "taskId": "2f84982e-a3fd-4478-a1dd-a1829e454e6d",
  "topic": "光合作用",
  "message": "任务创建成功，已转入后台渲染"
}
```

**说明**：
- 接口会等待 DeepSeek 返回结构化内容
- 视频不会在这个接口同步完成
- 渲染任务由后端在响应后继续执行
- lesson_plan、ppt_data、video_bundle 已保存到任务存储中

---

### 2. 查询任务状态

**接口路径**：`GET /api/tasks/:taskId`

**功能描述**：查询指定任务的当前状态和进度。

**请求示例**：

```bash
curl http://localhost:3000/api/tasks/2f84982e-a3fd-4478-a1dd-a1829e454e6d
```

**成功响应**：

```json
{
  "success": true,
  "task": {
    "taskId": "2f84982e-a3fd-4478-a1dd-a1829e454e6d",
    "topic": "光合作用",
    "status": "processing",      // pending | processing | completed | failed
    "progress": 45,              // 0-100
    "stage": "rendering_scene",  // generating_audio | rendering_scene | merging | finalizing
    "currentScene": 5,           // 当前分镜编号
    "totalScenes": 10,           // 总分镜数
    "error": null,               // 错误信息（失败时）
    "videoUrl": null,            // 视频 URL（完成时）
    "createdAt": "2026-03-18T09:30:00.000Z",
    "updatedAt": "2026-03-18T09:32:15.000Z",
    "completedAt": null
  }
}
```

**状态说明**：
- `pending`: 等待处理
- `processing`: 正在处理（带进度和阶段信息）
- `completed`: 完成
- `failed`: 失败（带错误原因）

**进度阶段**：
- `generating_audio`: 生成音频 (10%)
- `rendering_scene`: 渲染分镜 (20%-80%)
- `merging`: 音视频合并 (85%)
- `finalizing`: 最终处理 (95%)

---

### 3. 获取任务结果

**接口路径**：`GET /api/tasks/:taskId/result`

**功能描述**：获取已完成任务的完整结果（包含教案、PPT、视频脚本等）。

**请求示例**：

```bash
curl http://localhost:3000/api/tasks/2f84982e-a3fd-4478-a1dd-a1829e454e6d/result
```

**成功响应**：

```json
{
  "success": true,
  "taskId": "2f84982e-a3fd-4478-a1dd-a1829e454e6d",
  "topic": "光合作用",
  "videoUrl": "/videos/2f84982e-a3fd-4478-a1dd-a1829e454e6d.mp4",
  "lesson_plan": "# 光合作用的原理\n\n## 教学目标\n...",
  "ppt_data": [
    {
      "title": "第 1 页标题",
      "bullets": ["要点 1", "要点 2"]
    }
  ],
  "video_bundle": {
    "scenes": [
      {
        "text": "适合口播的讲解文案",
        "keywords": ["关键词 1", "关键词 2"]
      }
    ]
  },
  "completedAt": "2026-03-18T09:35:00.000Z"
}
```

**注意**：
- 仅当任务状态为 `completed` 时才能获取结果
- 返回的数据包含完整的备课材料

---

### 4. 重试失败任务

**接口路径**：`POST /api/tasks/:taskId/retry`

**功能描述**：对失败的任务进行重试，创建新任务并复用原有数据。

**请求示例**：

```bash
curl -X POST http://localhost:3000/api/tasks/failed-task-id/retry
```

**成功响应**：

```json
{
  "success": true,
  "newTaskId": "3a9b8c7d-e5f6-4g7h-8i9j-k0l1m2n3o4p5",
  "message": "重试任务创建成功"
}
```

**说明**：
- 只有失败的任务才能重试
- 会创建新的任务 ID
- 复用原任务的 lesson_plan、ppt_data、video_bundle

---

### 5. 获取所有任务列表

**接口路径**：`GET /api/tasks`

**功能描述**：获取所有历史任务列表（按创建时间倒序）。

**请求示例**：

```bash
curl http://localhost:3000/api/tasks
```

**成功响应**：

```json
{
  "success": true,
  "tasks": [
    {
      "taskId": "2f84982e-a3fd-4478-a1dd-a1829e454e6d",
      "topic": "光合作用",
      "status": "completed",
      "progress": 100,
      "videoUrl": "/videos/2f84982e-a3fd-4478-a1dd-a1829e454e6d.mp4",
      "error": null,
      "createdAt": "2026-03-18T09:30:00.000Z",
      "completedAt": "2026-03-18T09:35:00.000Z"
    },
    {
      "taskId": "1a2b3c4d-5e6f-7g8h-9i0j-k1l2m3n4o5p6",
      "topic": "相对论",
      "status": "failed",
      "progress": 45,
      "videoUrl": null,
      "error": "TTS 服务连接超时",
      "createdAt": "2026-03-18T09:20:00.000Z",
      "completedAt": null
    }
  ]
}
```

---

### 6. 健康检查

**接口路径**：`GET /api/health`

**功能描述**：检查后端服务是否正常运行。

**请求示例**：

```bash
curl http://localhost:3000/api/health
```

**成功响应**：

```json
{
  "ok": true
}
```

---

### 7. 获取视频列表

**接口路径**：`GET /api/videos`

**功能描述**：读取已生成的视频文件列表。

**请求示例**：

```bash
curl http://localhost:3000/api/videos
```

**成功响应**：

```json
[
  {
    "id": "2f84982e-a3fd-4478-a1dd-a1829e454e6d",
    "url": "/videos/2f84982e-a3fd-4478-a1dd-a1829e454e6d.mp4",
    "name": "2f84982e-a3fd-4478-a1dd-a1829e454e6d.mp4",
    "ready": true
  }
]
```

**说明**：
- `ready: true` 表示视频已完成渲染
- 前端可据此判断是否展示播放器

---

## 完整使用流程示例

### 步骤 1：创建任务

```bash
# 创建新任务
response=$(curl -s -X POST http://localhost:3000/api/generate \
  -H "Content-Type: application/json" \
  -d '{"topic": "牛顿第一定律"}')

# 提取 taskId
taskId=$(echo $response | jq -r '.taskId')
echo "任务 ID: $taskId"
```

### 步骤 2：轮询任务状态

```bash
# 每 5 秒查询一次状态，直到完成
while true; do
  status_response=$(curl -s http://localhost:3000/api/tasks/$taskId)
  status=$(echo $status_response | jq -r '.task.status')
  progress=$(echo $status_response | jq -r '.task.progress')
  
  echo "状态：$status, 进度：$progress%"
  
  if [ "$status" = "completed" ]; then
    echo "✅ 任务完成！"
    break
  elif [ "$status" = "failed" ]; then
    echo "❌ 任务失败：$(echo $status_response | jq -r '.task.error')"
    break
  fi
  
  sleep 5
done
```

### 步骤 3：获取结果

```bash
# 获取完整结果
result=$(curl -s http://localhost:3000/api/tasks/$taskId/result)

# 查看视频 URL
videoUrl=$(echo $result | jq -r '.videoUrl')
echo "视频地址：http://localhost:3000$videoUrl"

# 下载教案
echo $result | jq -r '.lesson_plan' > lesson_plan.txt

# 下载 PPT 大纲
echo $result | jq -r '.ppt_data' | jq '.' > ppt_outline.json
```

### 步骤 4：下载视频

```bash
# 使用 curl 下载视频
curl -O http://localhost:3000$videoUrl

# 或在浏览器中直接访问
# http://localhost:3000/videos/$taskId.mp4
```

---

## 旧版接口（保留）

### `POST /api/generate`

提交生成任务。

请求示例：

```json
{
  "topic": "光合作用"
}
```

成功响应示例：

```json
{
  "success": true,
  "taskId": "uuid",
  "topic": "光合作用",
  "message": "AI 内容生成成功，已转入后台渲染",
  "lesson_plan": "Markdown 教案内容",
  "ppt_data": [
    {
      "title": "第1页标题",
      "bullets": ["要点1", "要点2"]
    }
  ],
  "video_bundle": {
    "scenes": [
      {
        "text": "适合口播的讲解文案",
        "keywords": ["关键词1", "关键词2"]
      }
    ]
  }
}
```

说明：

- 该接口会等待 DeepSeek 先返回结构化内容
- 视频不会在这个接口里同步完成
- 渲染任务由后端在响应后继续执行

---

### `GET /api/videos`

读取视频输出列表。

示例返回：

```json
[
  {
    "id": "uuid",
    "url": "/videos/uuid.mp4",
    "name": "uuid.mp4",
    "ready": true
  }
]
```

其中：

- `ready: true` 表示已存在对应的完成标记文件
- 前端可据此判断是否展示视频播放器

---

### `GET /api/health`

健康检查接口。

示例返回：

```json
{
  "ok": true
}
```

---

## 前端页面现状

### Workspace.vue
这是当前真正打通生成链路的主页面，已实现：

- 输入主题
- 调用生成接口
- 展示教案
- 展示 PPT 内容
- 轮询视频状态
- 导出教案文本
- 导出 PPT 文本
- 下载生成视频

### Dashboard.vue / Create.vue / History.vue
这几页目前更接近“产品化后台”的界面草稿或展示层实现，能看出未来方向，但仍有部分依赖尚未闭环，例如：

- `videoStore`
- `WorkflowModal`
- `VideoCard`
- 趋势抓取与批量工作流
- 历史记录管理与清空逻辑

**当前稳定主流程以 Workspace 页为主**。

---

## 快速开始

### 1. 准备环境

请先安装：

- Git
- Docker
- Docker Compose
- Node.js（仅前端本地构建时需要）

### 2. 克隆项目

```bash
git clone <your-repo-url>
cd edu-shorts-generator
```

### 3. 配置环境变量

在项目根目录准备 `.env` 文件，至少包含：

```env
DEEPSEEK_API_KEY=your_deepseek_api_key
PEXELS_API_KEY=your_pexels_api_key
LOCALE=chinese
COQUI_SPEAKER_ID=p340
```

> 请不要把真实 API Key 提交到公开仓库。这里的密钥在根目录下的.env文件中。（就是只叫.env文件的那个）

### 4. 启动服务

```bash
docker-compose up --build -d
```

默认访问地址：

```text
http://localhost:8899
```

---

## 部署说明

### Nginx 当前直接挂载宿主机 dist
`docker-compose.yml` 中，Nginx 直接使用：

```yaml
- ./edu-shorts-front/dist:/usr/share/nginx/html:ro
```

这意味着：

- Nginx 提供的前端页面来自宿主机的 `dist`
- 不是来自单独的前端容器运行结果
- 修改前端代码后，必须重新构建 `edu-shorts-front/dist`

常用步骤：

```bash
cd edu-shorts-front
npm install
npm run build
cd ..
docker-compose up -d --build
```

### 已配置长请求超时
当前 `nginx.conf` 已为 `/api/` 配置较长超时：

- `proxy_connect_timeout 30s`
- `proxy_send_timeout 300s`
- `proxy_read_timeout 300s`
- `send_timeout 300s`

这能缓解 DeepSeek 响应较慢时的 `504 Gateway Time-out`。

---

## 后端处理流程

`index.js` 当前主流程如下：

1. 接收主题并生成 `taskId`
2. 调用 DeepSeek 生成 `lesson_plan`、`ppt_data`、`video_bundle`
3. 对返回内容做 normalize
4. 立即返回结构化数据给前端
5. 后台调用 `internalBurn(...)`
6. 请求 TTS 服务合成语音
7. 获取每个分镜配图
8. 使用 FFmpeg 生成分段视频
9. 合并为最终 MP4
10. 写入 `.ready.json` 标记文件

---

## 当前已知限制

- `POST /api/generate` 仍然要等待大模型先返回，接口本身不算“秒回”
- 视频状态目前通过轮询实现，尚未升级为 WebSocket 或消息推送
- 分镜时长按文本长度估算，仍有继续优化空间
- 图片素材质量受 Pexels 搜索结果影响
- Dashboard / Create / History 还没有全部接通实际后端能力

---

## 后续优化建议

- 将 `/api/generate` 进一步改为真正的任务制接口，先返回 `accepted + taskId`
- 增加独立的任务状态查询接口，例如 `/api/tasks/:id`
- 为历史记录页接入真实持久化数据
- 将 PPT 导出从文本升级为正式 `.pptx`
- 为失败任务增加错误状态与重试能力
- 补齐趋势驱动批量创作链路
- 增加字幕轨道与封面图导出

---


