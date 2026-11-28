# Moduly (mapa kódu)

## `packages/shared` — typy a konstanty
`src/types.ts` (jediný soubor, `main` = `dist/types.js`): `Mission`, `MissionConfig`, `Waypoint`, `WaypointAction` (+ `ActionType`, parametry akcí), `PointOfInterest`, `Obstacle`, `Building`, `TemplatePreset`, `SharedMission`, `UserPreferences`, `DRONE_MODELS` (Matrice 4T výchozí, ř. ~237), `DEFAULT_MISSION_CONFIG`, `DEFAULT_WAYPOINT`, `CAMERA_SETTLE_SECONDS`, `DEFAULT_MAP_VIEW`. Po změně vždy `npm run build -w packages/shared`.

## `packages/backend/src` — Express API
| Oblast | Odpovědnost | Klíčové soubory |
|---|---|---|
| Start | pořadí middlewarů, `/api/config`, SPA fallback, `/embed/:token` | `index.ts` |
| `models/db.ts` | schéma + migrace + seed | `initDb`, `getDb` |
| `middleware/` | JWT (cookie `droneroute_token` nebo Bearer), ban/token_version/e-mail ověření; rate limity v SQLite | `auth.ts` (`authMiddleware`, `optionalAuth`), `rateLimit.ts` (`globalLimiter`, `strictLimiter`, `authLimiter`, …), `sqliteRateLimitStore.ts` |
| Účty | registrace, login, Google, reset hesla, TOTP 2FA, bootstrap token | `routes/auth.ts` (`BOOTSTRAP_TOKEN` ř. ~57), `services/authService.ts` (JWT 7 d), `services/emailService.ts`, `routes/admin.ts` (cloud režim) |
| Mise | CRUD, složky/klient, verze (max 20), duplikace, bulk delete, segmentové mise | `routes/missions.ts`, `services/missionValidation.ts`, `services/missionSegments.ts` |
| Sdílení | share token, klon, komentáře, embed | `routes/shared.ts` |
| KMZ / WPML | generování a import | `routes/kmz.ts`, `services/kmzGenerator.ts` (JSZip/archiver), `lib/wpml.ts` (`buildTemplateKml` ř. 364, `buildWaylinesWpml` ř. 468), `services/kmzParser.ts`, `lib/actionParams.ts` |
| DJI Cloud | upload, knihovna, zařízení, HMS, joby, média, live, účet | `routes/djiCloud.ts` (vše pod `/api/dji-cloud`), `services/djiCloud.ts`, `lib/encryption.ts` |
| Telemetrie | MQTT most + záznam stopy | `services/mqttTelemetry.ts`, `services/flightTrack.ts` |
| Prostředí | počasí, vzdušný prostor, NOTAM | `services/weather.ts`, `services/airspace/*`, `routes/{weather,airspace,notam}.ts` |
| Compliance | nálety, SORA-lite, povolení | `routes/{flightLogs,riskAssessments,permits}.ts`, `services/complianceValidation.ts` |
| Ostatní | preference, presety šablon, health, OpenAPI | `routes/{preferences,templatePresets,health}.ts`, `lib/openapi.ts` (swagger jen mimo produkci) |
| Průřez | logger (pino, redakce), chybový handler s `requestId`, Sentry | `lib/{logger,errorHandler,sentry}.ts` |

Testy jsou vedle kódu (`*.test.ts`, vitest, forky, DB `:memory:`).

## `packages/frontend/src` — React SPA
| Oblast | Odpovědnost | Klíčové soubory |
|---|---|---|
| Stav | Zustand stores: mise (nejvíc logiky: výběr, zámky waypointů, undo/redo, reflow budov), DJI Cloud, auth, preference, počasí, vzdušný prostor | `store/missionStore.ts` (~1480 ř.), `djiCloudOpsStore.ts`, `flightTrackStore.ts`, `authStore.ts`, `configStore.ts`, `missionDraft.ts` |
| Mapa | Mapbox GL, kreslení, markery, 3D budovy, kamerový frustum, překryvy | `components/map/MapView.tsx` (~1690 ř.), `*DrawHandler.tsx`, `TemplatePreview.tsx`, `TemplateConfigPanel.tsx` + `template-config/*Fields.tsx` |
| Šablony | generátory waypointů a matematika orbit/framing/standoff | `lib/templates.ts` (~3200 ř.: `generateOrbit` ř. 2237, `generateGrid`, `generateFacade`, `generatePencil`, `generateCorridor`, `generateTurbineInspection`, `generateSolarSurvey`), `lib/geo.ts` |
| Budovy | reflow trasy při změně budovy / zámky | `lib/buildingReflow.ts` (`computeBuildingReflow`), `hooks/useBuildingReflowProposal.ts`, `components/waypoint/BuildingReflowBar.tsx` |
| Akce kamery | photo/video/cinema přepínání, kontrola záznamu | `lib/captureActions.ts`, `components/waypoint/{ActionEditor,BulkActionToolbar}.tsx` |
| Terén / simulace / statistiky | AGL, kolize s terénem, přelet, PDF | `lib/{terrain,flightSimulation,flightStats,pdfReport,preflightChecklist*}.ts` |
| Soubory misí | uložit, export KMZ/segmenty, upload do DJI Cloudu, import | `hooks/useMissionFileActions.ts` (`handleUploadToDjiCloud` ř. 279, `handleUploadSegmentsToDjiCloud` ř. 314, `handleImport` ř. 356) |
| DJI panely | knihovna waylinů, zařízení/HMS, média, live video, stopa letu | `components/mission/Dji*Panel.tsx`, `FlightTrackPanel.tsx`, `components/map/DjiTelemetryMarkers.tsx`, `FlightTrackOverlay.tsx` |
| Účty / admin | login gate, účet, DJI účet, admin | `components/auth/*`, `pages/AdminPage.tsx` |
| Sdílené stránky | `/shared/:token`, `/embed/:token`, seznam tras | `components/routes/*` |
| API klient | fetch s cookie, ošetření bana | `lib/api.ts` |
| Brand | navy/cyan tokeny | `index.css`, `public/skyroute-*.svg` |

## `packages/cli`
`src/index.ts` (commander), `device.ts` + `adb.ts` + `upload.ts` (USB/ADB), `kmzParser.ts` (KMZ → mise JSON), `cloudUpload.ts` + `login.ts` + `config.ts` (REST do SkyRoute), `constants.ts` (cesty na RC).

## Kam sáhnout, když…
- **Pilot 2 odmítne KMZ** → `backend/src/lib/wpml.ts` + `wpml.test.ts`; porovnej s KMZ z reálného RC.
- **Kamera nemíří / gimbal** → `lib/wpml.ts` (heading, gimbal), `frontend/src/lib/templates.ts` (pitch výpočty), `captureActions.ts`.
- **Nový typ šablony** → `templates.ts` (generátor + test), `components/map/template-config/`, `*DrawHandler.tsx`, `specs/templates.md`.
- **Nová DJI Cloud funkce** → `services/djiCloud.ts` (+ `.test`), `routes/djiCloud.ts`, `djiCloudOpsStore.ts`, panel; musí fungovat bez env (vypnout UI přes `djiCloudEnabled`).
- **Nový sloupec/tabulka** → `models/db.ts` (idempotentně), validace v `services/*Validation.ts`.
- **Nová env proměnná** → `.env.example`, tento mozek, případně `fly secrets`.
- **Text v UI** → sentence case, česky; po změně specs + changelog.
- **Nasazení / verze** → `fly.toml`, `Dockerfile`, `.github/workflows/fly-deploy.yml`, verze ve všech `package.json` (CLI musí odpovídat).
