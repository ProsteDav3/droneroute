# Komponenty (běžící části)

| Část | Kde běží | Spuštění | Port | Vstup |
|---|---|---|---|---|
| Backend + statika SPA | produkce Fly.io app `skydata-droneroute-kcp` (`fly.toml`, shared-cpu-1x 256 MB, `auto_stop_machines=stop`, `min_machines_running=0`, region `ams`); lokálně Docker/Node | `node packages/backend/dist/index.js` (Dockerfile `CMD`); dev `npm run dev -w packages/backend` (`tsx watch --env-file=../../.env`) | `PORT` (3001, `fly.toml` `internal_port`) | `packages/backend/src/index.ts` |
| Frontend SPA (PWA) | statika z `packages/frontend/dist` servírovaná backendem (`express.static`, SPA fallback `/{*splat}`); dev Vite | `npm run dev -w packages/frontend` | 5173 dev (proxy `/api` → 3001), 4173 preview | `packages/frontend/src/main.tsx`, `App.tsx` |
| MQTT telemetrický most | uvnitř backend procesu, jedno spojení na proces | líně přes `ensureTelemetryBridgeConnected()` (volá route `/telemetry*`) | odchozí `mqtts://<host DJI Cloudu>:8883` | `packages/backend/src/services/mqttTelemetry.ts` |
| Záznam letové stopy | in-memory + SQLite uvnitř backendu | `POST /api/dji-cloud/flight-track/start` | — | `services/flightTrack.ts` |
| CLI `droneroute` | pilotův počítač (npx) | `npx @prostedav3/droneroute` | — | `packages/cli/src/index.ts` (commander) |
| Sdílené typy | build-time knihovna `@droneroute/shared` (`dist/types.js`) | `npm run build -w packages/shared` | — | `packages/shared/src/types.ts` |
| E2E | Playwright (chromium) | `npm run test:e2e` | 3001 + 4173 | `e2e/playwright.config.ts`, `e2e/tests`, `e2e/visual` |
| Dependency update | GitHub Actions | `.github/workflows/dependency-update.yml` (+ test `dependency-update.workflow.test.mjs`), `dependabot-*.yml` | — | týdenní aktualizace závislostí (větve `chore/weekly-dependency-updates`, `autopilot/…`) |

Žádný worker, cron, fronta ani mobilní aplikace. Plánované úlohy: pouze úklid/rate-limit v SQLite uvnitř procesu (`middleware/sqliteRateLimitStore.ts`), jinak nic. Fly stroj se při nečinnosti zastaví → po probuzení se MQTT most i záznam stopy (in-memory `activeSessions`) ztratí a znovu se naváže až dalším požadavkem.

## Backend — pořadí v `index.ts`
`initSentry()` (musí být před importy) → helmet CSP (Mapbox, Google, fonts.googleapis) → `Permissions-Policy` → CORS (jen když `CORS_ORIGIN`) → `express.json({limit:"50mb"})` → cookieParser → `globalLimiter` → pino-http → `requestIdHeaderMiddleware` → `express.static(frontend/dist)` → routy `/api/*` → `/api/docs` (jen mimo produkci) → `/api/config` → `/embed/:token` (bez `X-Frame-Options`) → SPA fallback → Sentry handler → `errorHandler`. `initDb()` se volá těsně před `app.listen`.
`/api/config` vrací `selfHosted`, `googleClientId`, `mapboxToken`, `djiCloudEnabled`, `defaultMapView` — frontend (`store/configStore.ts`) z toho čte Mapbox token, takže token není v bundlu.

## Frontend — vstup
`App.tsx`: podle `window.location.pathname` rozhoduje `/shared/:token`, `/embed/:token` (bez přihlášení), `/admin` (`pages/AdminPage.tsx`), `/reset-password` (`AppWrapper.tsx`), jinak editor; lazy načítá `RoutesPage`, `SharedMissionPage`, `EmbedMissionPage`. PWA: `vite-plugin-pwa` `registerType: autoUpdate`, manifest jméno „SkyRoute“, jen app shell, `/api` se necachuje (`vite.config.ts`).
