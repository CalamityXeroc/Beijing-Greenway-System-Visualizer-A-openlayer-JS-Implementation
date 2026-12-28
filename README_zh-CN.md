# 绿脉伴侣 — OpenLayers 轻量版

**北京绿道系统可视化平台**

![Vue](https://img.shields.io/badge/Vue-3.4-brightgreen.svg)
![OpenLayers](https://img.shields.io/badge/OpenLayers-8.2-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-blue.svg)
![PostGIS](https://img.shields.io/badge/PostGIS-3.3+-blue.svg)
![DeepSeek](https://img.shields.io/badge/AI-DeepSeek%204.1%20Flash-purple.svg)
![Capacitor](https://img.shields.io/badge/Capacitor-6-119eff.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

**[English](./README.md) | 中文**

> [!IMPORTANT]
> **本仓库是绿脉伴侣的 OpenLayers 轻量版（Lite Edition）。**
> 它是不依赖商业 GIS 许可的轻量 2D WebGIS 实现。
>
> **GeoScene 完整版**额外提供深度学习绿道功能画像（29,993 个节点 / 2,827 格六边形 / 1,474 段功能分段）、智能推荐、五维体检、绿道对比、真实路网路径规划、可达圈等时圈、空间分析、3D 飞行漫游、热度 / 反馈 / 收藏，以及完整的管理后台分析能力。
>
> 👉 **完整版仓库：** <https://github.com/CalamityXeroc/Beijing-Greenway-GeoScene-Visualizer>
> 🌐 **完整版在线系统：** <https://wandergreen.cn>

> [!NOTE]
> **本仓库不包含数据。** 北京绿道 GeoJSON、照片及受限数据集未随仓库分发。`npm run db:import` 默认读取 `greenway-vue/public/数据/绿道/*.geojson`，请自行准备合法数据，或在获得授权后使用完整版数据集。仓库包含绿道、设施、评论和 AI 日志的表结构；登录 / 管理功能还需要完整版数据库中的 `users` 与 `system_logs` 表（见 [数据库](#数据库)）。

**[English](./README.md) | 中文**

---

## 项目简介

**绿脉伴侣（OpenLayers 轻量版）** 是一个面向北京 **17 条主要绿道** 的交互式 WebGIS。系统提供全屏落地页、OpenLayers 2D 地图、17 个绿道详情页、GIS 绘制与测量工具、百度全景、实时天气、用户评论、基于 **DeepSeek 4.1 Flash** 的 AI 助手、管理后台，以及 Capacitor 6 Android 应用。

轻量版聚焦于：

- **可视化与探索**：地图、绿道路线、行政边界、图层控制、详情、全景、天气。
- **基础 GIS 工具**：绘制、测量、导入 GeoJSON、导出 PNG。
- **社区互动**：评论、评分、回复、点赞、举报、审核。
- **AI**：意图路由的绿道助手，支持多轮上下文与对话分析。
- **运营管理**：用户管理、评论审核、AI 对话分析、平台统计。
- **移动端**：Capacitor 6 Android 原型，共用同一套后端 API。

它**不包含**完整版的推荐引擎、绿道体检、路径规划、可达圈、空间分析、3D 漫游，以及 847 处设施 / 29,993 个节点的生产数据集。

## 17 条绿道

轻量版包含 17 条绿道的独立详情页。绿道长度以导入数据库的 `greenways` 记录为准；完整版给出的 17 条绿道总里程约 1,248 公里。

| # | 绿道 | 主题 |
|---|---|---|
| 1 | 温榆河 | 温榆河滨水生态廊道 |
| 2 | 环二环 | 二环城市绿道环线 |
| 3 | 亮马河 | 亮马河商务区滨水绿道 |
| 4 | 常营半马 | 常营半程马拉松绿道 |
| 5 | 昌平42 | 昌平 42 公里山地骑行绿道 |
| 6 | 丽都商圈 | 丽都商圈休闲环线 |
| 7 | 北运河 | 北运河文化廊道 |
| 8 | 南沙 | 南沙河生态廊道 |
| 9 | 奥林匹克森林公园 | 奥森公园绿道 |
| 10 | 营城建都 | 营城建都历史文化绿道 |
| 11 | 三山五园 | 三山五园皇家园林绿道 |
| 12 | 朝阳 | 朝阳城市绿道 |
| 13 | 北翼山水 | 北部山区生态绿道 |
| 14 | 东翼大河 | 东部河系生态廊道 |
| 15 | 郊野休闲环 | 郊野公园休闲环线 |
| 16 | 西翼山水 | 西部山水风景绿道 |
| 17 | 中心城滨水 | 中心城滨水绿道 |

---

## 项目截图

> 截图展示当前绿脉伴侣的落地页、数据一览、绿道列表、评论区、AI 助手和移动端；轻量版的 2D 地图由 OpenLayers 渲染。

| 落地页 | 数据一览 |
|---|---|
| ![落地页](screenshots/1.jpg) | ![数据一览](screenshots/2.jpg) |

| 绿道列表 | 评论区 |
|---|---|
| ![绿道列表](screenshots/3.jpg) | ![评论区](screenshots/4.jpg) |

| AI 助手 | 移动端 |
|---|---|
| ![AI 助手](screenshots/5.jpg) | ![移动端](screenshots/6.jpg) |

---

## 核心功能

| 功能 | 说明 |
|---|---|
| **全屏落地页** | 6 个全屏区块、防抖滚轮翻页、数据指标、精选绿道与平台亮点。 |
| **OpenLayers 地图** | 2D 地图；高德瓦片代理、绿道路线、行政边界、底图切换、深色地图主题、自定义 GeoJSON 图层。 |
| **17 个绿道详情页** | 17 条北京主要绿道独立详情页，包含属性、介绍、全景、天气与评论。 |
| **GIS 工具** | 绘制点 / 线 / 面，支持 RGB 颜色、线宽、透明度、虚线；测量长度与面积；导入 GeoJSON；导出当前视图为 PNG。 |
| **百度全景** | 绿道观景点街景全景，支持多个观景点切换。 |
| **实时天气** | 高德天气组件（温度、风力、湿度），支持自动刷新。 |
| **AI 助手** | 桌面端地图 / 详情页浮窗，接入 **DeepSeek 4.1 Flash**；按意图路由（路线建议 / 平台指引 / 绿道问答），支持多轮上下文与对话入库。 |
| **评论系统** | 1–5 星评分、回复、点赞、举报、分页、平均分、“我的评论”、最近评论；新评论进入审核队列（`pending` / `visible` / `hidden`）。 |
| **评论审核** | 管理后台支持筛选、搜索、单条 / 批量状态修改、永久删除与评论统计。 |
| **敏感词过滤** | `敏感词汇表/` 下 17 个词库；命中后拒绝发布并提示。 |
| **管理后台** | 数据概览与 14 天趋势、用户管理、AI 对话分析（词云 / 每日趋势 / 最近提问）、评论审核。 |
| **用户认证** | 用户注册 / 登录、管理员登录，JWT 鉴权；管理员 Token 存于 `localStorage`，401 自动清理会话。 |
| **昼夜主题** | 全站按北京时间自动切换；管理后台双主题适配。 |
| **移动端** | Capacitor 6 Android 外壳，包含发现 / 地图 / 列表 / 详情 / 收藏 / 我的 / 我的评论 / 设置 / 反馈 / 隐私 / 协议 / 诊断 / 管理端页面；当前限制见 [移动端](#移动端)。 |
| **性能与体验** | 防抖滚轮、懒加载、移动端优化、移动端禁用双击缩放、地图与概览页代码分包。 |

---

## 技术栈

| 层级 | 技术 |
|---|---|
| 前端 | Vue 3.4 + Vite 5 + Pinia 2 + Vue Router 4 |
| 地图引擎 | OpenLayers 8.2（2D）；高德瓦片经后端代理 |
| 图表 / 分词 | ECharts 6 + vue-echarts 8 + echarts-wordcloud + `segment` 中文分词 |
| 后端 | Node.js 18+ + Express 4.18 + `pg` + JWT + bcryptjs |
| 数据库 | PostgreSQL 14+ + PostGIS 3.3+（当前验证环境：PostgreSQL 18 / PostGIS 3.5） |
| AI | **DeepSeek 4.1 Flash**，兼容 OpenAI 的接口；模型通过 `AI_MODEL` 配置 |
| 移动端 | Capacitor 6 + Android；Geolocation / Camera / StatusBar 插件 |
| 地图服务 | 高德天气 API、百度全景 API、高德瓦片代理 |
| 数据格式 | GeoJSON、`SRID 4326`、PostGIS GiST 索引 |
| 认证与安全 | JWT、bcrypt、17 个敏感词库、评论频率限制 |

---

## 快速开始

### 环境要求

- Node.js **18+** 与 npm
- PostgreSQL **14+**，启用 PostGIS **3.3+**
- 可选：高德 Key（天气）、百度地图 JS API Key（全景）、兼容 OpenAI 的 AI 接口与 Key

### 1. 后端

```bash
cd greenway-backend
cp .env.example .env.local
# 编辑 .env.local：DB_*、JWT_SECRET、SILICONFLOW_API_KEY、
# SILICONFLOW_API_URL、AI_MODEL 等
npm install

# 先准备数据库：
#   - 创建 greenway 数据库并启用 PostGIS
#   - 从完整版数据库结构 / 备份创建 users 和 system_logs
#     （轻量版 db:init 只创建 greenways、POI、评论相关表，
#       评论表外键依赖 users）
npm run db:init
npm run db:chat-logs          # 创建 chat_logs，供 AI 对话分析使用
npm run dev                   # http://localhost:3001
```

`npm run db:import` 默认读取 `greenway-vue/public/数据/绿道/*.geojson`：

```bash
# 放入 GeoJSON 文件后执行
npm run db:import
```

常用脚本：

| 脚本 | 作用 |
|---|---|
| `npm run dev` | 启动后端（文件监听） |
| `npm start` | 生产模式启动后端 |
| `npm run db:init` | 创建核心表与空间索引 |
| `npm run db:chat-logs` | 创建 `chat_logs` |
| `npm run db:import` | 导入绿道 GeoJSON |
| `npm run db:migrate-comments-web` | 为已有数据库迁移评论表 |
| `npm run check` | 检查环境配置 |

### 2. 前端

```bash
cd greenway-vue
cp .env.example .env.local
# 天气 / 全景需要：
#   VITE_AMAP_KEY=...
#   VITE_BAIDU_MAP_KEY=...
npm install
npm run dev                   # http://localhost:5173
```

Vite 开发服务器将 `/api` 代理到 `http://localhost:3001`（见 `vite.config.js`）。如果后端不在本机，修改代理目标。当前运行时**没有使用** `VITE_API_BASE_URL`。

### 3. 移动端（Capacitor 6）

```bash
cd greenway-vue
npm run build:mobile
npm run mobile:sync
npm run mobile:build:android
```

构建真机安装包前，先在 `src/mobile/services/api.js` 的 `getApiBaseUrl` 中设置后端地址。当前快照里写的是开发局域网地址（`10.26.171.159:3001`），请替换为可访问的后端 URL。

### 4. AI 模型

当前部署使用 **DeepSeek 4.1 Flash**。配置：

```env
SILICONFLOW_API_KEY=your_key
SILICONFLOW_API_URL=https://your-openai-compatible-endpoint/v1/chat/completions
AI_MODEL=<你的接口提供的模型 ID>
```

`AI_MODEL` 在 `greenway-backend/src/routes/ai.js` 运行时读取。`.env.example` 中自带的是旧的模板值，请覆盖为当前 DeepSeek 4.1 Flash 的模型 ID。

---

## 环境变量

### 后端（`greenway-backend/.env.local`）

| 变量 | 必需 | 说明 |
|---|---|---|
| `DB_HOST`、`DB_PORT`、`DB_NAME`、`DB_USER`、`DB_PASSWORD` | 是 | PostgreSQL 连接 |
| `PORT` | 否 | API 端口（默认 `3001`） |
| `JWT_SECRET` | **是** | JWT 签名密钥；务必设置为强随机值 |
| `SILICONFLOW_API_KEY` | 使用 AI 时 | 兼容 OpenAI 接口的 API Key |
| `SILICONFLOW_API_URL` | 使用 AI 时 | Chat Completions 接口地址 |
| `AI_MODEL` | 使用 AI 时 | 当前部署：**DeepSeek 4.1 Flash** |
| `AI_REQUEST_TIMEOUT` | 否 | 请求超时（毫秒，默认 `30000`） |
| `AI_MAX_TOKENS` | 否 | 最大回复 Token（默认 `1024`） |
| `AI_TEMPERATURE` | 否 | 采样温度（默认 `0.7`） |
| `SENSITIVE_WORDS` | 否 | 逗号分隔的额外敏感词 |
| `SENSITIVE_WORDS_DIR` | 否 | 自定义敏感词目录；默认 `敏感词汇表/` |

### 前端（`greenway-vue/.env.local`）

| 变量 | 说明 |
|---|---|
| `VITE_AMAP_KEY` | 高德 Key，用于天气及相关地图服务 |
| `VITE_BAIDU_MAP_KEY` | 百度地图 JS API Key，用于全景 |

运行时后端访问通过 Vite `/api` 代理；Capacitor 构建时请修改 `src/mobile/services/api.js`。

---

## 项目结构

```text
greenway-backend/
├── src/
│   ├── index.js                 # 健康检查、绿道、POI、瓦片代理
│   ├── auth.js                  # 注册/登录/管理员认证、用户、统计、日志
│   ├── db.js                    # PostgreSQL 连接池
│   ├── prompts/
│   │   └── system-prompt.js     # 意图路由提示词 + 绿道知识库
│   └── routes/
│       ├── ai.js                # AI 对话、会话历史、chat_logs
│       ├── comments.js          # 评论、回复、点赞、举报、审核数据
│       ├── adminAiStats.js      # 词云、趋势、最近提问
│       └── adminComments.js     # 审核、批量操作、永久删除、统计
├── scripts/                     # 数据库初始化、GeoJSON 导入、迁移、诊断
├── init-db.sql                  # 核心表结构 + PostGIS 索引
└── package.json

greenway-vue/
├── src/
│   ├── views/                   # 落地页、地图、17 个详情页、登录注册、管理后台
│   ├── components/              # MapViewer、MapToolbar、AIChatbot、WeatherCard、
│   │                            # BaiduPanoramaViewer、DesktopCommentsPanel
│   ├── mobile/                  # Capacitor 移动端页面、组件、composable、API
│   ├── stores/                  # 用户/管理员认证、主题
│   ├── router/                  # 桌面端 + 移动端路由与守卫
│   └── utils/                   # 地图辅助、主题、移动端优化
├── android/                     # Capacitor Android 工程
├── capacitor.config.json
└── vite.config.js
敏感词汇表/                       # 17 个评论过滤词库
screenshots/                     # README 截图
```

---

## API 概览

### 绿道、POI 与瓦片

| 方法 | 端点 | 说明 |
|---|---|---|
| `GET` | `/health` | 健康检查 |
| `GET` | `/api/greenways` | 绿道 FeatureCollection；支持 `?name=` 过滤 |
| `GET` | `/api/greenways/:id` | 绿道详情及其 POI |
| `POST` | `/api/greenways` | 创建/更新绿道（开发写入端点） |
| `POST` | `/api/greenways/:id/poi` | 为绿道新增 POI |
| `GET` | `/api/greenways/geojson/collection` | 导出 GeoJSON 集合 |
| `GET` | `/api/tiles/gaode` | 高德瓦片代理 |

### 认证与管理

| 方法 | 端点 | 说明 |
|---|---|---|
| `POST` | `/api/auth/register` | 用户注册 |
| `POST` | `/api/auth/login` | 用户登录 |
| `POST` | `/api/auth/admin/login` | 管理员登录 |
| `GET` | `/api/admin/users` | 用户列表（管理员，分页 / 筛选） |
| `GET/PUT/DELETE` | `/api/admin/users/:id` | 用户详情 / 修改 / 删除（管理员） |
| `PATCH` | `/api/admin/users/:id/status` | 启用 / 禁用用户（管理员） |
| `GET` | `/api/admin/stats` | 平台统计（管理员） |
| `GET` | `/api/admin/stats/trend?days=14` | 统计趋势（管理员） |
| `GET` | `/api/admin/logs` | 系统日志（管理员，分页 / 筛选） |

### AI 与分析

| 方法 | 端点 | 说明 |
|---|---|---|
| `POST` | `/api/ai/chat` | AI 助手对话 |
| `GET` | `/api/ai/context/:conversationId` | 获取内存中的会话历史 |
| `DELETE` | `/api/ai/context/:conversationId` | 清空内存中的会话历史 |
| `GET` | `/api/admin/ai-stats?days=7` | 词云 + 每日趋势（管理员） |
| `GET` | `/api/admin/ai-stats/recent` | 最近用户提问（管理员） |

### 评论与审核

| 方法 | 端点 | 说明 |
|---|---|---|
| `GET` | `/api/comments?greenwayId=...` | 分页可见评论 + 平均评分 |
| `GET` | `/api/comments/trail/:trailId` | 按 trail id 查询评论 |
| `GET` | `/api/comments/me` | 当前用户评论（需登录） |
| `GET` | `/api/comments/recent` | 最近评论 |
| `POST` | `/api/comments` | 发布评论 / 回复（需登录、敏感词检测、频率限制） |
| `POST` | `/api/comments/:id/report` | 举报评论（需登录） |
| `DELETE` | `/api/comments/:id` | 删除自己的评论（需登录） |
| `POST` / `DELETE` | `/api/comments/:id/like` | 点赞 / 取消点赞（需登录） |
| `GET` | `/api/admin/comments` | 审核列表（管理员） |
| `PATCH` | `/api/admin/comments/:id/status` | 设置 `pending` / `visible` / `hidden`（管理员） |
| `PATCH` | `/api/admin/comments/batch/status` | 批量状态修改（管理员） |
| `DELETE` | `/api/admin/comments/:id/permanent` | 永久删除（管理员） |
| `POST` | `/api/admin/comments/:id/permanent-delete` | 永久删除（管理员，POST 别名） |
| `DELETE` | `/api/admin/comments/batch/permanent` | 批量永久删除（管理员） |
| `POST` | `/api/admin/comments/batch/permanent-delete` | 批量永久删除（管理员，POST 别名） |
| `GET` | `/api/admin/comments/stats` | 评论统计 / 趋势（管理员） |

---

## 数据库

本仓库使用的核心表：

| 表 | 用途 |
|---|---|
| `greenways` | 17 条绿道记录，`geometry(LineString, 4326)`、长度、描述、位置、特色等 |
| `points_of_interest` | 关联绿道的 POI，`geometry(Point, 4326)` |
| `greenway_comments` | 评论 / 回复、1–5 星评分、审核状态、点赞数 |
| `greenway_comment_likes` | 用户–评论唯一点赞 |
| `greenway_comment_reports` | 用户举报（原因 / 详情），用户–评论唯一 |
| `chat_logs` | AI 对话分析用的用户提问日志（由 `npm run db:chat-logs` 创建） |
| `users` | 账号、角色、密码哈希、状态 |
| `system_logs` | 用户 / 管理员操作审计日志 |

**重要：** `init-db.sql` 和 `scripts/init-db.js` 只创建绿道、POI 和评论相关表，评论表外键引用 `users`；它们**不会**创建 `users` 和 `system_logs`。在全新数据库上执行 `npm run db:init` 前，请先从完整版数据库结构 / 备份创建这两张表。完整版仓库的 [docs/DATABASE.md](https://github.com/CalamityXeroc/Beijing-Greenway-GeoScene-Visualizer/blob/main/docs/DATABASE.md) 有完整表结构说明。

空间索引：

- `idx_greenways_geometry` — `greenways.geometry` 的 GiST 索引
- `idx_poi_geometry` — `points_of_interest.geometry` 的 GiST 索引
- `idx_poi_greenway_id` — POI 归属查询
- 评论相关索引：绿道、用户、父评论、状态 / 时间、点赞、举报。

---

## AI 助手

- **模型：** DeepSeek 4.1 Flash（当前部署）；模型 ID 通过 `AI_MODEL` 配置。
- **接口：** 兼容 OpenAI 的 Chat Completions 接口（`SILICONFLOW_API_URL`）；Key 在 `SILICONFLOW_API_KEY`。
- **意图路由：** `system-prompt.js` 在路线建议、平台操作指引、通用绿道问答三类提示词间选择。
- **会话：** 按 `conversationId` 在内存中保存最近 20 条消息；单条输入截断到 2,000 字；超时、Token 上限、温度均可配置。
- **日志：** 用户提问写入 `chat_logs`；管理后台据此生成词云、每日趋势和最近提问列表。
- **范围：** AI 助手是桌面端地图 / 详情页的辅助入口，不参与轻量版的评分逻辑（轻量版没有推荐 / 体检引擎）。
- **知识库：** 静态绿道知识在 `greenway-backend/src/prompts/system-prompt.js`；请与导入数据库的 17 条绿道保持一致。

---

## 移动端

- **技术栈：** Capacitor 6 + Vue 3 + Android（`appId: com.greenway.mobile`，`appName: 北京绿道系统`）。
- **入口：** 原生平台下 `/` 自动跳转到 `/mobile/discover`。
- **页面：** 发现、地图、列表（搜索 + 距离筛选）、详情、收藏、我的、我的评论、登录、注册、设置、网络诊断、隐私政策、用户协议、意见反馈、移动端管理（首页 / 用户 / 评论）。
- **设备能力：** Capacitor Geolocation（权限处理）、启动页、状态栏、移动端布局与底部导航。
- **后端地址：** `src/mobile/services/api.js` 在 Capacitor 模式下返回写死的开发局域网地址；构建 APK 前请替换为生产后端地址。
- **当前限制：** 收藏使用本地静态列表；反馈保存在 `localStorage`；移动端没有 AI 对话页面；管理端复用已登录且角色为 `admin` 的用户。Android 应用属于原型，不是生产级加固客户端。

---

## 安全与内容审核

- JWT 认证，24 小时过期；管理员 Token 存于 `localStorage`，启动时校验。
- `401` 响应自动清理管理员会话并跳转登录页。
- 密码使用 bcrypt 哈希。
- 参数化 SQL 查询。
- CORS：当前轻量版 `index.js` 使用 `origin: '*'`（开发默认值）；上线前请限制来源。
- 评论：内容长度限制、可选 1–5 星评分、频率限制、17 个词库敏感词拦截、审核状态、举报 / 点赞唯一约束。
- **生产注意事项：**
  - 务必设置强 `JWT_SECRET`；后端有开发用默认值。
  - 当前轻量版中 `POST /api/greenways`、`POST /api/greenways/:id/poi` 没有管理员中间件保护；对外暴露前请加鉴权。
  - 默认 `AI_MODEL` 回退值和 `.env.example` 仍保留旧模型值；请显式设置 `AI_MODEL`。
  - `CORS_ORIGIN`、`NODE_ENV`、`LOG_LEVEL` 只在模板中出现，当前轻量版后端并未读取；不要把生产加固寄托在它们上面。

---

## 轻量版与完整版对比

| 能力 | 轻量版（本仓库） | 完整版（GeoScene） |
|---|---|---|
| 地图引擎 | OpenLayers 8.2，2D | GeoScene JS SDK 4.33，2D/3D |
| 商业 GIS 许可 | 不需要 | 可选 GeoScene Server |
| 后端路由模块 | 5 个（auth + 4 个路由文件；绿道/POI/瓦片端点在 `index.js`） | 17 个（auth + 16 个路由文件） |
| 绿道详情页 | 17 个 | 17 个 |
| 深度学习功能画像 | — | 29,993 节点 / 2,827 格 / 1,474 段 |
| POI / 设施 | POI 表 + API；未内置 847 处数据 | 847 处设施 / 7 类 |
| 智能推荐 | — | ✅ |
| 体检 / 对比 | — | ✅ |
| 路径规划 / 最近入口 | — | ✅ |
| 可达圈 / 等时圈 | — | ✅ |
| 空间分析 | — | ✅ |
| 3D 飞行漫游 | — | ✅ |
| 百度全景 | ✅ | ✅ |
| 实时天气 | ✅ | ✅ |
| 评论 + 审核 | ✅ | ✅ |
| 收藏 / 反馈 / 热度 | 仅移动端本地演示 | ✅ 后端 + 管理分析 |
| AI 助手 + 对话分析 | ✅（对话助手） | ✅（助手 + 推荐 / 体检 / 对比解读） |
| 移动端 | Capacitor 6 原型 | Capacitor 6 + 原生定位插件 |
| 在线演示 | 本地运行 | <https://wandergreen.cn> |

---

## 范围与已知缺口

- **不包含数据：** 17 条绿道 GeoJSON、照片和受限数据集需另行提供。
- **全新数据库认证：** `db:init` 不创建 `users`、`system_logs`；请先导入完整版数据库结构 / 备份。
- **管理端日志页：** `/api/admin/logs` API 存在，但路由引用的桌面端 `AdminLogs.vue` 未包含在当前快照中；可使用 API 或自行补页面。
- **移动端原型：** Capacitor 后端地址写死；收藏 / 反馈仅本地；移动端没有 AI 页面。
- **AI 提示词知识库：** `system-prompt.js` 里仍包含更早的、范围更广的绿道列表；上线前请与数据库中的 17 条绿道对齐。
- **旧部署指南：** `部署指南.md` 是 2026 年 4 月的局域网 / 模拟器排障笔记，IP 和脚本已过时；请使用上面的“快速开始”。

---

## 竞赛与知识产权

本项目为 **2026 易智瑞杯中国大学生 GIS 软件开发竞赛**参赛作品，荣获 **应用开发组别·全国一等奖**（作品编号 **C186**，北京联合大学应用文理学院）。

- 🏆 **获奖：** 2026 易智瑞杯中国大学生 GIS 软件开发竞赛 · 应用开发组别 · **一等奖**
- 📄 **软件著作权**：已申请中华人民共和国软件著作权
- 📝 **论文**：正在投稿发表中
- ⚠️ **非商业声明：** 仅限教育、科研与竞赛展示使用；商业用途需事先取得作者书面授权。
- 引用或基于本项目二次开发，请注明出处。

## 许可证

MIT — 详见 [LICENSE](./LICENSE)。
