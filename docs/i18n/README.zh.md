<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 2def17899d32 -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / map-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/map-web" />
  <meta itemprop="programmingLanguage" content="Vite 8.3.5, MapLibre GL JS 6.16.0, Three.js 0.186.1 (FBXLoader), Nginx Alpine, Docker Compose" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7)：** [English](https://github.com/WORLD-OF-METARANG/map-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`3d-spatial-unity` · `REPO-017`):** 面向 **梅塔朗元宇宙世界 (MetaRang)** 的独立国家 3D GIS 地图前端（`map.metarang.com`），基于 **MapLibre GL JS `6.16.0`** 与 **Three.js `0.186.1`** 构建（`21` 个受管文件、`481` 行源码与配置、`18` 个 AST 索引符号）。内置本地 93 图层 Positron v8 矢量样式（`public/styleMap.json`）、16 图层 OpenMapTiles TileJSON（`public/tile.json`，`z0..z14`）、本地打包的 MapLibre Web Worker（`maplibre-gl-worker.mjs`）以及自定义 Three.js 3D WebGL 图层，在 `zoom >= 16` 时通过墨卡托矩阵变换加载加兹温 `.fbx` 建筑模型（`shahid.fbx`、`office.fbx`），并将所有矢量瓦片与字体请求路由至 `WORLD-OF-METARANG/map-api`（`https://api-map.metarang.com`），前端代码零硬编码外部 CDN。
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / map-web`（国家 3D GIS 地图前端 — MapLibre GL JS 6.16 与 Three.js 0.186）

面向 **梅塔朗元宇宙世界 (MetaRang)** 的独立国家 3D GIS 地图前端（`map.metarang.com`），基于 **MapLibre GL JS `6.16.0`** 与 **Three.js `0.186.1`** 构建（`21` 个受管文件、`481` 行源码与配置、`18` 个 AST 索引符号）。内置本地 93 图层 Positron v8 矢量样式（`public/styleMap.json`）、16 图层 OpenMapTiles TileJSON（`public/tile.json`，`z0..z14`）、本地打包的 MapLibre Web Worker（`maplibre-gl-worker.mjs`）以及自定义 Three.js 3D WebGL 图层，在 `zoom >= 16` 时通过墨卡托矩阵变换加载加兹温 `.fbx` 建筑模型（`shahid.fbx`、`office.fbx`），并将所有矢量瓦片与字体请求路由至 `WORLD-OF-METARANG/map-api`（`https://api-map.metarang.com`），前端代码零硬编码外部 CDN。

> **安全与公开仓库声明：** 严禁在公开分支、Issue 或 Pull Request 中提交生产凭证、数据库密码、签名密钥、`.env` 机密或明文令牌。请严格按照 `SECURITY.md` 进行机密漏洞披露。

---

## 1. 架构角色与四维治理分类 (4D Taxonomy)

面向 **梅塔朗元宇宙世界 (MetaRang)** 的独立国家 3D GIS 地图前端（`map.metarang.com`），基于 **MapLibre GL JS `6.16.0`** 与 **Three.js `0.186.1`** 构建（`21` 个受管文件、`481` 行源码与配置、`18` 个 AST 索引符号）。内置本地 93 图层 Positron v8 矢量样式（`public/styleMap.json`）、16 图层 OpenMapTiles TileJSON（`public/tile.json`，`z0..z14`）、本地打包的 MapLibre Web Worker（`maplibre-gl-worker.mjs`）以及自定义 Three.js 3D WebGL 图层，在 `zoom >= 16` 时通过墨卡托矩阵变换加载加兹温 `.fbx` 建筑模型（`shahid.fbx`、`office.fbx`），并将所有矢量瓦片与字体请求路由至 `WORLD-OF-METARANG/map-api`（`https://api-map.metarang.com`），前端代码零硬编码外部 CDN。

| 治理维度 | 源码实证核验值 | 权威规范参考 |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-017` · `WORLD-OF-METARANG/map-web` · `meli-map-frontend` (v`1.0.0`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `3d-spatial-unity` (3D Spatial World & National GIS Frontend) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | `Spatial-Unity-GIS` (`container-cluster-horizontal`) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-2-Core-Domain` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`83%`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `5484ee3887b0a86144906ce66a37656195f9b864` | `git rev-parse origin/main` |
| **Codebase Footprint** | **`21`** tracked files · **`8`** non-test source/config modules (`481` LOC) · **`0`** test files | Direct AST & Git scan of `origin/main` |
| **Indexed Symbols / Datasets** | **`18`** indexed symbols & geospatial artifacts | `code-graph/snapshots/repos/map-web.symbols.json` |
| **Offline-Sovereignty GIS Posture** | `PARTIAL (FRONTEND_ISOLATED_UPSTREAM_DEPENDENT)` · `0` external CDN URLs in repo · `maxzoom: 14` (target `z20` + 3D `globe`) | `audit-engine` Stage `stage7b-gis` |
| **License & Ownership** | `AGPL-3.0-only` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `map-api`, `geo-maps`, `app-reactjs`, `web-nextjs`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `map.metarang.com`, `api-map.metarang.com` · `repo:map-web` (`team_chat_id: 5540189949`) | `github-bale-router/kv-seed.json` |

---

## 2. 跨仓库架构与离线主权 GIS 拓扑

### 2.1 跨仓库依赖与影响半径流程图

```mermaid
flowchart LR
    USR["Browser / WebGL2 Client (map.metarang.com)"] -->|"Static SPA + Local Worker"| NGX["map-web (Nginx Alpine + Vite 8.3.5)"]
    NGX -->|"styleMap.json (93 layers) + tile.json (z0..z14)"| ML["MapLibre GL JS 6.16.0 (Mercator)"]
    ML -->|"GET /tiles/{z}/{x}/{y}.mvt & /fonts/{stack}/{range}"| API["map-api (api-map.metarang.com)"]
    ML -->|"zoom >= 16 Custom 3D Layer"| TJS["Three.js 0.186.1 + FBXLoader (shahid.fbx, office.fbx)"]
    GEO["geo-maps (176 GeoJSON / AryanaIsland)"] -.->|"Planned RFC 7946 / PMTiles Pipeline"| API
    PORTALS["app-reactjs & web-nextjs"] -->|"Shared Tile/Glyph Contract & Attribution"| API
```

### 2.2 空间运行时、矢量瓦片与离线自治交互时序图

```mermaid
sequenceDiagram
    participant Browser as Citizen Browser (WebGL)
    participant MapWeb as map-web (src/main.js)
    participant MapAPI as map-api (api-map.metarang.com)
    participant Three as Three.js Custom Layer
    Browser->>MapWeb: Load index.html + Vite bundle + maplibre-gl-worker.mjs
    MapWeb->>MapWeb: Fetch /styleMap.json & /tile.json; resolveApiUrl()
    MapWeb->>MapAPI: GET /tiles/{z}/{x}/{y}.mvt & /fonts/{fontstack}/{range}
    MapAPI-->>MapWeb: application/vnd.mapbox-vector-tile + font PBF (or HTTP 500 on offline miss)
    MapWeb->>Three: On zoom >= 16, lazy-import three + FBXLoader
    Three->>MapWeb: Load /shahid.fbx (126 KB) & /office.fbx (439 KB) -> Mercator Matrix4 render
```

---

## 3. 代码库解剖与完整导出符号矩阵 (AST)

### 3.1 经代码实证的仓库目录结构

```text
map-web/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (needs: [governance] drift -> SEC-MW-04)
├── public/
│   ├── map.png                         # Favicon / touch icon (5,054 B)
│   ├── office.fbx                      # Qazvin office 3D model [50.028717, 36.306468] (439,372 B)
│   ├── shahid.fbx                      # Qazvin shahid 3D model [50.063924, 36.327383] (125,916 B)
│   ├── styleMap.json                   # Positron v8 style: 93 layers, 14 source-layers, 0 external URLs (69,412 B)
│   └── tile.json                       # TileJSON 2.0.0: 16 vector_layers, z0..z14, /tiles/{z}/{x}/{y}.mvt (37,893 B)
├── src/
│   ├── main.js                         # 314-LOC MapLibre bootstrap, resolveApiUrl(), Three.js FBX custom layer
│   └── style.css                       # 25-LOC full-viewport canvas + #map-status banner
├── index.html                          # Persian RTL-capable HTML shell (lang="fa")
├── vite.config.mjs                     # Vite 8.3.5 build config (publicDir: public, outDir: dist)
├── nginx.conf                          # Static Nginx config (.mjs MIME type + SPA fallback; missing CSP/HSTS)
├── Dockerfile                          # Multi-stage node:22-alpine -> nginx:alpine
├── docker-compose.yml                  # Frontend service on FRONTEND_PORT (default 8080)
├── .env                                # Tracked local env file (SEC-MW-01: should be .env.example)
└── package.json                        # meli-map-frontend@1.0.0 (maplibre-gl, three, vite)
```

### 3.2 导出符号、HTTP 路由与地理空间数据集清单

Full `18`-entry snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/map-web.symbols.json`:

| 符号 / 路由 / 数据集 | 类别 | 源文件与行号 |
| :--- | :--- | :--- |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |
| `apiBaseUrl` | `constant` | `src/main.js:15` |
| `resolveApiUrl` | `function` | `src/main.js:23` |
| `modelLocations` | `constant` | `src/main.js:28` |
| `loadMapStyle` | `function` | `src/main.js:48` |
| `showStartupError` | `function` | `src/main.js:77` |
| `initializeMap` | `function` | `src/main.js:85` |
| `addModelLocations` | `function` | `src/main.js:117` |
| `createFbxLayer` | `function` | `src/main.js:161` |
| `createFbxLayer.onAdd` | `method` | `src/main.js:176` |
| `createFbxLayer.render` | `method` | `src/main.js:183` |
| `createFbxLayer.onRemove` | `method` | `src/main.js:205` |
| `createFbxLayer.loadModels` | `function` | `src/main.js:225` |
| `createFbxLayer.addModel` | `function` | `src/main.js:275` |
| `createFbxLayer.reportModelError` | `function` | `src/main.js:311` |
| `viteConfig (default export)` | `config` | `vite.config.mjs:5` |
| `styleMap.json (Positron v8 · 93 layers)` | `map_style` | `public/styleMap.json:1` |
| `tile.json (TileJSON 2.0.0 · 16 layers)` | `tilejson` | `public/tile.json:1` |

---

## 4. 跨仓库契约、协议与离线主权核验矩阵

### 4.1 协议契约与离线可用性一致性核验

| 对等仓库 / 契约 | 协议 / 接口 | 审计核验状态 |
| :--- | :--- | :--- |
| `map-api` | `GET /tiles/{z}/{x}/{y}.mvt` & `GET /fonts/{fontstack}/{range}` | ACTIVE (Offline-blocked whenever `map-api` misses MySQL cache -> `SEC-MA-01`) |
| `app-reactjs` & `web-nextjs` | Shared `api-map.metarang.com` TileJSON & `map.metarang.com` attribution | VERIFIED (`public/tile.json` & `styleMap{Dark,Light}.json` aligned) |
| `geo-maps` | Ariana Island 176 GeoJSON parcel & tower layers | DISCONNECTED (No dynamic GeoJSON/PMTiles parcel layer wired yet; `174/176` files in `EPSG:32640`) |
| `assets-3d-models` | `MR-3D-EXEC-V5.0` GLB + KTX2 3D building pipeline | DRIFT (`SEC-MW-03`: still loads two static `.fbx` files via `FBXLoader`) |
| `ci-actions@v2` | `metarang-core.yml` 4-gate caller | DRIFT (`SEC-MW-04`: `ai-spec-gate.needs` omits `security-gate`) |

### 4.2 标准集成与协议调用示例

```javascript
// src/main.js:15-26 & 48-75 — Self-hosted API resolution (zero external CDN URLs in frontend)
const apiBaseUrl = (
  hostname === "localhost" || hostname === "127.0.0.1"
    ? import.meta.env.VITE_API_BASE_URL || "http://localhost:3001/"
    : hostname === "map.metarang.com"
      ? "https://api-map.metarang.com/"
      : import.meta.env.VITE_API_BASE_URL || "https://api-map.metarang.com/"
).replace(/\/+$/, "");

const resolveApiUrl = (url) =>
  new URL(url, `${apiBaseUrl}/`).href.replace(/%7B/gi, "{").replace(/%7D/gi, "}");
// Rewrites /tiles/{z}/{x}/{y}.mvt and /fonts/{fontstack}/{range} -> https://api-map.metarang.com/...
```

---

## 5. 精确安装、构建与本地验证命令

```bash
# 1. Install exact lockfile dependencies (Node.js 22+)
npm ci --no-audit --no-fund

# 2. Run production Vite 8.3.5 build (verifies MapLibre worker + Three.js bundle)
npm run build

# 3. Validate Vite config & GIS style/TileJSON payloads
node --check vite.config.mjs
python3 -m json.tool public/styleMap.json > /dev/null
python3 -m json.tool public/tile.json > /dev/null

# 4. Run local dev server or Docker Compose container
npm run dev
# docker compose up --build
```

---

## 6. 运行环境、构建目标与离线主权配置矩阵

| 配置键 / 构建目标 | 作用域 / 平面 | 运维职责与安全边界 |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | Vite Build-Time Env | Embedded into static JS bundle at build time; defaults to `http://localhost:3001` locally and `https://api-map.metarang.com` on `map.metarang.com`. |
| `FRONTEND_PORT` | Docker Compose | Host port mapping for Nginx container (`${FRONTEND_PORT:-8080}:80` in `docker-compose.yml:9`). |
| `public/styleMap.json` | MapLibre Style v8 | 93 Positron layers (`background`, `fill`, `line`, `symbol`), 14 source-layers, 10 font stacks, 0 external CDN URLs. |
| `public/tile.json` | TileJSON 2.0.0 | 16 OpenMapTiles vector layers capped at `maxzoom: 14` (`SEC-MW-02` tracks zoom-20 + 3D globe upgrade). |
| `nginx.conf` | Edge Static Server | Serves `.mjs` worker as `application/javascript` + SPA fallback; requires CSP/HSTS/XFO hardening (`SEC-MW-01`). |

---

## 7. 零豁免四重门禁 `ci-actions@v2` 与活跃审计发现清单

### 7.1 四项强制零豁免 CI/CD 硬门禁 (`Zero-Override`)

| 硬门禁 | 可复用工作流 (`ci-actions@v2`) | 确定性强制校验范围 |
| :--- | :--- | :--- |
| 门禁 1：`governance` | `reusable-pr-governance.yml@v2` | 校验 Conventional Commit PR 标题、`Signed-off-by` DCO 提交签名、`Citizen-ID` (`HM-\d{4,10}`)、`Task-UID` 及 `Closes WORLD-OF-METARANG/<repo>#<num>` 绑定。 |
| 门禁 2：`auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` 与 `reusable-domain-pr-gates.yml@v2` | 执行技术栈检测、JSON/GeoJSON/YAML 校验、Vite/Node 构建检查及空间 GIS 领域门禁，严格强制 LF 换行符。 |
| 门禁 3：`security-gate` | `reusable-security-gate.yml@v2` | 在零豁免策略下执行 Gitleaks 机密扫描、Semgrep SAST、Trivy CVE 依赖扫描、40 位 Action SHA 锁定及 AI 红队审查。 |
| 门禁 4：`ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | 逐行审计 PR Diff 与关联 `task-hub` 强制规范及双语交付文档 `docs/tasks/<TASK-UID>/README.md` 的一致性。 |

### 7.2 活跃安全、离线主权与架构审计观察清单 (`AUDIT-v2026.12.19-R3`)

| 发现编号 | 严重级别 | 文件:行号与提交溯源 | 经核验的取证详情 |
| :--- | :---: | :--- | :--- |
| `SEC-MW-01` | **HIGH** | `nginx.conf:1-16; Dockerfile:1-19; .env:1` (`0ef13ed` / `parsa`) | Missing CSP/HSTS/XFO/nosniff/Cache-Control headers in Nginx, unpinned root Docker images (`node:22-alpine`, `nginx:alpine`), and tracked `.env` committed on `origin/main` while `.env.example` is absent. |
| `SEC-MW-02` | **HIGH** | `src/main.js:91,117-159; public/tile.json:8,11` (`f16a97f` / `parsa`) | Dead clickable marker layer (`fbx-model-location-points` handlers attached without `map.addLayer()`), malformed JSX-like HTML in attribution (`<p style={color:red}>`), `maxzoom: 14` ceiling vs. `z20`, and Mercator-only projection. |
| `SEC-MW-03` | **HIGH** | `src/main.js:205-273; public/*.fbx` (`f16a97f` / `parsa`) | Legacy uncompressed `.fbx` binaries (`565 KB`) instead of `MR-3D-EXEC-V5.0` GLB/KTX2, permanent `modelsLoading` lock after async load failure, and GPU texture memory leaks in `onRemove()`. |
| `SEC-MW-04` | **MEDIUM** | `package.json:5-10; .github/workflows/metarang-core.yml:32-46` (`0ef13ed` / `5484ee3`) | Zero automated tests/linter, `"type": "commonjs"` vs. ESM `src/main.js` mismatch, `1.07 MB` main JS bundle warning, and CI `ai-spec-gate.needs` missing `security-gate`. |

---

## 8. `task-hub` Issue-First 工作流、XP 归属与五大治理金库

**梅塔朗元宇宙世界 (MetaRang)** 40 仓库生态中的每一项工程、GIS 数据集或文档变更均受 `WORLD-OF-METARANG/task-hub` 单一入口严格治理。严禁直接推送 `main`。贡献者在推送分支前必须通过 GitHub 原生 Sub-Issues API 绑定目标仓库子 Issue，使用 DCO (`git commit -s`) 签署每次提交，在双语 `docs/tasks/<TASK-UID>/README.md` 记录交付成果，并按四段式 XP 账本模板提交 PR。合并后，`task-hub` 自动核算可信工程 XP、更新国际开源履历，并向对应 Bale 工作群广播带签名的 11 字段回执。

**同步归档的五大治理金库 (`AUDIT-v2026.12.19-R3`)：**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/map-web/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/map-web.symbols.json` (`18` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/map-web.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/map-web-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/map-web.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **规范角色与架构层:** `map-web` · `frontend` / `frontend-engineering` (`ci_profile: node-vite`) — Vite & MapLibre GL interactive geospatial map client for virtual land parcels | کلاینت نقشه تعاملی اراضی و پلاک‌های متارنگ با Vite و MapLibre
- **GOV-STAGE-11 交付路径:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`map-api`](https://github.com/WORLD-OF-METARANG/map-api)
- **下游消费方（`LOCKSTEP` 协同节点）:** 无（独立节点或控制平面）
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-GIS-02`](https://github.com/WORLD-OF-METARANG/map-web/blob/main/src/main.js#L161-L314) (createFbxLayer) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
