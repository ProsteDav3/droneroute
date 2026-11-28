# Klíčové toky

## 1. Plán mise → export KMZ
1. Pilot na mapě klade WP/POI nebo použije šablonu: `frontend/src/components/map/Template*Handler.tsx` → `lib/templates.ts` (`generateOrbit` …) → `store/missionStore.ts`.
2. Varování a kontroly: `hooks/useMissionWarnings.ts`, `lib/terrain.ts`, `components/mission/WarningsPanel.tsx`.
3. Export: `hooks/useMissionFileActions.ts` `handleExport` → `POST /api/kmz/generate` (`backend/src/routes/kmz.ts`, `strictLimiter`).
4. `services/missionValidation.ts` `validateMissionGeometry` → `services/kmzGenerator.ts` `generateKmzBuffer` → `lib/wpml.ts` `buildTemplateKml` + `buildWaylinesWpml` → ZIP (`wpmz/…`) zpět jako blob.

## 2. Nahrání mise do DJI Cloudu
1. Tlačítko → `handleUploadToDjiCloud` (`useMissionFileActions.ts` ř. 279) → `POST /api/dji-cloud/upload` (`routes/djiCloud.ts`; `strictLimiter` → `authMiddleware`).
2. Kontroly: `isDjiCloudConfigured()` (jinak 503), `validateMissionGeometry`, `buildMission`.
3. `generateKmzBuffer` → `uploadMissionToDjiCloud(name, kmz, userId)` (`services/djiCloud.ts`): `resolveConfig(userId)` (vlastní DJI účet z `dji_cloud_accounts`, jinak servisní z env) → `login` → `uploadOne`.
4. `uploadOne`: `sanitizeWaylineName` (≤64 zn.) → upload; při kolizi `findExistingWaylineByName` → smazání → opakovaný upload → záložně jméno s časovým razítkem.
5. Odpověď `{waylineName, warning: staleAimingWarning}`; pilot si misi vezme v Pilot 2 → Cloud.
Varianta „po úsecích“: `/upload-segments` → `missionSegments.buildMissionSegments` → `uploadSegmentsToDjiCloud` (při selhání `PartialSegmentUploadError` s počtem nahraných).

## 3. Uložení, verze a sdílení
`handleSave` → `POST/PUT /api/missions[/:id]` (`routes/missions.ts`) → řádek `missions` + snapshot v `mission_versions` (max 20) → `POST /api/missions/:id/share` (`routes/shared.ts`) vygeneruje `share_token` → veřejné `/shared/:token` (`SharedMissionPage.tsx`), `/embed/:token` (iframe bez `X-Frame-Options`), komentáře `POST /api/shared/:token/comments` (`commentLimiter`), klon `POST /api/shared/:token/clone`.

## 4. Živá telemetrie
1. `djiCloudOpsStore` otevře `fetch("/api/dji-cloud/telemetry/stream")` (SSE, `store/djiCloudOpsStore.ts` ~ř. 381).
2. Route volá `ensureTelemetryBridgeConnected()` → `getMqttSessionCredentials()` (servisní login) → `mqtt.connect(mqtts://…:8883)` → subscribe `sys/product/+/status`, `thing/product/+/osd`.
3. `handleMessage` → `upsert` do `Map` → `onTelemetryUpdate` listenery → SSE události do prohlížeče → `DjiTelemetryMarkers.tsx`.
4. Nahrávání trasy: `POST /api/dji-cloud/flight-track/start` → `startFlightTrackSession` → odběr telemetrie → bod do `flight_track_points` max po 2 s → `…/stop` → `FlightTrackOverlay.tsx` zobrazí stopu k misi.

## 5. Živé video
`DjiLiveVideoPanel.tsx` → `GET /live/capacity` (`listLiveCapacity`) → `POST /live/start` (`startLiveStream`, RTMP na relay DJI Cloudu) → odpověď s `hlsUrl` (`buildHlsUrl`, vyžaduje `DJI_CLOUD_LIVE_HLS_BASE_URL`) → přehrání HLS v prohlížeči → `POST /live/stop`.

## 6. Import KMZ
`handleImport` → `POST /api/kmz/import` (multer, 50 MB) → `services/kmzParser.ts` `parseKmz` (fast-xml-parser, převod akcí přes `lib/actionParams.ts`) → mise do store. Zachování parametrů akcí: commit `da3bb9a` (#179).

## 7. Orbit kolem budovy
Klik na budovu na mapě (`BuildingPolygon.tsx`, menu) → `templates.ts` `computeOrbitSeedForBuilding` / `orbitParamsForBuilding` (poloměr, výška, pitch, kontrola standoffu a FOV) → `generateOrbit` → WP s POI. Změna budovy: `computeBuildingReflow` → `BuildingReflowBar` navrhne přepočet, zamčené WP zůstanou (`missionStore` zámky, #174/#176).

## 8. Přihlášení
`POST /api/auth/login` (`authLimiter`) → bcrypt → (volitelně TOTP `/2fa/login`) → JWT 7 d do httpOnly cookie `droneroute_token` (`lib/authCookie.ts`) → `authMiddleware` při každém dotazu ověří ban, `token_version`, v cloud režimu e-mail. První účet: self-hosted registrace, případně `BOOTSTRAP_TOKEN`. Reset hesla: `/forgot-password` → e-mail (SMTP) nebo log → `/reset-password`.

## 9. Nasazení
Feature větev → PR (CI `ci.yml`: typecheck, lint, fmt, build, testy, Playwright, Docker build, changelog, `npm audit`) → merge Davidem do `main` → `fly-deploy.yml` → `flyctl deploy --remote-only --build-arg COMMIT_SHA` → Fly stroj se spustí při dotazu (auto-stop). Po deployi: PWA nabídne reload (commit d3ca094).

## 10. Mise z CLI
`npx @prostedav3/droneroute <soubor.kmz>`: bez `--cloud` ADB push na RC (`adb.ts`, `upload.ts`); s `--cloud` `parseKmzToMissionJson` → `cloudUpload.ts` → API SkyRoute `/api/dji-cloud/upload`.
