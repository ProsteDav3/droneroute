# Data

## Databáze
- **Typ:** SQLite (better-sqlite3 12, `journal_mode = WAL`), jeden soubor, žádný ORM, parametrizované `?` dotazy (`packages/backend/src/models/db.ts` `getDb()`).
- **Kde:** produkce = Fly volume `droneroute_data` → `/app/data/droneroute.db` (`fly.toml` `[[mounts]]`, `[env] DB_PATH`). Docker image `ENV DB_PATH=/app/data/droneroute.db`. Lokálně výchozí `packages/backend/data/genmap.db` (staré jméno; soubor v repu existuje, je v `.gitignore`; `CHANGELOG.md` „Unreleased“ přejmenoval výchozí na `droneroute.db`, kód `db.ts` ale pořád defaultuje na `genmap.db`). Testy/E2E `DB_PATH=:memory:`.
- **Připojení:** env `DB_PATH`. Žádný síťový přístup — k produkční DB jen přes Fly (`fly ssh console` / `fly sftp`) — **NEOVĚŘENO**, v repu nezdokumentováno.
- **Migrace:** žádné soubory; `initDb()` při každém startu (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE … ADD COLUMN` obalené try/catch kvůli idempotenci). Nové sloupce přidávej stejným vzorem. Před spuštěním skriptů zapisujících do DB ověř cíl (AGENTS.md „Environment variable safety“).
- **Zálohy:** v repu žádné — **NEOVĚŘENO**, jestli běží Fly snapshoty volume.
- **Seed:** při `ADMIN_EMAIL` + `SELF_HOSTED=true` + `NODE_ENV!=production` vznikne dev účet s heslem = e-mail (`db.ts` konec `initDb`); v cloud režimu dostane `ADMIN_EMAIL` `is_admin=1`.

## Datový model podle domén
| Doména | Tabulka → účel | Klíčové vztahy |
|---|---|---|
| Účty | `users` (id, email, `password_hash`, `google_id`, `email_verified`, `is_admin`, `is_banned`, `totp_secret`, `totp_enabled`, `token_version`, `last_login_at`) | `token_version` zneplatní všechny JWT po změně hesla (`middleware/auth.ts`) |
| | `password_reset_tokens` (hash tokenu, `expires_at`, `used`) | → `users.id` |
| | `user_preferences` (JSON `preferences`) | 1:1 `users` |
| | `audit_log` (admin akce: ban/promote…) | `admin_user_id`, `target_user_id` |
| Mise | `missions` (id, name, `client`, `folder`, `config`/`waypoints`/`pois`/`obstacles`/`buildings`/`template_groups` jako JSON TEXT, `share_token` unikátní, timestamps) | `user_id` → `users`; sloupec `user_id` je nullable (anonymní uložení přes `optionalAuth`) |
| | `mission_versions` (snapshot JSON, max 20 na misi — `MAX_VERSIONS_PER_MISSION` v `routes/missions.ts`) | → `missions.id`, mažou se s misí |
| | `mission_comments` (`share_token`, `author_name`, `text`) | komentáře ke sdílené misi |
| | `template_presets` (typ šablony + `params` JSON) | per user |
| Compliance | `flight_logs` (`flown_at`, `duration_minutes`), `mission_risk_assessments` (ground/air risk class, mitigations; 1:1 mise), `mission_permits` | `routes/flightLogs.ts`, `riskAssessments.ts`, `permits.ts` |
| DJI Cloud | `dji_cloud_accounts` (`user_id`, `dji_username`, `dji_password_encrypted` = `iv:tag:cipher` hex AES-256-GCM, `linked_at`) | per-user přihlášení na platformu; fallback = servisní účet z env |
| | `flight_track_sessions` (mission_id, user_id, `device_sn`, started/ended), `flight_track_points` (lat/lng, height, speed, battery; bod nejdříve po 2 s) | záznam skutečné trasy z MQTT (`services/flightTrack.ts`) |
| Provoz | `rate_limit_hits` (key, count, `reset_at`) — úložiště pro express-rate-limit | úklid `setInterval` v `sqliteRateLimitStore.ts` |

Mise = jeden řádek s JSON poli; tvary typů jsou v `packages/shared/src/types.ts` (`Mission`, `MissionConfig`, `Waypoint`, `WaypointAction`, `PointOfInterest`, `Obstacle`, `Building`, `TemplateGroupData`). Validace vstupu: `services/missionValidation.ts`, `services/complianceValidation.ts`.

## Soubory a úložiště
- **KMZ se neukládá** — generuje se za běhu z JSON mise (`services/kmzGenerator.ts`) a vrací jako Buffer; import KMZ jde přes multer `memoryStorage`, limit 50 MB (`routes/kmz.ts`).
- **Koncept mise** v prohlížeči: `localStorage` s debounced autosave (`frontend/src/store/missionDraft.ts`, banner `components/mission/DraftRecoveryBanner.tsx`).
- **Mapbox token** se čte z `/api/config` za běhu; lokálně v `.env`.
- **DJI Cloud strana** (mimo tento repo, server `178.105.172.30`): wayline soubory v MinIO bucketu `dji-wayline` (`wayline/<soubor>.kmz`), metadata v MySQL `cloud_sample.wayline_file`; fotky/videa z letů `cloud_sample.media_file` + MinIO — viz paměťová poznámka `dji-cloud-kmz-a-fotky`. SkyRoute k nim přistupuje jen přes REST API platformy, ne přímo do DB/MinIO.
- **Cache:** žádný Redis; telemetrie v paměti procesu (`Map` v `mqttTelemetry.ts`), ztrácí se při restartu/auto-stopu stroje.

## Zdroj pravdy
| Co | Kde |
|---|---|
| Plánované mise, sdílení, verze, compliance | SQLite SkyRoute |
| Wayline soubory, které uvidí Pilot 2 | DJI Cloud (MinIO + `wayline_file`); SkyRoute je jen odešle/přejmenuje/smaže; mezi SkyRoute `mission.id` a wayline `id` není uložená vazba |
| Skutečně nalétaná trasa | `flight_track_*` (SkyRoute) vs. originální data v DJI Cloudu (media/jobs) |
| Klienti a zakázky SkyData | `../SkyData` (MariaDB na Hetzneru); SkyRoute je nezná (`missions.client` je jen volný text) |
