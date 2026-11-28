@AGENTS.md

# SkyRoute (SkyData - droneroute)

Plánovač misí pro DJI drony (waypointy, POI, šablony orbit/fasáda/grid/turbína/solár, budovy) → export WPML 1.0.6 KMZ, nahrání do vlastního DJI Cloud (`dji-cloud.skydata.cz`) a živý přehled letu. Fork `fcsonline/droneroute` přebrandovaný na „SkyRoute — Plánovač misí firmy SkyData“ (`ProsteDav3/droneroute`, produkce `skyroute.skydata.cz`). Pro piloty SkyData (výchozí dron Matrice 4T). UI česky.
Stack: npm workspaces `packages/{shared,backend,frontend,cli}`, Node 22, TypeScript 6, backend Express 5 + better-sqlite3 12 + mqtt 5, frontend React 19 + Vite 8 + Zustand 5 + mapbox-gl 3 + Tailwind 4, testy Vitest 4 + Playwright.

**Podrobná mapa: `docs/brain/README.md` — čti ji, než začneš hledat v kódu.**
Se SkyData webem/portálem (`../SkyData`) nesdílí kód ani DB, jen značku, doménu a servery (viz `docs/brain/integrations.md`).

## Recepty (z package.json, CI, Dockerfile)
- Instalace: `npm install` (kořen; `prepare` doinstaluje lefthook). Po instalaci/změně typů: `npm run build -w packages/shared` (nutné, ostatní balíčky importují `dist` sdílených typů).
- Dev: `cp .env.example .env` (doplň `MAPBOX_TOKEN`, `JWT_SECRET`), pak `npm run dev` → backend `:3001` (`tsx watch --env-file=../../.env`), Vite `:5173` s proxy `/api` → `:3001`. Lokálně `DB_PATH=./data/droneroute.db` (jinak backend vezme `packages/backend/data/genmap.db`).
- Unit testy: `npm test -w packages/backend`, `npm test -w packages/frontend`, `npm test -w packages/cli` (vitest; backend má `DB_PATH=:memory:`, `JWT_SECRET` i `NODE_ENV=test` v `vitest.config.ts`).
- E2E: `npm run build && npx playwright install chromium && npm run test:e2e` (`e2e/playwright.config.ts` si sám pustí backend :3001 s `DB_PATH=:memory:`, `DISABLE_RATE_LIMIT=1` a frontend `vite preview` :4173; vizuální snapshoty `npm run test:e2e:update-snapshots`).
- Typy: `npx tsc --noEmit -p packages/{backend,frontend,cli}/tsconfig.json`. Lint `npm run lint` (oxlint), formát `npm run fmt` / `fmt:check` (prettier).
- Build: `npm run build` (shared → backend → frontend → cli). Před pushem VŽDY lokálně (AGENTS.md).
- Spuštění buildu: `npm start` (`node packages/backend/dist/index.js`, servíruje i `packages/frontend/dist`).
- Docker: `docker build --build-arg COMMIT_SHA=$(git rev-parse --short HEAD) -t droneroute .` (port 3001, data v `/app/data`).
- Nasazení: push/merge do `main` → GitHub Action `.github/workflows/fly-deploy.yml` → `flyctl deploy --remote-only` (Fly app `skydata-droneroute-kcp`, region `ams`, volume `droneroute_data` → `/app/data`, secret `FLY_API_TOKEN` v GitHubu). Ručně to nespouštěj; merge dělá jen David (AGENTS.md).
- Migrace DB: žádný nástroj — idempotentní `CREATE TABLE IF NOT EXISTS` + `ALTER TABLE … try/catch` v `initDb()` (`packages/backend/src/models/db.ts`) při každém startu.
- CLI (nahrání na RC přes ADB / `--cloud`): `npx @prostedav3/droneroute` (`packages/cli`, verze musí = kořen).

## Pracovní postup (AGENTS.md, stručně)
- Nikdy commit/push do `main`; větev `feat|fix|chore/…` + PR. Každé PR: soubor `changelog/YYYY-MM-DD-*.md` (jinak label `skip-changelog`) a aktualizace `specs/*.md`, když se mění uživatelská funkce.
- Změny UI: „před“ screenshoty do `docs/screenshots/` (1280x720, mapa 41.25797725781744, 0.9322907667035154).
- Texty UI: sentence case (zkratky WP, POI, KMZ, RTH… velkými). Chybové hlášky backendu česky, bez stack trace ven.
- Issues jsou na GitHubu (`gh issue list`), v PR `Fixes #N`.

## Záludnosti
- `git checkout`/`switch` blokuje hook; před jakoukoli změnou větve vyčisti strom (hook-autocommit commitne i nesledované soubory). Větev vytvoř přes `git branch <jméno>` jen se souhlasem; commit dělá orchestrátor.
- `*.bak`, `.claude/`, `.env`, `.env.dji-cloud-local`, `*.kmz`, `*.db`, `data/` jsou v `.gitignore` — `*.bak` soubory (`djiCloud.ts.bak`, `…Panel.tsx.bak`) jsou zbytky, NEEDITOVAT, nejsou ve stavbě. V kořeni leží ruční `Test*.kmz`, `Waypoint1.kmz` (ignorované).
- WPML se generuje v přesném pořadí/polích jako nativní Pilot 2 (verze 1.0.6) — Pilot 2 z cloudu odmítne „upravený“ soubor. Neměň `packages/backend/src/lib/wpml.ts` bez ověření na reálném RC Plus 2 + Matrice 4T (`heading angle 0` vedle `towardPOI`, viz commit 2f74d70).
- Název waylinu v DJI Cloudu: max 64 znaků, bez znaků `<>:"/\|?*._` (tečka rozbije listing celého workspace) — `sanitizeWaylineName` v `services/djiCloud.ts`.
- DJI Cloud login bere surové heslo → per-user hesla jsou šifrována AES-256-GCM klíčem odvozeným z `JWT_SECRET` (`lib/encryption.ts`); změna `JWT_SECRET` zneplatní uložená DJI hesla.
- Rate limit je v SQLite tabulce `rate_limit_hits` (přežije restart Fly); globální 100 req/min/IP, `strictLimiter` 10/min na upload/generate.
- Service worker (PWA, `autoUpdate`) cachuje app shell; po deployi hlídej verzi/commit v About dialogu (`COMMIT_SHA` build arg). `/api/*` se záměrně necachuje.
- `SPEC.md` a `GUIDE.md` jsou zastaralé (SPEC tvrdí Leaflet/Vite 6; reálně Mapbox GL, Vite 8). Pravda je v kódu a `specs/`.
- Upstream workflow `docker-publish.yml` publikuje na Docker Hub `fcsonline/droneroute` — v tomto forku nepoužívat (NEOVĚŘENO, zda běží).

## Tajemství (jen názvy; hodnoty `node ~/.claude/scripts/vault.js get "<služba>"`)
- Env: `JWT_SECRET`, `MAPBOX_TOKEN`, `DJI_CLOUD_URL`/`DJI_CLOUD_USERNAME`/`DJI_CLOUD_PASSWORD`, `DJI_CLOUD_LIVE_HLS_BASE_URL`, `APP_URL`, `SMTP_*`, `GOOGLE_CLIENT_ID`, `SENTRY_DSN`, `BOOTSTRAP_TOKEN`, `ADMIN_EMAIL`, GitHub secret `FLY_API_TOKEN`. Lokální `.env` a `.env.dji-cloud-local` už existují (necat, nevypisovat).
- Trezor (`vault.js get "<klíč>"`, klíče jako v `vault.js list`): `SkyData - droneroute/JWT_SECRET`, `SkyData/MAPBOX_TOKEN`, `SkyData/DJI_WEB_PILOT_PASSWORD` (web účet DJI Cloudu), `SkyData/DJI_PILOT_MQTT_PASSWORD`, `SkyData/EMQX_DASHBOARD_PASSWORD`, `SkyData/BOOTSTRAP_TOKEN`; dále `_nalezeno/DJI_CLOUD_PASSWORD-…`. Který klíč přesně odpovídá produkčnímu Fly secretu: NEOVĚŘENO.

## Údržba
Když měníš architekturu, napojení, datový model nebo nasazení, aktualizuj `docs/brain/` ve stejném commitu.
