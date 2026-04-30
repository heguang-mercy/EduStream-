# 🚀 EduShorts AI 备课工作站

![Version](https://img.shields.io/badge/version-v2.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Tech Stack](https://img.shields.io/badge/Tech-Vue3%20%7C%20Node.js%20%7C%20FFmpeg%20%7C%20DeepSeek-blueviolet)

> 致力于解决教育工作者与科普创作者面临的“备课繁琐、文案难写、配音昂贵、剪辑门槛高”等痛点，提供**从教学灵感到最终成片**的端到端 AIGC 解决方案。

## ✨ 核心特性 (Core Features)

本项目在底层架构、大模型交互与多媒体合成上做了深度重构与优化：

- 🧠 **一站式智能备课**：接入 DeepSeek 大语言模型，输入主题即可自动生成通俗易懂的口语化教案、结构化的 PPT 大纲，并精准提取分镜视觉关键词。
- ⚡ **工业级异步渲染架构**：采用“提交任务 -> 后台渲染 -> 前端轮询”机制，配合 Nginx 300s 长连接策略，彻底告别浏览器端生成长视频时易发的 `504 Gateway Time-out`。
- 🛡️ **AI 数据强容错机制**：内置强大的 JSON 结构解析与数据清洗流水线（Normalize），无惧大模型偶尔的字段名波动，保障前端界面渲染绝对稳定。
- ⏱️ **动态时长感知与对齐**：独创的音频驱动算法。系统根据 TTS 语音流真实时长智能分配每个分镜画面的停留时间，告别音画不同步。
- 🎥 **超采样去抖动 (Super-Sampling Zoompan)**：针对传统 FFmpeg 静态图推拉流易产生的像素抖动问题，采用 4K 级内部超采样重绘再压缩至 1080P 输出，画面运镜**丝般顺滑**。
- 📦 **一键导出工作流**：支持将生成的教案（.txt）、PPT 大纲（.txt）以及渲染完成的教学短视频（.mp4）一键下载至本地，完美闭环。
- 🐳 **容器化一键部署**：前后端、Nginx 网关及 TTS 算法服务全部打包进 Docker，实现真正的开箱即用。

---

## 🛠️ 技术栈 (Tech Stack)

- **前端 (Frontend)**: Vue 3 + Vite + Pinia + Axios
- **后端 (Backend)**: Node.js (Express)
- **多媒体引擎 (Media Engine)**: FFmpeg (底层视频渲染与轨道合成)
- **AI 赋能 (AI Integration)**: DeepSeek-Chat (NLP编剧), Coqui TTS (本地/云端语音合成)
- **图库支撑 (Assets)**: Pexels API
- **环境部署 (Deployment)**: Docker / Docker-Compose

---

## 🚀 快速启动 (Quick Start)

### 1. 环境准备
确保你的服务器或本地电脑已安装以下基础环境：
- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (仅用于打包前端)
- [Docker](https://www.docker.com/) & Docker Compose

### 2. 克隆项目
```bash
git clone [https://gitee.com/liny1xuan/edu-shorts-generator.git](https://gitee.com/liny1xuan/edu-shorts-generator.git)
cd edu-shorts-generator

### 3. 配置环境变量

在项目根目录下的 `.env` 文件填入你的 API 密钥：

```
# 大模型 API Key (用于脚本生成)
DEEPSEEK_API_KEY=your_deepseek_api_key_here

# 云端图库 API Key (用于素材兜底)
PEXELS_API_KEY=your_pexels_api_key_here
```

### 4. 一键构建与启动

```bash
docker-compose up --build -d
```

启动成功后，浏览器访问 `http://localhost/` 即可看到极简控制台界面！

------

## 📁 项目结构说明 (Directory Structure)

```
📦 edu-shorts-generator
 ┣ 📂 fonts                 # 字体资源库
 ┣ 📂 nginx                 # Web 服务器与前端环境
 ┃ ┣ 📂 html                # 前端静态页面目录
 ┃ ┃ ┣ 📂 assets            # 前端数据配置 (存放 .json 选项文件)
 ┃ ┃ ┗ 📜 index.html        # Web UI 控制台 (原生单页应用)
 ┃ ┗ 📜 nginx.conf          # Nginx 配置文件 (反向代理与路由分发)
 ┣ 📂 trendscraper          # 核心后端服务 (Node.js 视频合成引擎)
 ┃ ┣ 📂 assets              # 本地科普图库 (按英文名词命名，用于画面匹配)
 ┃ ┣ 📂 node_modules        # Node 依赖包
 ┃ ┗ 📂 src                 # 后端核心源码 (包含 index.js 核心合成逻辑等)
 ┣ 📂 tts_service           # 语音与字幕微服务 (Python)
 ┃ ┣ 📜 app.py              # 接入 Edge TTS 生成配音与 SRT 字幕
 ┃ ┗ 📜 requirements.txt    # Python 依赖清单
 ┗ 📂 videos                
```

