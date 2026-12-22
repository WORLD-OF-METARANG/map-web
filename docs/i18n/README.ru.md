<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 2def17899d32 -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / map-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/map-web" />
  <meta itemprop="programmingLanguage" content="Vite 8.3.5, MapLibre GL JS 6.16.0, Three.js 0.186.1 (FBXLoader), Nginx Alpine, Docker Compose" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/map-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/map-web/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`3d-spatial-unity` · `REPO-017`):** Автономный 3D ГИС-фронтенд Национальной карты (`map.metarang.com`) для **Мир МетаРанг (MetaRang)** на базе **MapLibre GL JS `6.16.0`** и **Three.js `0.186.1`** (`21` отслеживаемый файл, `481` строка кода/конфигураций, `18` проиндексированных символов AST). Включает локальный 93-слойный векторный стиль Positron v8 (`public/styleMap.json`), 16-слойный OpenMapTiles TileJSON (`public/tile.json`, `z0..z14`), локально собранный Web Worker MapLibre (`maplibre-gl-worker.mjs`) и пользовательский 3D WebGL-слой Three.js для размещения моделей `.fbx` в Казвине (`shahid.fbx`, `office.fbx`) при `zoom >= 16`, перенаправляя все запросы тайлов (`/tiles/{z}/{x}/{y}.mvt`) и шрифтов (`/fonts/{fontstack}/{range}`) в `WORLD-OF-METARANG/map-api` без жёстко заданных внешних CDN.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / map-web` (Фронтенд 3D ГИС Национальной карты — MapLibre GL JS 6.16 и Three.js 0.186)

Автономный 3D ГИС-фронтенд Национальной карты (`map.metarang.com`) для **Мир МетаРанг (MetaRang)** на базе **MapLibre GL JS `6.16.0`** и **Three.js `0.186.1`** (`21` отслеживаемый файл, `481` строка кода/конфигураций, `18` проиндексированных символов AST). Включает локальный 93-слойный векторный стиль Positron v8 (`public/styleMap.json`), 16-слойный OpenMapTiles TileJSON (`public/tile.json`, `z0..z14`), локально собранный Web Worker MapLibre (`maplibre-gl-worker.mjs`) и пользовательский 3D WebGL-слой Three.js для размещения моделей `.fbx` в Казвине (`shahid.fbx`, `office.fbx`) при `zoom >= 16`, перенаправляя все запросы тайлов (`/tiles/{z}/{x}/{y}.mvt`) и шрифтов (`/fonts/{fontstack}/{range}`) в `WORLD-OF-METARANG/map-api` без жёстко заданных внешних CDN.

> **Уведомление о безопасности и открытом репозитории:** Никогда не публикуйте производственные учётные данные, пароли БД, ключи подписи, секреты `.env` или незашифрованные токены в публичных ветках, задачах или Pull Request. Сообщайте об уязвимостях конфиденциально согласно `SECURITY.md`.

---

## 1. Архитектурная роль и 4D-таксономия управления

Автономный 3D ГИС-фронтенд Национальной карты (`map.metarang.com`) для **Мир МетаРанг (MetaRang)** на базе **MapLibre GL JS `6.16.0`** и **Three.js `0.186.1`** (`21` отслеживаемый файл, `481` строка кода/конфигураций, `18` проиндексированных символов AST). Включает локальный 93-слойный векторный стиль Positron v8 (`public/styleMap.json`), 16-слойный OpenMapTiles TileJSON (`public/tile.json`, `z0..z14`), локально собранный Web Worker MapLibre (`maplibre-gl-worker.mjs`) и пользовательский 3D WebGL-слой Three.js для размещения моделей `.fbx` в Казвине (`shahid.fbx`, `office.fbx`) при `zoom >= 16`, перенаправляя все запросы тайлов (`/tiles/{z}/{x}/{y}.mvt`) и шрифтов (`/fonts/{fontstack}/{range}`) в `WORLD-OF-METARANG/map-api` без жёстко заданных внешних CDN.

| Измерение управления | Подтверждённое значение из исходного кода | Канонический источник |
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

## 2. Межрепозиторная архитектура и топология автономного ГИС-суверенитета

### 2.1 Блок-схема межрепозиторных зависимостей и радиуса воздействия

```mermaid
flowchart LR
    USR["Browser / WebGL2 Client (map.metarang.com)"] -->|"Static SPA + Local Worker"| NGX["map-web (Nginx Alpine + Vite 8.3.5)"]
    NGX -->|"styleMap.json (93 layers) + tile.json (z0..z14)"| ML["MapLibre GL JS 6.16.0 (Mercator)"]
    ML -->|"GET /tiles/{z}/{x}/{y}.mvt & /fonts/{stack}/{range}"| API["map-api (api-map.metarang.com)"]
    ML -->|"zoom >= 16 Custom 3D Layer"| TJS["Three.js 0.186.1 + FBXLoader (shahid.fbx, office.fbx)"]
    GEO["geo-maps (176 GeoJSON / AryanaIsland)"] -.->|"Planned RFC 7946 / PMTiles Pipeline"| API
    PORTALS["app-reactjs & web-nextjs"] -->|"Shared Tile/Glyph Contract & Attribution"| API
```

### 2.2 Диаграмма последовательности векторных тайлов и автономной работы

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

## 3. Анатомия кодовой базы и полная матрица экспортируемых символов (AST)

### 3.1 Подтверждённая структура каталогов репозитория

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

### 3.2 Индексированные символы, HTTP-маршруты и геопространственные наборы данных

Full `18`-entry snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/map-web.symbols.json`:

| Символ / Маршрут / Набор данных | Тип | Исходный файл и строка |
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

## 4. Верификация контрактов, протоколов и межрепозиторных связей

### 4.1 Матрица соответствия контрактам и автономному ГИС-суверенитету

| Смежный репозиторий / Контракт | Протокол / Интерфейс | Статус аудита |
| :--- | :--- | :--- |
| `map-api` | `GET /tiles/{z}/{x}/{y}.mvt` & `GET /fonts/{fontstack}/{range}` | ACTIVE (Offline-blocked whenever `map-api` misses MySQL cache -> `SEC-MA-01`) |
| `app-reactjs` & `web-nextjs` | Shared `api-map.metarang.com` TileJSON & `map.metarang.com` attribution | VERIFIED (`public/tile.json` & `styleMap{Dark,Light}.json` aligned) |
| `geo-maps` | Ariana Island 176 GeoJSON parcel & tower layers | DISCONNECTED (No dynamic GeoJSON/PMTiles parcel layer wired yet; `174/176` files in `EPSG:32640`) |
| `assets-3d-models` | `MR-3D-EXEC-V5.0` GLB + KTX2 3D building pipeline | DRIFT (`SEC-MW-03`: still loads two static `.fbx` files via `FBXLoader`) |
| `ci-actions@v2` | `metarang-core.yml` 4-gate caller | DRIFT (`SEC-MW-04`: `ai-spec-gate.needs` omits `security-gate`) |

### 4.2 Канонический пример интеграции и вызова протокола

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

## 5. Точные команды установки, сборки и локальной верификации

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

## 6. Матрица конфигурации среды, целей сборки и автономной работы

| Параметр / Цель | Область / Плоскость | Операционная роль и граница безопасности |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | Vite Build-Time Env | Embedded into static JS bundle at build time; defaults to `http://localhost:3001` locally and `https://api-map.metarang.com` on `map.metarang.com`. |
| `FRONTEND_PORT` | Docker Compose | Host port mapping for Nginx container (`${FRONTEND_PORT:-8080}:80` in `docker-compose.yml:9`). |
| `public/styleMap.json` | MapLibre Style v8 | 93 Positron layers (`background`, `fill`, `line`, `symbol`), 14 source-layers, 10 font stacks, 0 external CDN URLs. |
| `public/tile.json` | TileJSON 2.0.0 | 16 OpenMapTiles vector layers capped at `maxzoom: 14` (`SEC-MW-02` tracks zoom-20 + 3D globe upgrade). |
| `nginx.conf` | Edge Static Server | Serves `.mjs` worker as `application/javascript` + SPA fallback; requires CSP/HSTS/XFO hardening (`SEC-MW-01`). |

---

## 7. 4-ступенчатое управление Zero-Override `ci-actions@v2` и активные выводы аудита

### 7.1 Четыре обязательных жёстких шлюза CI/CD (`Zero-Override`)

| Жёсткий шлюз | Переиспользуемый workflow (`ci-actions@v2`) | Детерминированная область проверки |
| :--- | :--- | :--- |
| Шлюз 1: `governance` | `reusable-pr-governance.yml@v2` | Проверяет заголовок Conventional Commit, подпись DCO (`Signed-off-by`), `Citizen-ID` (`HM-\d{4,10}`), `Task-UID` и связку `Closes WORLD-OF-METARANG/<repo>#<num>`. |
| Шлюз 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` и `reusable-domain-pr-gates.yml@v2` | Выполняет автоопределение стека, валидацию JSON/GeoJSON/YAML, сборку Vite/Node и доменные проверки ГИС со строгими переводами строк LF. |
| Шлюз 3: `security-gate` | `reusable-security-gate.yml@v2` | Запускает сканирование секретов Gitleaks, SAST Semgrep, проверку CVE Trivy, фиксацию 40-символьных SHA-хэшей Actions и AI Red-Team в режиме Zero-Override. |
| Шлюз 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | Проверяет построчное соответствие PR diff обязательной спецификации `task-hub` и двуязычному отчёту `docs/tasks/<TASK-UID>/README.md`. |

### 7.2 Реестр активных находок по безопасности, автономности и архитектуре (`AUDIT-v2026.12.19-R3`)

| ID находки | Критичность | Файл:строка и атрибуция коммита | Подтверждённые криминалистические факты |
| :--- | :---: | :--- | :--- |
| `SEC-MW-01` | **HIGH** | `nginx.conf:1-16; Dockerfile:1-19; .env:1` (`0ef13ed` / `parsa`) | Missing CSP/HSTS/XFO/nosniff/Cache-Control headers in Nginx, unpinned root Docker images (`node:22-alpine`, `nginx:alpine`), and tracked `.env` committed on `origin/main` while `.env.example` is absent. |
| `SEC-MW-02` | **HIGH** | `src/main.js:91,117-159; public/tile.json:8,11` (`f16a97f` / `parsa`) | Dead clickable marker layer (`fbx-model-location-points` handlers attached without `map.addLayer()`), malformed JSX-like HTML in attribution (`<p style={color:red}>`), `maxzoom: 14` ceiling vs. `z20`, and Mercator-only projection. |
| `SEC-MW-03` | **HIGH** | `src/main.js:205-273; public/*.fbx` (`f16a97f` / `parsa`) | Legacy uncompressed `.fbx` binaries (`565 KB`) instead of `MR-3D-EXEC-V5.0` GLB/KTX2, permanent `modelsLoading` lock after async load failure, and GPU texture memory leaks in `onRemove()`. |
| `SEC-MW-04` | **MEDIUM** | `package.json:5-10; .github/workflows/metarang-core.yml:32-46` (`0ef13ed` / `5484ee3`) | Zero automated tests/linter, `"type": "commonjs"` vs. ESM `src/main.js` mismatch, `1.07 MB` main JS bundle warning, and CI `ai-spec-gate.needs` missing `security-gate`. |

---

## 8. Процесс Issue-First в `task-hub`, начисление XP и 5 хранилищ управления

Любое инженерное, картографическое или документационное изменение в экосистеме из 40 репозиториев **Мир МетаРанг (MetaRang)** проходит единую точку входа `WORLD-OF-METARANG/task-hub`. Прямые push в `main` запрещены. Участники привязывают подзадачу через GitHub Sub-Issues API до отправки ветки, подписывают каждый коммит через DCO (`git commit -s`), фиксируют артефакты в двуязычном `docs/tasks/<TASK-UID>/README.md` и оформляют PR по 4-секционному шаблону XP Ledger. После слияния `task-hub` автоматически начисляет верифицированный XP, обновляет международное open-source резюме и отправляет подписанную квитанцию из 11 полей в рабочую группу Bale.

**Синхронизированный архив 5 хранилищ управления (`AUDIT-v2026.12.19-R3`):**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/map-web/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/map-web.symbols.json` (`18` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/map-web.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/map-web-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/map-web.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Каноническая роль и слой:** `map-web` · `frontend` / `frontend-engineering` (`ci_profile: node-vite`) — Vite & MapLibre GL interactive geospatial map client for virtual land parcels | کلاینت نقشه تعاملی اراضی و پلاک‌های متارنگ با Vite و MapLibre
- **Маршрут доставки GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`map-api`](https://github.com/WORLD-OF-METARANG/map-api)
- **Потребители вниз по потоку (`LOCKSTEP`):** Нет (независимый узел)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-GIS-02`](https://github.com/WORLD-OF-METARANG/map-web/blob/main/src/main.js#L161-L314) (createFbxLayer) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
