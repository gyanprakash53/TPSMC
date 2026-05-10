# TPSMC Full-Flow Project Notes

## Current System

TPSMC connects ESP32 sensors, a PYNQ-Z2 FPGA edge processor, MQTT, Flask APIs, and a live Mapbox dashboard.

Primary flow:

1. ESP32 reads PIR, microphone, MQ-135 gas, and vibration sensors.
2. ESP32 sends `DATA,PIR,MIC_AVG,MIC_PEAK,GAS,VIB` over UART2 to PYNQ-Z2.
3. PYNQ bridge writes sensor values to FPGA registers and reads processed alert outputs.
4. PYNQ publishes processed JSON to MQTT topic `traffic/edge`.
5. Flask consumes MQTT data and serves the dashboard/API.

## Change Log

### 2026-05-09 - Full-flow alignment fixes

- ESP32 firmware now sends production sensor packets over UART2 using GPIO17/GPIO16 for PYNQ wiring while keeping USB serial for debug.
- FPGA IIR filter scaling was corrected so hardware thresholds match simulation behavior.
- Verilog siren testbench case was fixed so siren does not accidentally trigger the higher-priority accident path.
- `pyserial` was added to `requirements.txt`.
- MQTT, UART, location, and bitstream settings can now be overridden with environment variables.

### 2026-05-09 - LifeAlert-inspired emergency response layer

Implemented a cancellable emergency dispatch workflow for accident cases:

- `ACCIDENT_CRITICAL` or `flag_accident=true` starts a 20-second countdown.
- Dashboard shows live emergency status, nearest hospital, victim blood type, contact count, and seconds remaining.
- Operator can cancel during countdown or dispatch immediately.
- If countdown expires, backend automatically dispatches the incident.
- Dispatch channel uses `FCM_PLUS_HOSPITAL_API` by default and switches to `SMS_FALLBACK` when `EMERGENCY_INTERNET_ONLINE=false`.
- New backend APIs:
  - `GET /api/emergency/status`
  - `POST /api/emergency/cancel`
  - `POST /api/emergency/dispatch`

Config options:

- `EMERGENCY_COUNTDOWN_SECONDS`
- `EMERGENCY_INTERNET_ONLINE`
- `VICTIM_NAME`
- `VICTIM_BLOOD_TYPE`
- `VICTIM_MEDICAL_NOTES`
- `EMERGENCY_CONTACT_1`
- `EMERGENCY_CONTACT_2`

### 2026-05-09 - Dashboard overlap fixes

- Updated dashboard sidebar layout so the added emergency dispatch panel gets its own grid/flex space.
- Added minimum height guards for emergency status and live alert feed.
- Added responsive mobile overrides so the sidebar stacks naturally instead of compressing panels.
- Synced `dashboard.html` and `templates/dashboard.html` so Flask serves the corrected UI.

### 2026-05-09 - Full dashboard anti-overlap pass

- Added final CSS overrides to neutralize earlier fixed `100vh` and `overflow:hidden` conflicts.
- Header stats now wrap/scroll safely instead of colliding with the brand or live clock.
- Map, route overlay, chart row, sidebar, emergency panel, and alert feed now use stable min-heights.
- Long hospital names, route labels, gauge values, and feed text now wrap inside their containers.
- Mobile/tablet layouts now stack map overlays, chart panels, and sidebar cards without clipping.

### 2026-05-09 - Expanded hospital map coverage

- Added multiple Bengaluru hospital markers to the Mapbox dashboard.
- Hospital popups now show facility type and phone number.
- Backend emergency dispatch nearest-hospital list now matches the map hospital set.
- Synced `dashboard.html` and `templates/dashboard.html` after the map update.

### 2026-05-09 - Google Places 100km hospital loading

- Added `GET /api/hospitals` to load hospitals from Google Places within a configurable radius.
- Dashboard now calls `/api/hospitals?radius_km=100` and renders returned hospitals as map markers.
- Google Nearby Search is tiled across a configurable grid because one Nearby Search request is limited to 50km and paginates only a limited number of results.
- Hospital coverage now uses multiple search keywords: hospital, emergency hospital, trauma center, multispeciality hospital, and medical college hospital.
- Results are deduped by Google `place_id`, sorted by distance, and cached for 12 hours.
- Dashboard shows the hospital count/source so it is visible when Google data or seeded fallback is being used.
- If `GOOGLE_MAPS_API_KEY` is not set or Google fetch fails, the dashboard uses the seeded hospital list.

Config options:

- `GOOGLE_MAPS_API_KEY`
- `HOSPITAL_CENTER_LAT`
- `HOSPITAL_CENTER_LNG`
- `HOSPITAL_RADIUS_KM`
- `HOSPITAL_CACHE_TTL_SECONDS`
- `HOSPITAL_SEARCH_GRID`
- `HOSPITAL_SEARCH_KEYWORDS`

### 2026-05-09 - Generic signal and route priority intelligence

- Removed odd-even policy display from the active decision panel for now.
- Extended `/api/intelligence` with generic `signal_action`, `route_safety_score`, `route_free_flow_score`, `recommended_route_mode`, and `route_reasons`.
- Dashboard now shows signal action and route safety instead of odd-even policy.
- Route cards now label safest/free-flow alternatives and include safety/flow scores.
- Priority logic uses alert severity, predicted density, crowd level, pollution risk, noise, and traffic score.

## Project Rule

Whenever a new feature, component, API, workflow, or major fix is added, update this README under `Change Log` with:

- Date
- What changed
- Files or APIs affected
- Any setup/config values needed for demo

### 2026-05-09 - Incident Timeline, Manual Control, Hospital Capacity, Alert Confidence

Added four new features:

**1. Incident Timeline**
- Backend logs lifecycle events: `ACCIDENT_DETECTED`, `COUNTDOWN_STARTED`, `HOSPITAL_ASSIGNED`, `USER_CANCELLED`, `DISPATCH_SENT`.
- New API: `GET /api/incidents/timeline?location=&limit=20` — returns events in reverse-chronological order.
- Dashboard shows a scrollable timeline inside the Emergency Dispatch panel.
- Files: `app.py`, `dashboard.html`, `templates/dashboard.html`

**2. Manual Control Mode**
- Operator can override signal at any junction with `FORCE_RED`, `EXTEND_GREEN`, `CLEAR_CORRIDOR`, or `NORMAL`.
- New APIs:
  - `POST /api/control/manual` — body: `{location, mode, duration_seconds}`
  - `GET /api/control/status?location=` — returns active overrides with expiry
- Overrides annotate `/api/intelligence` with `manual_override_active`, `manual_override_mode`, `manual_override_expires_in`.
- Overrides auto-expire after `duration_seconds`.
- Dashboard shows 4 override buttons and active override status.
- Files: `app.py`, `dashboard.html`, `templates/dashboard.html`

**3. Hospital Capacity Simulation**
- Each hospital now has `capacity_status` (`TRAUMA_READY`/`AVAILABLE`/`BUSY`), `available_beds`, and `eta_minutes`.
- Seeded hospitals have default capacity; Google Places hospitals get simulated values.
- Emergency dispatch now uses `best_hospital()`: `TRAUMA_READY` > `AVAILABLE` > shortest ETA. Avoids `BUSY` unless no alternative.
- Hospital popups show Status, Beds, ETA. Emergency panel shows assigned hospital capacity.
- Files: `app.py`, `dashboard.html`, `templates/dashboard.html`

**4. Alert Confidence Score**
- Backend calculates confidence (0-100%) based on sensor data: vibration, mic_peak, crowd, signal phase, gas/AQI, noise.
- `/api/intelligence` returns `alert_confidence` and `confidence_factors`.
- Dashboard shows confidence percentage with color-coded bar and factor list in the intelligence panel.
- Files: `app.py`, `dashboard.html`, `templates/dashboard.html`

### 2026-05-09 - Data-derived congestion scoring (no fake/random values)

Replaced all fake/random/hardcoded congestion scoring with a deterministic backend model.

**Backend (`app.py`):**
- New `compute_congestion_score(payload, location, is_online)` function with weighted scoring:
  - crowd/PIR: 0-35 pts, alert severity: 0-30 pts, signal delay: 0-15 pts, pollution/AQI: 0-10 pts, noise: 0-5 pts, trend: 0-5 pts
- `/api/map` now returns per-junction: `congestion_score`, `congestion_level` (LOW/MEDIUM/HIGH/CRITICAL), `data_source` (live_sensor/stale_sensor/offline/demo_fallback), `score_factors` (list of reason strings)
- `/api/intelligence` uses the same `compute_congestion_score()` instead of a rush-hour heuristic; adds `congestion_score`, `congestion_level`, `congestion_data_source`, `congestion_factors` to response
- History trend analysis: last 5 readings determine "rising crowd trend", "falling congestion", or "stable recent flow"
- `simulate_hospital_capacity()` random usage gated behind `TPSMC_DEMO_MODE`; deterministic by default

**Frontend (`dashboard.html`):**
- Removed client-side `congestionScore()` function entirely
- All congestion scoring now uses `j.congestion_score` from backend API
- Removed hardcoded fake scores (`junction_A: 84, junction_B: 62, junction_C: 38`)
- Removed fake data fabrication for offline junctions (no more `score - 18` crowd, `score * 1.7` AQI, `44 + score * 0.45` noise)
- Popups now show `congestion_level`, `score_factors`, and `data_source` badge for offline/demo junctions
- Charts use real sensor values only (no fabricated fallbacks)

**Config:**
- `TPSMC_DEMO_MODE` (env var, default `false`) — enables demo fallback scores for offline junctions
- `STALE_SENSOR_SECONDS` (env var, default `60`) — threshold for marking sensor data as stale

**Verification:**
- 0 `congestionScore()` calls remain in dashboard
- 0 `Math.random` / fake score patterns in dashboard
- `dashboard.html` and `templates/dashboard.html` hashes match

### 2026-05-09 - Expanded Coverage to Major Bengaluru Junctions

Updated `JUNCTION_COORDS` in `app.py` to cover major Bengaluru traffic bottlenecks:
- **Added:** Silk Board Junction (`12.9173`, `77.6228`)
- **Added:** Hebbal Junction (`13.0292`, `77.5859`)
- **Added:** KR Puram Junction (`13.0007`, `77.6753`)
- **Added:** Marathahalli Junction (`12.9562`, `77.7019`)
- (Existing: MG Road, Indiranagar, Koramangala)

### 2026-05-09 — ACAT-Inspired UI Overhaul

Complete visual redesign inspired by ACAT (Arkansas Crash Analytics Tool) reference:
- **Color palette**: Shifted from blue/teal to deep maroon/red theme (`#8b1a1a`, `#c0392b`)
- **Header**: Bold red gradient (`#6b0f0f → #a02020`) with white text
- **KPI cards**: Dark panels with red left-border accent (`border-left: 3px solid #8b1a1a`)
- **Panels/tiles**: Deep black backgrounds (`#0a0a0f`, `#111118`) with subtle red borders
- **Nav tabs**: Red-tinted active state replacing blue gradient
- **Map overlay**: Repositioned to bottom-right, compact 260px width
- **Map buttons**: Dark red-border styling with hover effects
- **Grid lines**: Subtle red scanline overlay replacing teal
- Files: `dashboard.html`, `templates/dashboard.html`

### 2026-05-09 — Junction Focus Mode

Click-to-focus interaction for junction markers:
- **Click any junction**: Zooms to 16x, hides all other markers (smooth fade), filters congestion layer
- **"◀ BACK TO ALL" button**: Exits focus mode, restores all markers, zooms to city view
- Focus persists across poll updates (markers re-hidden automatically)
- Works with both DOM markers and congestion-ring layer clicks
- Files: `dashboard.html`, `templates/dashboard.html`

### 2026-05-09 — ML Route Engine (TPSMC-RouteNet v1.0)

Pure-Python ML route suggestion engine — no sklearn/torch required:
- **`route_model.py`** — new module:
  - `predict_safety_risk()` — 2-layer MLP (5 inputs → 4 hidden ReLU → sigmoid) scoring risk 0–1
  - `build_graph()` — haversine-distance weighted junction graph (8km radius)
  - `dijkstra()` — shortest path with pluggable weight function
  - `suggest_routes()` — runs both shortest (distance) and safest (ML-weighted) Dijkstra, returns comparison
  - `rank_junctions()` — ranks all junctions by ML safety risk for dashboard display
- **`app.py`** — two new endpoints:
  - `GET /api/route-suggest?origin=<id>&destination=<id>` — ML route comparison
  - `GET /api/route-rank` — all junctions ranked by safety score
- **`dashboard.html`** — new bottom panel:
  - **ML Route Suggester**: origin/destination dropdowns + Compute button → shows shortest vs safest path with per-node risk dots
  - **Junction Safety Ranking**: live bar chart ranked by ML risk score, polls every 10s
- MLP input features: `[congestion_norm, alert_severity, crowd_norm, aqi_norm, noise_norm]`
- Risk labels: SAFE (<0.35), MODERATE (0.35–0.65), RISKY (>0.65)

---

### 2026-05-10 — Dashboard UI: ML Route Panel & Traffic Layer Overlap Fixes

Fixed multiple UI overlap issues in `dashboard.html` related to the ML Route floating panel, Traffic Layer button, and map route line rendering.

---

#### 1. ML Route Panel Repositioned (Right-Center of Map)

**Problem:** The ML Route floating panel (`#ml-map-panel`) was positioned at `left: 10px; top: 56px` — directly overlapping the map toolbar buttons row (specifically the `TRAFFIC LAYER` button on a wrapped second line).

**Fix:**
- Moved `.ml-map-panel` to `right: 10px; top: 50%; transform: translateY(-50%)` — vertically centered on the right side of the map.
- The panel now sits between the congestion overlay (top-right) and the bottom edge, with no visual collision with any toolbar button.
- Width increased from `230px` to `242px` for better readability.

**Files:** `dashboard.html`

---

#### 2. ML Collapsed Tab Button Repositioned (Right-Center)

**Problem:** The brain-icon tab button (`#ml-tab`, shown when ML panel is collapsed) was also at `left: 10px; top: 56px`, overlapping the `TRAFFIC LAYER` map button.

**Fix:**
- Moved `.ml-tab` to `right: 10px; top: 50%; transform: translateY(-50%)` — mirrors the expanded panel position so collapse/expand is seamless.

**Files:** `dashboard.html`

---

#### 3. Map Toolbar Buttons Fixed to Single Row

**Problem:** The `.map-tools` container had `max-width: min(560px, ...)` which caused the five toolbar buttons (MY LOCATION, ALTERNATE ROUTES, CLEAR ROUTE, RESET DEMO, TRAFFIC LAYER) to wrap onto a second row at certain viewport widths. The wrapped second row visually overlapped the ML tab button on the left.

**Fix:**
- Increased `.map-tools` max-width from `560px` to `min(760px, calc(100% - 32px))`.
- Added `flex-wrap: nowrap !important` to force all buttons into a single horizontal row.

**Files:** `dashboard.html`

---

#### 4. Congestion Overlay Panel Height Constrained

**Problem:** The right-side congestion overlay panel (`map-overlay-panel`) could grow to fill the full map height, leaving no visual space for the ML panel.

**Fix:**
- Capped `max-height` of `.map-overlay-panel` to `calc(46% - 24px)` in the ACAT layout so the top half is reserved for the congestion overlay and the middle/bottom is available for the ML panel.

**Files:** `dashboard.html`

---

#### 5. Route Lines Offset from Traffic Layer Lines

**Problem:** Hospital alternate route lines and ML route lines (shortest/safest) were drawn directly on top of the Mapbox traffic layer road lines. At zoom levels 13–16 they were indistinguishable from each other.

**Fix applied to Hospital Routes:**
- Each route (index 0, 1, 2) now gets a `line-offset` of `6px`, `11px`, `16px` respectively — shifting them to the right of the road centerline.
- An additional glow/outline layer (`hospital-route-glow-N`) with `line-blur: 4` and low opacity (0.15) is drawn behind each route for visual halo.
- `clearHospitalRoute()` now also removes the glow layers.

**Fix applied to ML Routes:**
- `ml-shortest-route` gets `line-offset: -7` (shifted left of road center) with a matching `ml-shortest-route-glow` layer.
- `ml-safest-route` gets `line-offset: -13` (shifted further left) with a matching `ml-safest-route-glow` layer.
- Both ML layers use `map.moveLayer()` to ensure they render above the traffic tile layer in the Mapbox rendering stack.

**Traffic layer dimming:**
- When ML routes are drawn, the Mapbox traffic line layer opacity is reduced from `0.88` → `0.45` for better route contrast.
- When routes are cleared (`CLEAR ROUTE` button), traffic opacity is restored to `0.88`.

**Files:** `dashboard.html`

---

#### Summary of Affected CSS Classes / JS Functions

| Area | What Changed |
|---|---|
| `.ml-map-panel` | Repositioned: `left/top` → `right: 10px; top: 50%` |
| `.ml-tab` | Repositioned: `left/top` → `right: 10px; top: 50%` |
| `.map-tools` | `max-width` widened, `flex-wrap: nowrap` added |
| `.map-overlay-panel` (ACAT) | `max-height` capped to `46% - 24px` |
| `drawHospitalRoute()` | Added `line-offset` + glow layers per route |
| `drawRouteLines()` | Added `line-offset` + glow layers for ML routes |
| `clearHospitalRoute()` | Now also removes glow layers |
| `btn-clear-route` handler | Now removes ML glow layers + restores traffic opacity |

---

### 2026-05-10 — Map Toolbar Button Order Fix

**Problem:** The `TRAFFIC LAYER` button was the last button in the map toolbar, separated visually from `RESET DEMO`.

**Fix:** Reordered map-tools buttons so `TRAFFIC LAYER` sits immediately before `RESET DEMO`:

```
MY LOCATION → ALTERNATE ROUTES → CLEAR ROUTE → TRAFFIC LAYER → RESET DEMO
```

No JavaScript changes needed — button IDs and event listeners are unchanged.

**Files:** `dashboard.html`

---

### 2026-05-10 — ML Route Panel Made Draggable

The ML Route + Safety floating panel (`#ml-map-panel`) can now be dragged anywhere inside the map area.

**How it works:**
- The panel header (`#ml-drag-handle`) acts as the drag handle — hover shows `grab` cursor, click+drag shows `grabbing`.
- A drag icon (`⠿`) is added to the left of the header title as a visual cue.
- On first drag, the panel's CSS `right/top: 50%/transform` positioning is converted to explicit `left/top` pixel values so it can move freely.
- Panel is clamped within its parent container bounds — it cannot be dragged outside the map frame.
- Both **mouse** (desktop) and **touch** (mobile/tablet) events are supported.
- Close (`✕`) button still works normally — drag only triggers when clicking the header background or drag icon.

**Files affected:** `dashboard.html`

| CSS added | Purpose |
|---|---|
| `.ml-map-panel-header { cursor: grab }` | Grab cursor on header |
| `.ml-map-panel-header:active { cursor: grabbing }` | Grabbing cursor while dragging |
| `.ml-drag-icon` | Styles the `⠿` drag indicator |

| JS added | Purpose |
|---|---|
| `makeMlPanelDraggable()` IIFE | Attaches mousedown/mousemove/mouseup + touchstart/touchmove/touchend |
| `initAbsolutePosition()` | One-time conversion from CSS `right/transform` to `left/top` px on first drag |
| `clamp()` | Keeps panel within parent bounds |
