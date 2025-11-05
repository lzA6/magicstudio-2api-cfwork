<div align="center">

# 🎨 MagicStudio-2API on Cloudflare Workers ✨

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Version](https://img.shields.io/badge/Version-2.0.2-brightgreen.svg)](https://github.com/lzA6/magicstudio-2api-cfwork)
[![Deploy with Cloudflare](https://img.shields.io/badge/Deploy-Cloudflare_Workers-F38020?logo=cloudflare)](https://workers.cloudflare.com/)
[![OpenAI Compatible](https://img.shields.io/badge/OpenAI_Compatible-v1_API-74AA9C?logo=openai)](https://platform.openai.com/docs/api-reference)

**将 Magic Studio AI 艺术生成器转变为高性能、兼容 OpenAI 格式的 API，附带旗舰级交互式 UI**

[English](./README.en.md) | **中文简体**

</div>

---

> **"我们不是在编写代码，而是在数字世界中雕刻思想的形态。这个项目，就是一件献给所有创造者的数字雕塑。"**

欢迎来到 `MagicStudio-2API` 的世界！这不仅仅是一个工具，更是哲学与实践的完美结合。我们相信强大的功能可以与极致的简洁和美学共存。通过单一文件，我们将复杂的 AI 服务封装成优雅、易用且充满乐趣的 API，让每个人都能轻松驾驭 AI 绘画的魔力。

## ✨ 核心特性

<div align="center">

| 特性 | 描述 | 图标 |
|------|------|------|
| 🎭 **双模操作** | 既是强大的 API 服务器（处理 `/v1/*` 请求），也是精美的交互式网站 | 🖥️ |
| 🚀 **真·流式响应** | 实时展示图片生成过程，提供丝滑流畅的用户体验 | ⚡ |
| 🎨 **旗舰级 UI** | 内置功能完备、设计精美的"艺术画廊"级测试面板 | 🎪 |
| 📦 **单文件哲学** | 所有代码都在一个文件中，无外部依赖，真正"一键部署" | 📄 |
| 🔑 **OpenAI 兼容** | 完美模拟 OpenAI API 格式，无缝对接现有生态 | 🔌 |
| 🌍 **全球加速** | 部署在 Cloudflare 边缘网络，享受极致低延迟 | 🌐 |

</div>

## 🖼️ UI 界面预览

访问部署后的根目录 `/`，体验精心设计的控制面板：
<img width="1725" height="1316" alt="QQ_1762335883760" src="https://github.com/user-attachments/assets/96e8ff51-0331-46a0-9711-9dc0e21c5836" />

<img width="1271" height="1220" alt="3686bd56ec1ab1e5a49e88bd85b56cc5" src="https://github.com/user-attachments/assets/c6f71b3a-0ff5-4a49-b966-1cef3cda13ee" />


## 🎯 适用人群与场景

无论你是谁，只要对创造充满热情，这个项目就能为你所用：

<div align="center">

| 人群 | 使用场景 | 价值 |
|------|----------|------|
| **独立开发者** | 在应用中快速集成 AI 绘画功能 | 🚀 快速上线 |
| **AI 应用爱好者** | 接入第三方客户端使用 | 🎯 即插即用 |
| **前端工程师** | 学习 Serverless 和边缘计算 | 📚 技术探索 |
| **UI/UX 设计师** | 获取界面设计灵感 | 🎨 美学参考 |
| **开源贡献者** | 参与项目改进和扩展 | 🤝 社区共建 |

</div>

---

## 🚀 快速部署指南 (5分钟完成)

体验"思想即服务"的快感，无需服务器，无需复杂运维：

### 📋 部署步骤

```mermaid
graph TD
    A[登录 Cloudflare] --> B[进入 Workers]
    B --> C[创建 Worker]
    C --> D[复制代码]
    D --> E[修改密钥]
    E --> F[部署]
    F --> G[🎉 完成]
    
    style A fill:#ff6b6b,stroke:#333,stroke-width:2px
    style G fill:#51cf66,stroke:#333,stroke-width:2px
```

### 🔧 详细操作

1. **准备 Cloudflare 账号**
   - 访问 [Cloudflare 控制台](https://dash.cloudflare.com/)
   - 注册或登录您的账号

2. **创建 Worker 应用**
   - 左侧菜单点击 `Workers & Pages`
   - 点击 `创建应用程序`
   - 选择 `创建 Worker`

3. **配置与部署**
   ```javascript
   // 在代码编辑器中替换默认内容
   const API_KEY = "sk-your-secure-key-here"; // 🔐 修改为您的安全密钥
   ```
   - 为 Worker 命名（如 `my-ai-art-gallery`）
   - 点击 `部署` 按钮

4. **验证部署**
   - 访问您的 Worker 地址
   - 开始创作之旅！

## 🔌 API 使用指南

您的 Worker 提供完全兼容 OpenAI 的 API 接口：

- **API 地址**: `https://<your-worker>.<your-subdomain>.workers.dev`
- **认证方式**: `Bearer <your-API_KEY>`

### 📡 API 端点概览

<div align="center">

| 端点 | 方法 | 功能 | 流式支持 |
|------|------|------|----------|
| `/v1/models` | `GET` | 获取模型列表 | ❌ |
| `/v1/images/generations` | `POST` | 图像生成 | ❌ |
| `/v1/chat/completions` | `POST` | 聊天式图像生成 | ✅ |

</div>

### 1. 获取模型列表

```bash
curl -X GET "https://your-worker.your-subdomain.workers.dev/v1/models" \
     -H "Authorization: Bearer your-api-key"
```

### 2. 图像生成 (Base64)

```bash
curl -X POST "https://your-worker.your-subdomain.workers.dev/v1/images/generations" \
     -H "Authorization: Bearer your-api-key" \
     -H "Content-Type: application/json" \
     -d '{
       "prompt": "戴着宇航员头盔的猫，数字艺术风格",
       "n": 1,
       "model": "magic-art-generator",
       "response_format": "b64_json"
     }'
```

### 3. 聊天式图像生成 (推荐)

**非流式请求:**
```bash
curl -X POST "https://your-worker.your-subdomain.workers.dev/v1/chat/completions" \
     -H "Authorization: Bearer your-api-key" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "magic-art-generator",
       "messages": [
         {
           "role": "user",
           "content": "戴着宇航员头盔的猫，数字艺术风格"
         }
       ],
       "stream": false
     }'
```

**流式请求 (最佳体验):**
```bash
curl -X POST "https://your-worker.your-subdomain.workers.dev/v1/chat/completions" \
     -H "Authorization: Bearer your-api-key" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "magic-art-generator",
       "messages": [
         {
           "role": "user",
           "content": "戴着宇航员头盔的猫，数字艺术风格"
         }
       ],
       "stream": true
     }'
```

---

## 🏗️ 系统架构

### 🔄 整体数据流

```mermaid
flowchart TD
    A[🌐 用户/客户端] --> B[🚀 Cloudflare Worker]
    B --> C{请求路由}
    
    C -->|GET /| D[🎨 UI 页面处理器]
    C -->|POST /v1/*| E[🔌 API 请求处理器]
    
    D --> F[📄 返回HTML界面]
    
    E --> G{API 端点}
    G -->|/v1/models| H[📋 模型列表]
    G -->|/v1/images/generations| I[🖼️ 图像生成]
    G -->|/v1/chat/completions| J[💬 聊天生成]
    
    I --> K[🔗 上游API调用]
    J --> K
    
    K --> L[⚡ Magic Studio API]
    
    L --> M{响应处理}
    M -->|流式| N[🔄 TransformStream]
    M -->|非流式| O[📦 JSON 包装]
    
    N --> P[📨 SSE 流响应]
    O --> Q[🎁 标准JSON响应]
    
    F --> R[✨ 用户界面]
    P --> R
    Q --> R
    H --> R

    style A fill:#74c0fc,stroke:#333,stroke-width:2px
    style B fill:#ffd43b,stroke:#333,stroke-width:2px
    style L fill:#ff8787,stroke:#333,stroke-width:2px
    style R fill:#51cf66,stroke:#333,stroke-width:2px
```

### 🧩 技术架构详解

> **"代码是写给人看的，顺便给机器执行。优雅的代码，本身就是一种沟通。"**

<div align="center">

| 技术组件 | 功能描述 | 实现难度 | 技术价值 |
|----------|----------|----------|----------|
| **Cloudflare Workers** | 全球边缘计算平台 | ⭐⭐ | 🚀 高性能部署 |
| **Fetch API** | 统一网络请求接口 | ⭐ | 🔄 请求处理 |
| **TransformStream** | 实时数据流转换 | ⭐⭐⭐⭐ | 💫 流式体验 |
| **FormData** | 多部分表单数据构造 | ⭐⭐ | 📦 数据封装 |
| **Promise.allSettled** | 并行任务容错处理 | ⭐⭐⭐ | 🛡️ 系统韧性 |
| **单文件内联UI** | 前后端一体化部署 | ⭐⭐⭐ | 🎯 极简架构 |

</div>

### 🔧 核心模块解析

```mermaid
graph TB
    subgraph "📁 MagicStudio-2API 架构"
        A[index.js] --> B[⚙️ 配置模块]
        A --> C[🚀 核心路由]
        A --> D[🛠️ 工具函数]
        A --> E[🎨 UI 界面]
        
        B --> B1[API_KEY]
        B --> B2[UPSTREAM_URL]
        
        C --> C1[🔍 请求路由]
        C1 --> C2[📄 UI页面处理]
        C1 --> C3[🔌 API请求处理]
        C3 --> C4[/v1/models]
        C3 --> C5[/v1/images/generations]
        C3 --> C6[/v1/chat/completions]
        
        D --> D1[🖼️ 图像生成器]
        D --> D2[💬 聊天块生成]
        D --> D3[🔤 Base64转换]
        
        E --> E1[📝 HTML结构]
        E --> E2[🎨 CSS样式]
        E --> E3[⚡ JavaScript逻辑]
        
        C5 --> D1
        C6 --> D1
        D1 --> F[🌐 上游API]
    end
    
    style A fill:#ffd43b,stroke:#333,stroke-width:3px
    style B fill:#74c0fc,stroke:#333,stroke-width:2px
    style C fill:#ff8787,stroke:#333,stroke-width:2px
    style D fill:#63e6be,stroke:#333,stroke-width:2px
    style E fill:#b197fc,stroke:#333,stroke-width:2px
    style F fill:#ffa94d,stroke:#333,stroke-width:2px
```

## 🎨 UI/UX 设计哲学

> **"好的设计是让用户感觉自己很聪明。"**

### 📐 信息架构原则

1. **渐进式引导**
   ```
   "这是什么？" → "如何使用？" → "技术原理？" → "立即体验！"
   ```

2. **即时反馈系统**
   - 点击复制确认动画
   - 实时流式响应展示
   - 错误状态清晰提示

3. **情感化设计**
   - 使用表情符号建立情感连接
   - 艺术化语言激发创作灵感
   - 流畅动效增强使用愉悦感

## 🗺️ 发展蓝图

> **"一个项目的伟大，不在于它现在是什么，而在于它未来可能成为什么。"**

### ✅ 已实现功能 (v2.0.2)

- [x] 核心代理功能 - OpenAI → Magic Studio 转换
- [x] 完整 API 端点支持 - 3个核心端点
- [x] 真·流式响应 - `/v1/chat/completions`
- [x] 旗舰级 UI - 交互式测试面板
- [x] 单文件部署 - 零依赖极简架构

### 🔄 待改进项目

<div align="center">

| 改进领域 | 当前状态 | 优先级 | 预计影响 |
|----------|----------|--------|----------|
| **参数扩展** | 仅支持基础prompt | 🟠 中 | 🎨 创作灵活性 |
| **错误处理** | 基础错误信息 | 🟠 中 | 🛡️ 用户体验 |
| **配置管理** | 硬编码密钥 | 🟢 低 | 🔧 部署便利性 |
| **UI功能** | 基础测试功能 | 🟠 中 | 💫 交互体验 |

</div>

### 🚀 未来发展路径

```mermaid
timeline
    title MagicStudio-2API 发展路线
    section 近期目标
        参数扩展 : 支持风格/负向提示词<br>图片比例等高级参数
        错误处理 : 友好错误信息<br>上游错误码翻译
    section 中期规划
        配置优化 : 环境变量支持<br>动态配置管理
        UI增强 : 历史记录<br>参数调整面板
    section 远期愿景
        性能优化 : 缓存机制<br>请求去重
        生态扩展 : 多模型支持<br>插件架构
```

### 🤝 贡献指南

我们诚挚邀请您参与这个数字艺术品的雕琢过程：

#### 🛠️ 技术贡献方向

1. **🌟 扩展参数支持**
   ```javascript
   // 目标：支持更多 Magic Studio 参数
   const advancedParams = {
     style: "digital-art",
     negative_prompt: "blurry, low quality", 
     aspect_ratio: "16:9"
   };
   ```

2. **🛡️ 安全性与配置**
   - 环境变量支持
   - 动态密钥管理
   - 请求频率限制

3. **🎨 UI/UX 增强**
   - LocalStorage 历史记录
   - 实时参数预览
   - 主题定制系统

4. **⚡ 性能优化**
   ```javascript
   // 实现缓存机制
   const cacheKey = `image_${md5(prompt)}`;
   const cached = await caches.get(cacheKey);
   ```

#### 📝 文档贡献
- 完善英文文档
- 添加使用案例
- 编写集成教程

**您的每一个想法，每一次尝试，都是在为这件数字艺术品增添新的光彩。我们期待您的加入！**

---

<div align="center">

## 📞 联系我们

**项目维护者**: [lzA6](https://github.com/lzA6)  
**问题反馈**: [GitHub Issues](https://github.com/lzA6/magicstudio-2api-cfwork/issues)  
**星星鼓励**: ⭐ 如果这个项目对您有帮助，请给我们一个星星！

---

**让创造变得更简单，让技术变得更优雅** ✨

</div>
