# Integrace

| Systém | Směr | Protokol / autentizace | Kde v kódu | Pozn. |
|---|---|---|---|---|
| **DJI Cloud SkyData** (`dji-cloud.skydata.cz`, Hetzner `178.105.172.30`, Docker stack `stack-*`) | ven | REST; `POST /manage/api/v1/login` `{username,password,flag:1}` → `access_token`, `workspace_id`, `mqtt_username/password`; dál hlavička `x-auth-token`. Env `DJI_CLOUD_URL`, `DJI_CLOUD_USERNAME`, `DJI_CLOUD_PASSWORD` (trezor `SkyData/DJI_WEB_PILOT_PASSWORD`) nebo per-user účet z `dji_cloud_accounts` | `packages/backend/src/services/djiCloud.ts` (`login` ř. 138, `resolveConfig` ř. 51), routy `routes/djiCloud.ts` | Login při KAŽDÉM volání (žádná cache tokenu). Bez env je funkce vypnutá (`isDjiCloudConfigured()` → `/api/config.djiCloudEnabled`, UI se schová). |
| — wayline knihovna | ven | `POST /wayline/api/v1/workspaces/{ws}/waylines/file/upload` (multipart), `GET …/waylines`, `DELETE …/waylines/{id}`, `PUT …/waylines/{id}/rename` | `uploadOne` (ř. 578), `listWaylines`, `deleteWayline`, `renameWayline` | Při kolizi jména: starý wayline se smaže a nahraje znovu, jinak jméno + časové razítko. Název ≤64 zn. Rename endpoint nemusí existovat → `WaylineRenameUnsupportedError`. |
| — zařízení, HMS, joby | ven | `GET /manage/api/v1/devices/{ws}/devices/bound`, `…/devices/hms`, `GET /wayline/api/v1/workspaces/{ws}/jobs` | `listBoundDevices`, `listHmsMessages`, `listWaylineJobs` | Jen první stránka (`page_size=50`). Zakládání jobů umí jen Dock → neimplementováno. |
| — média | ven | `GET /media/api/v1/files/{ws}/files`, `…/file/{id}/url` (HTTP redirect) | `listMediaFiles`, `getMediaFileDownloadUrl` | |
| — živé video | ven | `GET /manage/api/v1/live/capacity`, `POST /manage/api/v1/live/streams/start|stop` (RTMP, `url_type:1`); HLS URL = `DJI_CLOUD_LIVE_HLS_BASE_URL` + `{droneSn}/{payloadIndex}/{videoType}-0` | `listLiveCapacity`, `startLiveStream`, `stopLiveStream`, `buildHlsUrl` | Reference server občas vrací chybu u úspěšného startu (ošetřeno). |
| — telemetrie | ven (subscribe) | MQTT TLS `mqtts://<host>:8883`, údaje z loginu; témata `sys/product/+/status`, `thing/product/+/osd` | `services/mqttTelemetry.ts` (`connect`, `handleMessage`); SSE `GET /api/dji-cloud/telemetry/stream` (`routes/djiCloud.ts` ~ř. 490, heartbeat 30 s) | Vždy servisní účet, jedno spojení na proces, `reconnectPeriod` 10 s. |
| **Pilot 2 / RC Plus 2** | nepřímo | RC si bere wayline z DJI Cloudu (záložka Cloud) | — | Pilot 2 striktně validuje WPML 1.0.6 (komentář v `lib/wpml.ts`). |
| **RC přes USB** | ven | ADB push do `/sdcard/DJI/Mission/KML` (Pilot 2) nebo `/sdcard/Android/data/dji.go.v5/files/waypoint` (DJI Fly) | `packages/cli/src/{adb,device,upload,constants}.ts` | Cesta pro Pilot 2 neověřená na hardware (komentář v `constants.ts`). |
| **CLI → SkyRoute API** | dovnitř | `Authorization: Bearer <JWT>` (cookie `droneroute_token` je pro SPA); výchozí server `https://skydata-droneroute-kcp.fly.dev`; `DRONEROUTE_SERVER`/config | `packages/cli/src/{cloudUpload,login,config}.ts` | `--cloud` parsuje KMZ → mise → API upload. |
| **Mapbox** | ven z prohlížeče | token z `/api/config` (`MAPBOX_TOKEN`); tiles, styly, geocoding (CSP v `index.ts`) | `frontend/src/components/map/MapView.tsx`, `ui/location-search.tsx` | Token je viditelný klientovi; omezení na URL — NEOVĚŘENO. |
| **Počasí** | ven | Open-Meteo, MET Norway, NOAA SWPC (Kp); bez klíče | `services/weather.ts`, `routes/weather.ts` | `/api/weather/{forecast,wind-aloft,kp-index}` |
| **Vzdušný prostor** | ven | ŘLP ČR (`aim.rlp.cz`, `ibs.rlp.cz`, `aisview.rlp.cz`), ENAIRE ES, DGAC FR (WFS), NATS UK | `services/airspace/provider-*.ts`, registr `airspace/index.ts`, `routes/airspace.ts`, `routes/notam.ts` | `Promise.allSettled`; výpadek jednoho poskytovatele se tiše přeskočí. |
| **Google Identity** | ven | OAuth ID token, `GOOGLE_CLIENT_ID` (jen `SELF_HOSTED=false`) | `routes/auth.ts` `POST /api/auth/google` | |
| **SMTP** | ven | nodemailer; `SMTP_HOST/PORT/USER/PASSWORD/FROM`, `APP_URL` pro odkaz v resetu | `services/emailService.ts`, `routes/auth.ts` (`/forgot-password`) | Bez SMTP se odkaz jen zaloguje. `APP_URL` se nikdy neodvozuje z Host hlavičky. |
| **Sentry** | ven | `SENTRY_DSN`, `VITE_SENTRY_DSN`; bez nich vypnuto | `backend/src/lib/sentry.ts`, `frontend/src/lib/sentry.ts` | |
| **GitHub / Fly.io** | CI | `flyctl deploy` z `main`, secret `FLY_API_TOKEN` | `.github/workflows/fly-deploy.yml` | Build arg `COMMIT_SHA` → About dialog. |

## Vztah k repozitáři `../SkyData` (web + klientský portál)
Grepem přes `../SkyData` (bez `node_modules`, `.next`, `.git`): **žádný kód ani konfigurace tam neodkazuje na SkyRoute/droneroute/DJI Cloud** a SkyRoute neodkazuje na `../SkyData` (jen odkaz na `www.skydata.cz` v `AboutDialog.tsx`). Jsou to dvě samostatné aplikace jedné firmy:

| | `../SkyData` | `SkyData - droneroute` |
|---|---|---|
| Co | firemní web + klientský portál + admin (Next.js 16, React 19, Vercel); souborová služba `services/portal-files` | plánovač misí SkyRoute (Express + React/Vite) |
| Hosting | Vercel + Hetzner `178.105.172.30` (`files.skydata.cz`, systemd `skydata-portal`) | Fly.io `skydata-droneroute-kcp` (`ams`) |
| DB | MariaDB na Hetzneru (od 22. 11. 2026, paměť `skydata-db-presun-hetzner`) | vlastní SQLite na Fly volume |
| Přihlášení | vlastní admin + zákaznické odkazy `/zakaznik/<kód>/<klíč>` | vlastní uživatelé (JWT cookie, volitelně Google, TOTP 2FA) |

Co je společné (mimo kód):
1. **Značka a doména** — barvy/typografie skydata.cz (`packages/frontend/src/index.css`, `changelog/2026-07-15-skyroute-rebrand.md`) a subdoména `skyroute.skydata.cz` (`changelog/2026-07-15-skyroute-domain.md`: Fly cert přidán ručně; DNS záznam NEOVĚŘENO).
2. **Hetzner server `178.105.172.30`** hostí DJI Cloud (Docker `stack-mysql-1` DB `cloud_sample`, `stack-minio-1` bucket `dji-wayline`, `dji-cloud.skydata.cz`), souborovou službu portálu i MariaDB webu. SkyRoute na něj míří jen přes veřejné API DJI Cloudu.
3. **Tok mise → klient je ruční:** plán v SkyRoute → wayline v DJI Cloudu → let → fotky/videa v MinIO (`media_file`) → ruční stažení (paměť `dji-cloud-kmz-a-fotky`) → nahrání do portálu pro klienta (`../SkyData/docs/portal-nasazeni.md`). Automatické napojení neexistuje.
4. **Kód klienta:** portál páruje videa na události kalendáře začínající kódem klienta (např. `KCP: Mise 1`); Fly app je `…-kcp` a komentář v `packages/shared/src/types.ts` ř. 78 zmiňuje „Congress Centre“ → pravděpodobně klient KCP — NEOVĚŘENO. `missions.client` je volný text bez vazby na portál.
5. **Trezor** — klíče pod `SkyData/…` (`MAPBOX_TOKEN`, `DJI_WEB_PILOT_PASSWORD`, `DJI_PILOT_MQTT_PASSWORD`, `EMQX_DASHBOARD_PASSWORD`, `BOOTSTRAP_TOKEN`) a `SkyData - droneroute/JWT_SECRET`.

Jiné projekty v `/Users/claude/Projekty`: žádné ověřené přímé napojení (celostromové hledání vypršelo). Trezor u `_nalezeno/DJI_CLOUD_PASSWORD-…` uvádí „používá i: Mark-LVII, dji“ → Jarvis (Mark-LVII) pravděpodobně čte DJI Cloud — NEOVĚŘENO.
