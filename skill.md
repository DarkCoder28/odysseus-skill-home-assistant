---
name: home-assistant
description: Control and query Home Assistant entities, services, and state via the api_call tool
category: smart-home
when_to_use: |
  When the user asks to control or inspect their smart home: lights, switches, sensors, climate,
  locks, automations, scripts, media players, or any other Home Assistant entity.
tags: [home-assistant, smart-home, iot, automation]
requires_toolsets: [integrations]
status: published
version: 1.0.0
---

## When to Use

Use this skill whenever the user asks to:
- Turn on/off/dim lights or switches
- Check sensor readings (temperature, humidity, motion, etc.)
- Run automations or scripts
- Change thermostat/climate settings
- Query device or entity state
- Fire arbitrary HA events
- Fetch state history or the logbook

## Procedure

### 1. Use the `api_call` tool — never `shell`, `curl`, or `app_api`

The integration is registered under the name **"Home Assistant"** (or its ID). All requests go
through:

```
api_call(
  integration = "Home Assistant",   # matches by name, case-insensitive
  method      = "GET" | "POST" | "PUT" | "DELETE" | "PATCH",
  path        = "/api/...",         # always starts with /api/
  body        = { ... }             # JSON — only for POST/PUT/PATCH
)
```

Authentication is handled automatically via the stored Bearer token. Never include
`Authorization` headers yourself.

---

### 2. Key endpoint patterns

#### Read entity state
```
GET /api/states/{entity_id}
```
Returns `state`, `attributes`, `last_changed`, `last_updated`, `context`.

```
GET /api/states
```
Returns all entity states (can be large — filter client-side or use history; see Pitfalls).

#### Call a service (the main way to control devices)
```
POST /api/services/{domain}/{service}
body: { "entity_id": "light.living_room", ... }
```

Common domain/service pairs:

| Domain | Service | Notes |
|--------|---------|-------|
| `light` | `turn_on` | Optional: `brightness` (0–255), `color_temp`, `rgb_color`, `transition` |
| `light` | `turn_off` | `entity_id` required |
| `light` | `toggle` | |
| `switch` | `turn_on` / `turn_off` / `toggle` | |
| `cover` | `open_cover` / `close_cover` / `set_cover_position` | `position` 0–100 |
| `climate` | `set_temperature` | `temperature` (float), `hvac_mode` |
| `climate` | `set_hvac_mode` | `hvac_mode`: `heat`, `cool`, `auto`, `off` |
| `lock` | `lock` / `unlock` | |
| `media_player` | `media_play` / `media_pause` / `volume_set` | `volume_level` 0–1 |
| `automation` | `trigger` | `entity_id`: `automation.my_automation` |
| `script` | `turn_on` | `entity_id`: `script.my_script` |
| `input_boolean` | `turn_on` / `turn_off` / `toggle` | |
| `scene` | `turn_on` | `entity_id`: `scene.my_scene` |
| `homeassistant` | `reload_config_entry` | |

#### Fire an event
```
POST /api/events/{event_type}
body: { ...event_data... }
```

#### Get state history
```
GET /api/history/period/{ISO8601_timestamp}?filter_entity_id={entity_id}&end_time={ISO8601}
```

#### Logbook
```
GET /api/logbook/{ISO8601_timestamp}
```

#### API health check
```
GET /api/
```
Returns `{"message": "API running."}` if HA is reachable.

#### Configuration
```
GET /api/config
```
Returns location, unit system, version, component list, etc.

---

### 3. Entity ID conventions

Entity IDs follow the pattern `{domain}.{object_id}`, e.g.:
- `light.kitchen_ceiling`
- `sensor.outdoor_temperature`
- `switch.office_fan`
- `automation.goodnight_routine`
- `climate.thermostat`
- `media_player.living_room_tv`

If the user gives a friendly name ("the kitchen lights"), fetch all states first and match on the
`friendly_name` attribute, then use the returned `entity_id` for service calls.

---

### 4. Targeting multiple entities

Pass a list to `entity_id`:
```json
{ "entity_id": ["light.bedroom", "light.hallway"] }
```

Or target an area (if supported):
```json
{ "area_id": "living_room" }
```

Or target a device:
```json
{ "device_id": "abc123" }
```

---

### 5. Response handling

- HTTP 200 with a JSON array means the service was called successfully (the array contains
  affected states, which may be empty).
- HTTP 200 with an object means a state was read successfully.
- HTTP 401 — the stored token is invalid or expired.
- HTTP 404 — entity or endpoint not found; verify the `entity_id`.

Responses > 12,000 chars are automatically truncated with a `_truncated` marker — for
`GET /api/states` on large installations, filter by entity domain using the history endpoint
or a follow-up `GET` scoped to a specific entity.

---

## Useful Extras

- A cached/example state snapshot may exist on disk at `data/ha_states.json` — useful for
  quick context without a live API call when freshness doesn't matter.
- An admin-only `POST /integrations/{id}/test` endpoint exists in the app and fires a
  `GET /api/` health check — useful for verifying the integration is configured correctly.
- The system prompt injection (`get_integrations_prompt()`) automatically surfaces the
  integration's description into the LLM's context whenever HA is enabled, so the model
  always sees the endpoint list without this skill needing to repeat it manually.

---

## Pitfalls

- **Never include `/api` in the base URL** when setting up the integration — the `path`
  field already includes `/api/...`. The system strips a trailing `/api` from the base URL
  automatically to avoid double-prefixing.
- **Service calls return an array, not an object** — don't mistake an empty `[]` for an
  error; it means success with no state changes returned.
- **`entity_id` is case-sensitive** — `light.Kitchen_Ceiling` ≠ `light.kitchen_ceiling`.
- **State vs. service**: reading state uses `GET /api/states/{entity_id}`; controlling a
  device uses `POST /api/services/{domain}/{service}`. Never `POST` to `/api/states` to
  control a device.
- **`/api/states` is noisy** on large installations (hundreds of entities). Prefer fetching
  a specific entity directly when you know the ID.

---

## Verification

1. `api_call("Home Assistant", "GET", "/api/")` → should return `{"message": "API running."}`
2. After a `turn_on` service call, follow up with `GET /api/states/{entity_id}` and confirm
   `state == "on"`.
3. If `GET /api/states` is needed to discover entity IDs, filter the result by entity_id
   prefix (e.g. all `light.` entries) rather than dumping everything to the user.
