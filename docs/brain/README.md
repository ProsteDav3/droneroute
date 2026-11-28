# SkyRoute — mapa projektu („mozek“)

Stav k 28. 11. 2026, `main` = `da3bb9a` (#179), verze 0.7.3 (`package.json`). Česky; cesty relativní ke kořeni `SkyData - droneroute/`. **NEOVĚŘENO** = nepotvrzeno v kódu.

## Účel
SkyRoute (repo „droneroute“) je webový plánovač waypointových misí pro DJI drony. Pilot na mapě (Mapbox GL) klade waypointy, POI, budovy a překážky, generuje šablony (orbit, fasáda, grid, koridor, větrná turbína, solární pole, pencil), kontroluje vzdušný prostor a počasí a exportuje KMZ ve formátu DJI WPML 1.0.6, který přijme Pilot 2 na RC Plus 2 s Matrice 4T. Mise lze uložit (SQLite), sdílet odkazem/embedem, nahrát přímo do vlastního DJI Cloudu SkyData a sledovat let (MQTT telemetrie, HMS, média, živé video). Fork `fcsonline/droneroute` pod `ProsteDav3/droneroute`, vlastní větev vývoje dělá David Vrba (od 7/2026 přebrandováno na SkyRoute, `changelog/2026-07-15-skyroute-rebrand.md`). Používají piloti firmy SkyData; veřejně `https://skyroute.skydata.cz` (`packages/frontend/index.html`, `packages/cli/package.json`).

## Soubory mozku
| Soubor | Obsah |
|---|---|
| `components.md` | běžící části, kde a jak běží, porty |
| `data.md` | SQLite schéma, soubory, zdroje pravdy, zálohy |
| `integrations.md` | DJI Cloud (REST + MQTT), Mapbox, počasí, vzdušný prostor, Google, SMTP, Sentry, vztah k `../SkyData` |
| `modules.md` | mapa kódu, „kam sáhnout, když…“ |
| `flows.md` | klíčové toky end-to-end |

## Diagram komponent
```mermaid
flowchart LR
  subgraph Browser["Prohlížeč pilota (PWA)"]
    SPA["React SPA (packages/frontend)"]
    LS[("localStorage: koncept mise")]
  end
  subgraph Fly["Fly.io skydata-droneroute-kcp (ams)"]
    API["Express API + statika (packages/backend/src/index.ts)"]
    DB[("SQLite /app/data/droneroute.db")]
    MQTTB["mqttTelemetry bridge (in-memory)"]
  end
  CLI["CLI @prostedav3/droneroute (packages/cli)"]
  RC["RC Plus 2 / DJI RC (USB, ADB)"]
  subgraph Hetzner["Hetzner 178.105.172.30 (SkyData)"]
    DJIC["DJI Cloud stack dji-cloud.skydata.cz (Docker: API, MySQL cloud_sample, MinIO dji-wayline, EMQX, RTMP/HLS relay)"]
  end
  Mapbox[("Mapbox API")]
  Ext[("Open-Meteo, MET Norway, NOAA SWPC, ŘLP ČR, ENAIRE, DGAC, NATS")]
  Google[("Google Identity (jen SELF_HOSTED=false)")]
  SMTP[("SMTP (reset hesla)")]
  Sentry[("Sentry (volitelné)")]
  Portal["../SkyData web + portál (Vercel, files.skydata.cz)"]

  SPA -- "/api (cookie JWT)" --> API
  SPA -- "tiles/styly/geocoding" --> Mapbox
  API --> DB
  API -- "REST login/upload/list (x-auth-token)" --> DJIC
  MQTTB -- "MQTT mqtts :8883 sys/product/+/status, thing/product/+/osd" --> DJIC
  API -- "SSE /api/dji-cloud/telemetry/stream" --> SPA
  API --> Ext
  API --> Google
  API --> SMTP
  API --> Sentry
  CLI -- "ADB push KMZ" --> RC
  CLI -- "Bearer JWT, POST /api/missions + /api/dji-cloud/upload" --> API
  DJIC -. "Pilot 2 Cloud tab, wayline knihovna" .-> RC
  DJIC -. "ruční export fotek/videí z MinIO" .-> Portal
```
Šipky přerušované = žádné automatické napojení v kódu (viz `integrations.md`).

## Slovníček
- **Mission / wayline / KMZ** — mise = `Mission` v `packages/shared/src/types.ts`; wayline = soubor mise v DJI Cloudu; KMZ = ZIP s `wpmz/template.kml` + `wpmz/waylines.wpml` (`backend/src/lib/wpml.ts`).
- **WPML** — DJI Waypoint Markup Language, namespace `http://www.dji.com/wpmz/1.0.6`.
- **POI** — bod zájmu, na který míří kamera/dron (`PointOfInterest`, `headingMode: towardPOI`).
- **Template** — generátor waypointů (`frontend/src/lib/templates.ts`: orbit, grid, facade, pencil, corridor, turbine, solar).
- **Building** — obrys budovy s výškou; základ pro doporučený orbit a „reflow“ trasy při změně budovy (`lib/buildingReflow.ts`).
- **Reflow / lock** — zamčené waypointy zůstanou, zbytek trasy se přepočítá (`#174`, `#176`).
- **Segment** — mise rozdělená na jednotlivé úseky WP→WP, každý jako samostatný let (time-lapse série) (`backend/src/services/missionSegments.ts`).
- **Workspace / DJI Cloud** — referenční platforma DJI Cloud API (Pilot 2 „Open Platforms“); `workspace_id` vrací login.
- **HMS** — Health Management System, varování letadla.
- **OSD** — on-screen data, telemetrie po MQTT.
- **EGM96 / AGL / relativeToStartPoint** — režimy výšky (`HeightMode`).
- **Self-hosted vs. cloud** — `SELF_HOSTED` (default `true`): cloud režim zapíná Google login, ověření e-mailu, admin panel (`ADMIN_EMAIL`).
- **Klient** — volný text `missions.client` pro třídění misí (např. kód klienta), ne vazba na portál SkyData.
