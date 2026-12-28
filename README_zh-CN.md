# 北京绿道系统可视化平台

![Vue](https://img.shields.io/badge/Vue-3.4.0-brightgreen.svg)
![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-blue.svg)
![OpenLayers](https://img.shields.io/badge/OpenLayers-8.2-blue.svg)
![DeepSeek](https://img.shields.io/badge/AI-DeepSeek%20V3.2-purple.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

基于 Vue 3 + OpenLayers + PostgreSQL/PostGIS 的现代 WebGIS 平台，交互式探索北京绿道网络。

> [!IMPORTANT]
> ## 想找完整版？
>
> 本仓库是**轻量版**（OpenLayers 实现）—— **无需商业 GIS 许可**，clone 即可运行。
>
> **完整版**（GeoScene 实现）额外包含 13 个模块：深度学习功能画像（29,993 节点）、智能推荐、绿道体检评估、空间分析、路径规划、可达圈分析、3D 飞行漫游等。
>
> **完整版地址：** https://github.com/CalamityXeroc/Beijing-Greenway-GeoScene-Visualizer
>
> | 维度 | 本仓库（轻量版） | 完整版 |
> |---|---|---|
> | 地图引擎 | OpenLayers 8.2 | GeoScene JS SDK 4.33 |
> | 商业许可 | **无需** | GeoScene Server 可选 |
> | 后端路由 | 4 个 | **17 个** |
> | 深度学习画像 / 智能推荐 / 体检评估 | 无 | 有 |
> | 路径规划 / 可达圈 / 空间分析 | 无 | 有 |
> | 3D 漫游 / 全景 | 无 | 有 |
> | AI 助手 + 对话分析 | 有 | 有 |


目前正在全力投入于易智睿杯中国大学生GIS软件开发竞赛，更新暂时暂停~

**[English](./README.md) | [中文](./README_zh-CN.md)**

> ⚡ **快速开始？** 请查看 [**部署指南.md**](./部署指南.md) — 5 分钟内部署完整系统（包含 PostgreSQL、Node.js 配置步骤）

---

##  功能截图


![落地页](示例图片/1.png)


![地图总览](示例图片/2.png)


![绿道详情](示例图片/3.png)


![GIS 工具](示例图片/4.png)


![管理后台](示例图片/5.png)


![移动端](示例图片/6.png)

---

##  项目简介

交互式可视化 **17 条北京主要绿道**，集成全屏落地页、OpenLayers 交互地图、GIS 工具集、实时天气、全景街景、管理后台、用户认证及 Capacitor 移动端应用。

-  17 条完整绿道路线
-  Vue 3 + OpenLayers 8 前端
-  Node.js + Express REST API 后端
-  PostgreSQL + PostGIS 地理数据库
-  全屏落地页，防抖鼠标滚轮六屏切换（0.6s 过渡动画）
-  图层控制集成到顶部导航栏下拉菜单
-  管理后台 JWT 认证（localStorage 持久化，仅主动注销才清除）
-  前台导航栏显示管理员登录状态
-  绘图工具 RGB 调色板（点 / 线 / 面均支持自定义颜色）
-  地图画布导出为 PNG 图片
-  地图界面"返回主界面"快捷按钮
-  用户注册与登录系统
-  绿道详情页评论系统（桌面评论面板，评分可选）
-  管理后台评论管理（`/admin/comments`）：支持筛选、单条处理与批量处理
-  评论敏感词拦截：命中敏感词直接禁止发布并提示
- 全站昼夜主题（按北京时间自动切换），管理后台双主题完整适配
-  **AI 助手（绿道小助手）**：基于 DeepSeek V3.2，，支持路线推荐、操作指引、绿道知识问答，对话自动写入数据库
-  **管理员 AI 对话分析：** 词云 + 每日趋势折线图 + 最近提问记录，支持昼夜主题自动切换（ECharts + echarts-wordcloud，中文分词使用 `segment` 库）
-  Capacitor 移动端应用（试验阶段）

---

##  快速开始

### 一键启动（Windows）
```bash
.\启动完整系统.bat
```
自动打开两个终端：后端监听 **3001** 端口，前端监听 **5173** 端口。

### 手动启动

**后端：**
```bash
cd greenway-backend
npm install
npm run db:init         # 初始化 PostgreSQL + PostGIS 表结构
npm run db:chat-logs   # 创建 AI 对话日志表
npm run dev            # http://localhost:3001
```

**前端（新终端）：**
```bash
cd greenway-vue
npm install
npm run dev       # http://localhost:5173
```

---

##  核心功能

| 功能 | 描述 |
|------|------|
|  **落地页** | 防抖鼠标滚轮六屏全屏切换，0.6s 平滑过渡动画 |
|  **交互式地图** | OpenLayers 多图层高性能渲染，自定义深色瓦片 |
|  **GIS 工具集** | 绘图（支持 RGB 调色板）、测量、导入 GeoJSON、基础图层切换 |
|  **地图导出** | 将当前地图视图导出为 PNG 图片 |
|  **17 条绿道** | 每条均有独立详情页、属性信息和全景街景 |
|  **实时天气** | 可拖动天气组件（高德地图 API） |
|  **AI 助手** | 地图页浮窗，DeepSeek V3.2 驱动，对话写入数据库 |
|  **AI 对话分析** | 管理员：词云 + 折线图 + 最近提问，昼夜主题自动切换 |
|  **昼夜主题** | 全站昼夜配色，按北京时间自动切换；管理后台双主题完整适配 |
|  **管理后台** | JWT 认证（localStorage 持久化）、数据概览、用户管理、系统日志 |
|  **评论系统** | 绿道详情页评论发布，支持可选评分与点赞交互 |
|  **评论管理系统** | 管理端支持评论筛选、状态处理、批量审核/下架 |
|  **内容安全** | 评论发布前执行敏感词检测，命中即拦截 |
|  **用户系统** | 公众用户注册与登录 |
|  **移动端** | Capacitor + Vue 3，原生平台自动跳转移动端布局 |

---

##  项目结构

```
 greenway-backend/           # Node.js + Express + 数据库
    src/
       index.js            # API 入口
       db.js               # PostgreSQL 连接池
       routes/
          ai.js            # DeepSeek 对话 API + 对话日志入库
          adminAiStats.js  # 管理员 AI 分析（词云 & 趋势）
    scripts/
       add-chat-logs-table.js  # 数据库迁移脚本
       ...                     # 数据库初始化与导入工具
    init-db.sql             # 表结构 + PostGIS 初始化

 greenway-vue/               # Vue 3 前端（Vite）
    src/
       views/
          LandingPage.vue          # /   首页落地页
          GreenwayOverview.vue     # /map  主地图页
          *Detail.vue              # /wenyu  /zhongxincheng（17个详情页）
          UserLogin.vue            # /login
          UserRegister.vue         # /register
          admin/                   # /admin/*（权限保护）
              aistats/AiChatStats.vue  # AI 对话分析看板
       components/
          TopNavbar.vue            # 顶部导航 + 图层下拉菜单
          MapViewer.vue            # OpenLayers 地图封装
          MapToolbar.vue           # GIS 工具（绘图/测量/图层）
          WeatherCard.vue          # 可拖动天气组件
          PanoramaViewer.vue       # 全景街景查看器
          AIChatbot.vue             # AI 浮窗（仅地图页显示）
       stores/
          adminAuth.js             # 管理员 Auth（JWT，localStorage）
          userAuth.js              # 前台用户 Auth
       router/index.js              # 路由配置 + 导航守卫
    public/数据/                     # GeoJSON 几何数据文件

 示例图片/                   # 项目截图（本文档引用）
 README.md                   # 英文文档
 README_zh-CN.md             # 中文文档（本文件）
 启动完整系统.bat            # 一键启动脚本（Windows）
```

---

##  路由总览

| 路径 | 组件 | 说明 |
|------|------|------|
| `/` | LandingPage | 全屏落地页 |
| `/map` | GreenwayOverview | 主交互地图 |
| `/wenyu` | WenyuDetail | 温榆河绿道详情 |
| `/huanerhuan` | HuanerhuanDetail | 环二环城市绿道详情 |
| `/liangmahe` | LiangmaheDetail | 亮马河绿道详情 |
| `/changying` | ChangyingDetail | 常营半马绿道详情 |
| `/changping42` | Changping42Detail | 昌平42绿道详情 |
| `/lidu` | LiduDetail | 丽都商圈绿道详情 |
| `/beiyunhe` | BeiyunheDetail | 北运河绿道详情 |
| `/nansha` | NanshaDetail | 南沙绿道详情 |
| `/aosen` | AosenDetail | 奥森绿道详情 |
| `/yingcheng` | YingchengDetail | 营城建都绿道详情 |
| `/sanshan` | SanshanDetail | 三山五园绿道详情 |
| `/chaoyang` | ChaoyangDetail | 朝阳绿道详情 |
| `/beiyi` | BeiyiDetail | 北翼山水绿道详情 |
| `/dongyi` | DongyiDetail | 东翼大河绿道详情 |
| `/jiaoye` | JiaoyeDetail | 郊野休闲环绿道详情 |
| `/xiyi` | XiyiDetail | 西翼山水绿道详情 |
| `/zhongxincheng` | ZhongxinchengDetail | 中心城滨水绿道详情 |
| `/login` | UserLogin | 用户登录 |
| `/register` | UserRegister | 用户注册 |
| `/admin/login` | AdminLogin | 管理员登录 |
| `/admin/dashboard` | AdminDashboard | 数据概览 *（需登录）* |
| `/admin/users` | AdminUsers | 用户管理 *（需登录）* |
| `/admin/logs` | AdminLogs | 系统日志 *（需登录）* |
| `/admin/ai-stats` | AiChatStats | AI 对话分析 *（需登录）* |
| `/admin/comments` | AdminComments | 评论管理 *（需登录）* |
| `/mobile/*` | MobileLayout | 移动端布局（Capacitor） |

---

##  17 条绿道

| # | 名称 | 长度 | 特色 |
|----|------|------|------|
| 1 | 温榆河绿道 | 108 km | 滨水生态廊道 |
| 2 | 环二环城市绿道 | 87 km | 城市绿道环线 |
| 3 | 亮马河绿道 | 5.5 km | 商务区滨水绿道 |
| 4 | 常营半马绿道 | 21 km | 半马赛道级绿道 |
| 5 | 昌平42绿道 | 42 km | 全马长度山地绿道 |
| 6 | 丽都商圈绿道 | 6.8 km | 商圈休闲绿道 |
| 7 | 北运河绿道 | 36 km | 运河沿线绿道 |
| 8 | 南沙绿道 | 15 km | 南部生态绿廊 |
| 9 | 奥林匹克森林公园绿道 | 23 km | 奥森公园环绕绿道 |
| 10 | 营城建都绿道 | 42 km | 历史文化遗址绿道 |
| 11 | 三山五园绿道 |  | 皇家园林景观绿道 |
| 12 | 朝阳绿道 |  | 朝阳北部绿道环 |
| 13 | 北翼山水绿道 | 174 km | 北部山区生态绿道 |
| 14 | 东翼大河绿道 | 328 km | 东部河系生态廊道 |
| 15 | 郊野休闲环绿道 | 109 km | 郊野公园休闲环线 |
| 16 | 西翼山水绿道 | 160 km | 西部山水风景绿道 |
| 17 | 中心城滨水绿道 | 125 km | 中心城区滨水绿道 |

---

##  API 端点

```http
GET /api/greenways              # 获取所有绿道列表
GET /api/greenways?name=温榆河  # 按名称筛选，返回 GeoJSON FeatureCollection
POST /api/ai/chat               # AI 对话（DeepSeek V3.2）
DELETE /api/ai/context/:id      # 清除对话历史
POST /api/comments              # 发布评论（含敏感词检测、可选评分）
GET /api/comments               # 按绿道查询评论

# 管理员接口（需 Bearer JWT）
GET /api/admin/ai-stats?days=7  # 词云 + 每日趋势，支持 7/14/30 天
GET /api/admin/ai-stats/recent  # 最近原始提问记录
GET /api/admin/comments         # 评论列表（支持筛选/分页）
PATCH /api/admin/comments/:id/status      # 单条评论状态更新
PATCH /api/admin/comments/batch/status    # 批量评论状态更新
```

```bash
curl "http://localhost:3001/api/greenways?name=南沙"
```

---

##  数据库结构

```sql
CREATE TABLE greenways (
  id                SERIAL PRIMARY KEY,
  name              VARCHAR(100) NOT NULL,
  total_length      DECIMAL(10, 2),
  coverage_area     VARCHAR(255),
  construction_area DECIMAL(10, 2),
  features          TEXT,
  description       TEXT,
  geometry          geometry(MultiLineString, 4326),
  created_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

- **几何类型：** `MultiLineString`，保留独立线段，避免错误连接
- **坐标系：** SRID 4326（WGS 84 标准）
- **数据序列化：** PostGIS `ST_AsGeoJSON()` 输出 GeoJSON 格式

---

##  环境变量配置

**后端（`greenway-backend/.env.local`）**
```env
DB_HOST=localhost
DB_NAME=greenway
DB_USER=postgres
DB_PASSWORD=your_password
PORT=3001
JWT_SECRET=your_jwt_secret
DEEPSEEK_API_KEY=your_deepseek_api_key
```

**前端（`greenway-vue/.env.local`）**
```env
VITE_AMAP_KEY=your_amap_key
VITE_BAIDU_MAP_KEY=your_baidu_key
VITE_API_BASE=http://localhost:3001
```

---

##  设计系统

| 设计标记 | 颜色值 | 用途 |
|---------|--------|------|
| 主背景 | `#060d14` | 全局深色底色 |
| 主题绿 | `#2E7D32` / `#4CAF50` | 按钮、强调色 |
| 高亮绿 | `#69F0AE` | 激活/悬停状态 |
| 柔和绿 | `#A5D6A7` | 次要文字 |
| 边界蓝 | `#1565C0` | 地图市界图层 |

---

##  安全机制

- 管理员 JWT 令牌存储于 **localStorage**（页面刷新、切换标签页均保持登录，仅主动注销或服务端 401 才清除）
- Vue Router 导航守卫强制校验 `requiresAdmin` 元数据
- 401 响应自动清除会话并跳转至管理员登录页
- 所有数据库查询使用参数化语句，防止 SQL 注入
- CORS 仅开发环境开启

---

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端框架 | Vue 3.4 + Vite 5 + Pinia |
| 地图引擎 | OpenLayers 8.2 |
| 图表 / 词云 | ECharts 6 + echarts-wordcloud + vue-echarts |
| AI 模型 | DeepSeek V3.2（REST API） |
| 中文分词 | segment（纯 JS 分词库） |
| 后端 | Node.js 18+ + Express 4.18 |
| 数据库 | PostgreSQL 14+ + PostGIS 3.3+ |
| 移动端 | Capacitor 5 |
| 数据格式 | GeoJSON + MultiLineString（SRID 4326） |

---

##  数据流转

```
GeoJSON 文件
    
import-geometry.js（脚本导入）
    
PostgreSQL + PostGIS
    
ST_AsGeoJSON()
    
/api/greenways 接口
    
Vue 3 组件（GreenwayOverview / *Detail）
    
OpenLayers MapViewer
    
浏览器渲染
```

---

##  竞赛与知识产权

本项目为 **2026 易智瑞杯中国大学生 GIS 软件开发竞赛**参赛作品，荣获 **应用开发组别·全国一等奖**（作品编号 **C186**，北京联合大学应用文理学院）。

-  🏆 **获奖**：2026 易智瑞杯中国大学生 GIS 软件开发竞赛 · 应用开发组别 · **一等奖**
-  📄 **软件著作权**：已申请中华人民共和国软件著作权
-  📝 **论文**：正在投稿发表中
-  ⚠️ **严禁商业用途**：仅限教育、科研与竞赛展示使用，未经作者书面授权禁止任何商业用途
-  引用或基于本项目二次开发，请注明出处

##  许可证

MIT  详见 LICENSE 文件

---

**用❤为北京城市绿道而开发**
