# Greenway Companion — OpenLayers Lite Edition

**Beijing Greenway System Visualizer**

![Vue](https://img.shields.io/badge/Vue-3.4-brightgreen.svg)
![OpenLayers](https://img.shields.io/badge/OpenLayers-8.2-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-blue.svg)
![PostGIS](https://img.shields.io/badge/PostGIS-3.3+-blue.svg)
![DeepSeek](https://img.shields.io/badge/AI-DeepSeek%204.1%20Flash-purple.svg)
![Capacitor](https://img.shields.io/badge/Capacitor-6-119eff.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

**English | [中文](./README_zh-CN.md)**

> [!IMPORTANT]
> **This repository is the OpenLayers Lite Edition of Greenway Companion (绿脉伴侣).**
> It is a lightweight 2D WebGIS implementation that runs without a commercial GIS license.
>
> The **GeoScene Full Edition** adds deep-learning greenway function profiles (29,993 nodes / 2,827 hex grids / 1,474 segments), smart recommendation, five-dimension health assessment, greenway comparison, real road-network routing, isochrone reachability, spatial analysis, 3D flyover, heat/feedback/favorites, and the full administrative analytics suite.
>
> 👉 **Full Edition:** <https://github.com/CalamityXeroc/Beijing-Greenway-GeoScene-Visualizer>
> 🌐 **Full Edition live demo:** <https://wandergreen.cn>

> [!NOTE]
> **Data is not bundled with this repository.** Beijing greenway GeoJSON, photos, and restricted datasets are not included. `npm run db:import` reads `greenway-vue/public/数据/绿道/*.geojson`; provide your own data or use the Full Edition dataset with permission. The repository ships the schema for greenways, POIs, comments, and AI logs; authentication/admin modules require the `users` and `system_logs` tables from the Full Edition schema (see [Database](#database)).

[English](./README.md) | **[中文](./README_zh-CN.md)**

---

## Project Overview

**Greenway Companion (OpenLayers Lite Edition)** is an interactive WebGIS for exploring Beijing's **17 major greenways**. It provides a fullscreen landing page, an OpenLayers 2D map, 17 greenway detail pages, GIS drawing/measurement tools, Baidu panorama, real-time weather, user comments, an AI assistant powered by **DeepSeek 4.1 Flash**, an admin console, and a Capacitor 6 Android app.

The Lite Edition focuses on:

- **Visualization and exploration**: map, greenway routes, administrative boundaries, layers, details, panorama, weather.
- **Basic GIS tools**: draw, measure, import GeoJSON, export PNG.
- **Community**: comments, ratings, replies, likes, reports, moderation.
- **AI**: intent-routed greenway assistant with multi-turn context and chat analytics.
- **Operations**: user management, comment moderation, AI chat analytics, platform statistics.
- **Mobile**: Capacitor 6 Android prototype sharing the same backend API.

It intentionally does **not** include the Full Edition's recommendation engine, health assessment, route planning, isochrone reachability, spatial analysis, 3D flyover, or the 847-facility / 29,993-node production datasets.

## The 17 Greenways

The Lite Edition ships 17 individual greenway detail routes. Route lengths are read from the imported `greenways` records; the Full Edition reports a total of about 1,248 km for the 17 greenways.

| # | Greenway (Chinese) | Theme |
|---|---|---|
| 1 | 温榆河 | Wenyu River waterfront ecological corridor |
| 2 | 环二环 | Second Ring Road urban greenway loop |
| 3 | 亮马河 | Liangma River business-district waterfront |
| 4 | 常营半马 | Changying half-marathon greenway |
| 5 | 昌平42 | Changping 42 km mountain cycling route |
| 6 | 丽都商圈 | Lido business-district leisure loop |
| 7 | 北运河 | North Canal heritage corridor |
| 8 | 南沙 | Nansha River southern ecological belt |
| 9 | 奥林匹克森林公园 | Olympic Forest Park greenway |
| 10 | 营城建都 | Yingcheng Jiandu historical heritage route |
| 11 | 三山五园 | Three Mountains and Five Gardens imperial gardens |
| 12 | 朝阳 | Chaoyang urban greenway |
| 13 | 北翼山水 | Northern mountain landscape greenway |
| 14 | 东翼大河 | Eastern river ecological corridor |
| 15 | 郊野休闲环 | Suburban leisure ring |
| 16 | 西翼山水 | Western mountain landscape greenway |
| 17 | 中心城滨水 | Central-city waterfront greenway |

---

## Screenshots

> Screenshots show the current Greenway Companion shared UI for the landing page, data overview, greenway list, comments, AI assistant, and mobile app; the Lite Edition's 2D map is rendered by OpenLayers.

| Landing Page | Data Overview |
|---|---|
| ![Landing Page](screenshots/1.jpg) | ![Data Overview](screenshots/2.jpg) |

| Greenway List | Comments |
|---|---|
| ![Greenway List](screenshots/3.jpg) | ![Comments](screenshots/4.jpg) |

| AI Assistant | Mobile App |
|---|---|
| ![AI Assistant](screenshots/5.jpg) | ![Mobile App](screenshots/6.jpg) |

---

## Core Features

| Feature | What it does |
|---|---|
| **Landing Page** | Six fullscreen sections, debounced wheel navigation, stats, featured greenways, and platform highlights. |
| **OpenLayers Map** | 2D map with Gaode tile proxy, greenway routes, administrative boundary, base-layer switching, dark map theme, and custom GeoJSON layers. |
| **17 Greenway Pages** | Individual detail pages for all 17 major Beijing greenways with attributes, description, panorama, weather, and comments. |
| **GIS Toolkit** | Draw points / lines / polygons with RGB colors, width, opacity, and dash styles; measure length and area; import GeoJSON; export the current view as PNG. |
| **Baidu Panorama** | Immersive street panorama for greenway viewpoints, with multiple viewpoints per greenway and panorama switching. |
| **Real-time Weather** | Amap weather widget (temperature, wind, humidity) with auto-refresh. |
| **AI Assistant** | Floating **DeepSeek 4.1 Flash** assistant on desktop map and detail pages; intent routing (route suggestion / platform tutorial / greenway Q&A), multi-turn context, and database logging. |
| **Comments** | Ratings (1–5), replies, likes, reports, pagination, average rating, "my comments", recent comments; comments enter moderation queue (`pending` / `visible` / `hidden`). |
| **Comment Moderation** | Admin console with filters, search, single/batch status updates, permanent delete, and comment statistics. |
| **Sensitive-word Filtering** | 17 lexicon files under `敏感词汇表/`; blocked comments are rejected before storage. |
| **Admin Console** | Dashboard and 14-day trend, user management, AI chat analytics (word cloud, daily trend, recent prompts), and comment moderation. |
| **Authentication** | User registration/login and admin login with JWT; admin JWT persisted in `localStorage`; `401` auto-clears the session. |
| **Day/Night Theme** | Site-wide theme auto-switches by Beijing time; admin pages support both themes. |
| **Mobile App** | Capacitor 6 Android shell with discover/map/list/detail/favorites/profile/my-comments/settings/feedback/privacy/agreement/diagnostics/admin views. See [Mobile App](#mobile-app) for current limitations. |
| **Performance UX** | Debounced wheel navigation, lazy loading, mobile optimization, double-click zoom disabling on mobile, and route/overview chunk splitting. |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Vue 3.4 + Vite 5 + Pinia 2 + Vue Router 4 |
| Map engine | OpenLayers 8.2 (2D); Gaode tiles via backend proxy |
| Charts / NLP | ECharts 6 + vue-echarts 8 + echarts-wordcloud + `segment` Chinese tokenizer |
| Backend | Node.js 18+ + Express 4.18 + `pg` + JWT + bcryptjs |
| Database | PostgreSQL 14+ + PostGIS 3.3+ (tested with PostgreSQL 18 / PostGIS 3.5) |
| AI | **DeepSeek 4.1 Flash** via an OpenAI-compatible endpoint; model configurable through `AI_MODEL` |
| Mobile | Capacitor 6 + Android; Geolocation / Camera / StatusBar plugins |
| Map services | Amap weather API, Baidu panorama API, Gaode tile proxy |
| Data format | GeoJSON, `SRID 4326`, PostGIS GiST indexes |
| Auth / safety | JWT, bcrypt, 17 sensitive-word lexicons, comment rate limiting |

---

## Quick Start

### Prerequisites

- Node.js **18+** and npm
- PostgreSQL **14+** with PostGIS **3.3+**
- Optional: Amap key (weather), Baidu Map JS API key (panorama), an OpenAI-compatible AI endpoint and key

### 1. Backend

```bash
cd greenway-backend
cp .env.example .env.local
# Edit .env.local: DB_*, JWT_SECRET, SILICONFLOW_API_KEY,
# SILICONFLOW_API_URL, AI_MODEL, etc.
npm install

# Prepare the database first:
#   - create the `greenway` database and enable PostGIS
#   - create `users` and `system_logs` from the Full Edition schema/dump
#     (the Lite `db:init` creates greenways, POIs and comment tables,
#      and comment tables reference `users`)
npm run db:init
npm run db:chat-logs          # creates chat_logs for AI analytics
npm run dev                   # http://localhost:3001
```

`npm run db:import` expects GeoJSON files in `greenway-vue/public/数据/绿道/*.geojson`:

```bash
# after placing the GeoJSON files
npm run db:import
```

Useful scripts:

| Script | Purpose |
|---|---|
| `npm run dev` | Start backend with file watch |
| `npm start` | Start backend in production mode |
| `npm run db:init` | Create core tables and spatial indexes |
| `npm run db:chat-logs` | Create `chat_logs` |
| `npm run db:import` | Import greenway GeoJSON |
| `npm run db:migrate-comments-web` | Migrate an existing database to comment tables |
| `npm run check` | Validate environment configuration |

### 2. Frontend

```bash
cd greenway-vue
cp .env.example .env.local
# Required for weather/panorama:
#   VITE_AMAP_KEY=...
#   VITE_BAIDU_MAP_KEY=...
npm install
npm run dev                   # http://localhost:5173
```

The Vite dev server proxies `/api` to `http://localhost:3001` (see `vite.config.js`). If the backend is on another host, update the proxy target. `VITE_API_BASE_URL` is **not used** by the runtime code in this snapshot.

### 3. Mobile (Capacitor 6)

```bash
cd greenway-vue
npm run build:mobile
npm run mobile:sync
npm run mobile:build:android
```

Before building for a device, set the backend address in `src/mobile/services/api.js` (`getApiBaseUrl`). The current snapshot contains a development LAN address there (`10.26.171.159:3001`); replace it with your reachable backend URL.

### 4. AI model

The current deployment uses **DeepSeek 4.1 Flash**. Configure:

```env
SILICONFLOW_API_KEY=your_key
SILICONFLOW_API_URL=https://your-openai-compatible-endpoint/v1/chat/completions
AI_MODEL=<the exact model id provided by your endpoint>
```

`AI_MODEL` is read at runtime by `greenway-backend/src/routes/ai.js`. The value shipped in `.env.example` is a legacy template; override it with the current DeepSeek 4.1 Flash model id.

---

## Environment Variables

### Backend (`greenway-backend/.env.local`)

| Variable | Required | Description |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Yes | PostgreSQL connection |
| `PORT` | No | API port (default `3001`) |
| `JWT_SECRET` | **Yes** | JWT signing secret; set a strong value |
| `SILICONFLOW_API_KEY` | For AI | API key for the OpenAI-compatible endpoint |
| `SILICONFLOW_API_URL` | For AI | Chat-completions endpoint |
| `AI_MODEL` | For AI | Current deployment: **DeepSeek 4.1 Flash** |
| `AI_REQUEST_TIMEOUT` | No | Request timeout in ms (default `30000`) |
| `AI_MAX_TOKENS` | No | Max response tokens (default `1024`) |
| `AI_TEMPERATURE` | No | Sampling temperature (default `0.7`) |
| `SENSITIVE_WORDS` | No | Comma-separated extra sensitive words |
| `SENSITIVE_WORDS_DIR` | No | Custom sensitive-word directory; defaults to `敏感词汇表/` |

### Frontend (`greenway-vue/.env.local`)

| Variable | Description |
|---|---|
| `VITE_AMAP_KEY` | Amap key for weather and related map services |
| `VITE_BAIDU_MAP_KEY` | Baidu Map JS API key for the panorama viewer |

Runtime backend access uses the Vite `/api` proxy; for Capacitor builds, edit `src/mobile/services/api.js`.

---

## Project Structure

```text
greenway-backend/
├── src/
│   ├── index.js                 # health, greenways, POIs, tile proxy
│   ├── auth.js                  # register/login/admin auth, users, stats, logs
│   ├── db.js                    # PostgreSQL pool
│   ├── prompts/
│   │   └── system-prompt.js     # intent-routed AI prompts + greenway knowledge
│   └── routes/
│       ├── ai.js                # AI chat, conversation history, chat_logs
│       ├── comments.js          # comments, replies, likes, reports, moderation data
│       ├── adminAiStats.js      # word cloud, trend, recent prompts
│       └── adminComments.js     # moderation, batch actions, permanent delete, stats
├── scripts/                     # db init, GeoJSON import, migrations, diagnostics
├── init-db.sql                  # core schema + PostGIS indexes
└── package.json

greenway-vue/
├── src/
│   ├── views/                   # landing, map, 17 details, login/register, admin
│   ├── components/              # MapViewer, MapToolbar, AIChatbot, WeatherCard,
│   │                            # BaiduPanoramaViewer, DesktopCommentsPanel
│   ├── mobile/                  # Capacitor Android views, components, composables, API
│   ├── stores/                  # user/admin auth, theme
│   ├── router/                  # desktop + mobile routes + guards
│   └── utils/                   # map helpers, theme, mobile optimization
├── android/                     # Capacitor Android project
├── capacitor.config.json
└── vite.config.js
敏感词汇表/                       # 17 comment-filter lexicons
screenshots/                     # README screenshots
```

---

## API Overview

### Greenways, POIs and tiles

| Method | Endpoint | Notes |
|---|---|---|
| `GET` | `/health` | Service health check |
| `GET` | `/api/greenways` | Greenway FeatureCollection; optional `?name=` filter |
| `GET` | `/api/greenways/:id` | Greenway detail plus its POIs |
| `POST` | `/api/greenways` | Create/update greenway (development write endpoint) |
| `POST` | `/api/greenways/:id/poi` | Add a POI to a greenway |
| `GET` | `/api/greenways/geojson/collection` | GeoJSON collection export |
| `GET` | `/api/tiles/gaode` | Gaode tile proxy |

### Authentication and admin

| Method | Endpoint | Notes |
|---|---|---|
| `POST` | `/api/auth/register` | User registration |
| `POST` | `/api/auth/login` | User login |
| `POST` | `/api/auth/admin/login` | Administrator login |
| `GET` | `/api/admin/users` | User list (admin, paginated/filterable) |
| `GET/PUT/DELETE` | `/api/admin/users/:id` | User detail/update/delete (admin) |
| `PATCH` | `/api/admin/users/:id/status` | Enable/disable user (admin) |
| `GET` | `/api/admin/stats` | Platform statistics (admin) |
| `GET` | `/api/admin/stats/trend?days=14` | Statistics trend (admin) |
| `GET` | `/api/admin/logs` | System logs, paginated/filterable (admin) |

### AI and analytics

| Method | Endpoint | Notes |
|---|---|---|
| `POST` | `/api/ai/chat` | Chat with the AI assistant |
| `GET` | `/api/ai/context/:conversationId` | Get in-memory conversation history |
| `DELETE` | `/api/ai/context/:conversationId` | Clear in-memory conversation history |
| `GET` | `/api/admin/ai-stats?days=7` | Word cloud + daily trend (admin) |
| `GET` | `/api/admin/ai-stats/recent` | Recent user prompts (admin) |

### Comments and moderation

| Method | Endpoint | Notes |
|---|---|---|
| `GET` | `/api/comments?greenwayId=...` | Paginated visible comments + average rating |
| `GET` | `/api/comments/trail/:trailId` | Comments by trail id |
| `GET` | `/api/comments/me` | Current user's comments (auth) |
| `GET` | `/api/comments/recent` | Recent comments |
| `POST` | `/api/comments` | Create comment/reply (auth, sensitive-word check, rate limit) |
| `POST` | `/api/comments/:id/report` | Report a comment (auth) |
| `DELETE` | `/api/comments/:id` | Delete own comment (auth) |
| `POST` / `DELETE` | `/api/comments/:id/like` | Like/unlike a comment (auth) |
| `GET` | `/api/admin/comments` | Moderation list (admin) |
| `PATCH` | `/api/admin/comments/:id/status` | Set `pending` / `visible` / `hidden` (admin) |
| `PATCH` | `/api/admin/comments/batch/status` | Batch status update (admin) |
| `DELETE` | `/api/admin/comments/:id/permanent` | Permanent delete (admin) |
| `POST` | `/api/admin/comments/:id/permanent-delete` | Permanent delete (admin, POST alias) |
| `DELETE` | `/api/admin/comments/batch/permanent` | Batch permanent delete (admin) |
| `POST` | `/api/admin/comments/batch/permanent-delete` | Batch permanent delete (admin, POST alias) |
| `GET` | `/api/admin/comments/stats` | Comment statistics/trend (admin) |

---

## Database

Core tables used by this repository:

| Table | Purpose |
|---|---|
| `greenways` | 17 greenway records with `geometry(LineString, 4326)`, length, description, location, features |
| `points_of_interest` | POIs linked to a greenway with `geometry(Point, 4326)` |
| `greenway_comments` | Comments/replies, 1–5 rating, moderation status, like count |
| `greenway_comment_likes` | Unique user–comment likes |
| `greenway_comment_reports` | User reports (reason/detail), unique per user/comment |
| `chat_logs` | User prompts for AI analytics (created by `npm run db:chat-logs`) |
| `users` | Accounts, roles, password hashes, status |
| `system_logs` | Admin/user action audit trail |

**IMPORTANT:** `init-db.sql` and `scripts/init-db.js` create the greenway, POI, and comment tables, and the comment tables reference `users`. They do **not** create `users` or `system_logs`. Before running `npm run db:init` on a fresh database, create those two tables from the Full Edition schema/dump. The Full Edition repository documents the complete schema in [docs/DATABASE.md](https://github.com/CalamityXeroc/Beijing-Greenway-GeoScene-Visualizer/blob/main/docs/DATABASE.md).

Spatial indexes:

- `idx_greenways_geometry` — GiST on `greenways.geometry`
- `idx_poi_geometry` — GiST on `points_of_interest.geometry`
- `idx_poi_greenway_id` — POI ownership lookup
- Comment indexes on greenway, user, parent comment, status/created time, likes, and reports.

---

## AI Assistant

- **Model:** DeepSeek 4.1 Flash (current deployment); model id configured via `AI_MODEL`.
- **Endpoint:** OpenAI-compatible chat-completions endpoint (`SILICONFLOW_API_URL`); key in `SILICONFLOW_API_KEY`.
- **Intent routing:** `system-prompt.js` selects among route recommendation, platform tutorial, and general greenway Q&A prompts.
- **Conversation:** in-memory history per `conversationId`, up to 20 recent messages; input is trimmed to 2,000 characters; timeout, token limit, and temperature are configurable.
- **Logging:** user prompts are written to `chat_logs`; the admin console aggregates them into word clouds, daily trends, and recent-prompt lists.
- **Scope:** the AI assistant is a desktop map/detail-page helper. It is not part of the Lite scoring logic (the Lite Edition has no recommendation/assessment engine).
- **Knowledge base:** the static greenway knowledge is in `greenway-backend/src/prompts/system-prompt.js`; keep it aligned with the 17 greenways in your imported database.

---

## Mobile App

- **Stack:** Capacitor 6 + Vue 3 + Android (`appId: com.greenway.mobile`, `appName: 北京绿道系统`).
- **Entry:** on native platforms, `/` redirects to `/mobile/discover`.
- **Screens:** discover, map, list (search + distance filter), detail, favorites, profile, my comments, login, register, settings, diagnostics, privacy, agreement, feedback, mobile admin home/users/comments.
- **Device features:** Capacitor Geolocation (permission handling), splash screen, status bar, and mobile-specific layout/navigation.
- **Backend URL:** `src/mobile/services/api.js` returns a hard-coded development LAN URL in Capacitor mode. Replace it with your production backend before building the APK.
- **Current limitations:** Favorites uses a small static local list; Feedback is stored in `localStorage`; the mobile app has no AI chat view; admin screens reuse the logged-in user with role `admin`. Treat the Android app as a prototype, not a hardened production client.

---

## Security and Moderation

- JWT authentication with 24-hour expiry; admin token stored in `localStorage` and validated on startup.
- `401` responses clear the admin session and redirect to the login page.
- Passwords hashed with bcrypt.
- Parameterized SQL queries.
- CORS: the current Lite `index.js` uses `origin: '*'` (development default); restrict origins before production.
- Comments: content length limit, optional 1–5 rating, rate limiting, sensitive-word interception from 17 lexicon files, moderation status, report/like uniqueness constraints.
- **Production notes:**
  - Always set a strong `JWT_SECRET`; the backend has a development fallback.
  - The greenway/POI write endpoints (`POST /api/greenways`, `POST /api/greenways/:id/poi`) are not protected by admin middleware in this Lite snapshot; protect them before exposing the service.
  - The default `AI_MODEL` fallback and `.env.example` still contain legacy model values; set `AI_MODEL` explicitly.
  - `CORS_ORIGIN`, `NODE_ENV`, and `LOG_LEVEL` exist in the template but are not read by the current Lite backend; do not rely on them for production hardening.

---

## Lite Edition vs Full Edition

| Capability | Lite (this repository) | Full Edition (GeoScene) |
|---|---|---|
| Map engine | OpenLayers 8.2, 2D | GeoScene JS SDK 4.33, 2D/3D |
| Commercial GIS license | None required | GeoScene Server optional |
| Backend route modules | 5 (auth + 4 route files; greenway/POI/tile endpoints live in `index.js`) | 17 (auth + 16 route files) |
| Greenway detail pages | 17 | 17 |
| Deep-learning profiles | — | 29,993 nodes / 2,827 hex grids / 1,474 segments |
| POIs / facilities | POI schema + API; no 847-facility dataset bundled | 847 facilities / 7 classes |
| Smart recommendation | — | ✅ |
| Health assessment / comparison | — | ✅ |
| Route planning / nearest entrance | — | ✅ |
| Isochrone reachability | — | ✅ |
| Spatial analysis | — | ✅ |
| 3D flyover | — | ✅ |
| Baidu panorama | ✅ | ✅ |
| Real-time weather | ✅ | ✅ |
| Comments + moderation | ✅ | ✅ |
| Favorites / feedback / heat index | Mobile local demo only | ✅ backend + admin analytics |
| AI assistant + chat analytics | ✅ (chat assistant) | ✅ (assistant + recommendation/assessment/compare interpretation) |
| Mobile | Capacitor 6 prototype | Capacitor 6 + native location plugin |
| Live demo | Run locally | <https://wandergreen.cn> |

---

## Scope and Known Gaps

- **No bundled data:** 17 greenway GeoJSON, photos, and restricted datasets must be supplied separately.
- **Fresh-database auth:** `users` and `system_logs` are not created by `db:init`; import the Full Edition schema/dump first.
- **Admin log view:** the `/api/admin/logs` API exists, but the desktop `AdminLogs.vue` view referenced by the router is not included in this snapshot. Use the API or add the view.
- **Mobile prototype:** the Capacitor backend address is hard-coded; favorites/feedback are local-only; no mobile AI view.
- **AI prompt knowledge:** `system-prompt.js` contains a broader legacy greenway list; reconcile it with the 17 records in your database before production.
- **Legacy deployment guide:** `部署指南.md` is an old LAN/emulator troubleshooting note (April 2026) with outdated IPs/scripts; use the Quick Start above instead.

---

## Competition and Intellectual Property

This project is an entry to the **2026 Esri Cup China University Student GIS Software Development Competition** and was awarded the **National First Prize in the Application Development Track** (Entry No. **C186**, College of Applied Arts and Science, Beijing Union University).

- 🏆 **Award:** 2026 Esri Cup China University Student GIS Software Development Competition — Application Development Track — **First Prize**
- 📄 **Software Copyright:** Registered in the People's Republic of China
- 📝 **Paper:** Under review for publication
- ⚠️ **Non-commercial notice:** Provided for education, research, and competition demonstration. Commercial use requires prior written authorization from the authors.
- Attribution is required for citations or derivative works.

## License

MIT — see [LICENSE](./LICENSE) for details.
