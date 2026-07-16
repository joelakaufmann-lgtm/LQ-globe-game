# LQ Global Tracker — Live Data Integration Plan
## ISS Public API + ADS-B (Aircraft) + AIS (Ships)

**Document status:** Planning — v1.0, July 14, 2026
**Target:** `legalquants-globe.html` v10.0 (current: v9.0, simulated orbits/traffic)
**Author:** Prepared for Joel Kaufmann / LegalQuants
**Research date:** API terms verified July 14, 2026 — re-verify before implementation; free tiers change without notice.

---

## 1. Executive Summary

| Layer | Feed | Free? | Key? | Browser-direct? | Verdict |
|---|---|---|---|---|---|
| ISS | [wheretheiss.at](https://wheretheiss.at/w/developer) | Yes | No | Likely (verify CORS) | **GO — Phase 1** |
| Aircraft | [OpenSky Network](https://openskynetwork.github.io/opensky-api/rest.html) | Yes (anonymous tier) | Optional (OAuth2 raises limits) | Likely (verify CORS) | **GO — Phase 2** |
| Aircraft (alt) | [airplanes.live](https://airplanes.live/api-guide/) | Yes (non-commercial) | No | Unverified | Backup / regional mode |
| Ships | [aisstream.io](https://aisstream.io/documentation) | Yes (beta, sign-in for key) | Yes | **No — docs say browser cross-origin unsupported** | **GO — Phase 3, via tiny relay** |

Bottom line: the ISS and aircraft layers can go live inside the single-file
globe with no keys and no server. The ships layer is free but its provider
explicitly steers browser clients away, so it needs a ~25-line relay (local
Node script or free Cloudflare Worker) that holds the key. The v9.0
simulation stays in the file permanently as the fallback for every layer —
all three feeds are best-effort hobby/beta services with no SLA.

---

## 2. Feed-by-Feed Findings (verified July 14, 2026)

### 2.1 ISS — wheretheiss.at REST API

Source: [developer docs](https://wheretheiss.at/w/developer)

- **Endpoint:** `GET https://api.wheretheiss.at/v1/satellites/25544`
  Returns JSON: `latitude`, `longitude`, `altitude` (km), `velocity`,
  `visibility`, `footprint`, `timestamp`.
- **Auth:** none ("currently there is no authentication").
- **Rate limit:** ~1 request/second, tracked via `X-Rate-Limit` headers.
  We need 1 request per 10 s — comfortably inside the limit.
- **Bonus endpoint:** `/satellites/25544/tles` returns current TLE
  (orbital elements) — enables Option B below.
- **Attribution/terms:** none stated; courtesy credit planned anyway.
- **Open questions for Phase 0:** CORS header not documented (widely
  reported as open; must confirm `Access-Control-Allow-Origin: *` from
  both `https` and `file://` origins before building).

**Why not Open Notify** ([docs](http://open-notify.org/Open-Notify-API/ISS-Location-Now/)):
served over plain HTTP; a modern browser will block that as mixed content
from any HTTPS page, and the payload lacks altitude/velocity. Excluded.

**Option B (resilience, optional):** fetch the TLE once per session and
propagate the orbit client-side with `satellite.js` (~90 KB, inlineable,
MIT). One network call per session instead of poll-forever; keeps working
mid-session if the API goes down. Costs file size and adds a dependency —
recommended only if polling proves flaky.

### 2.2 Aircraft — OpenSky Network REST API (primary)

Source: [REST API docs](https://openskynetwork.github.io/opensky-api/rest.html)

- **Endpoint:** `GET https://opensky-network.org/api/states/all`
  (global snapshot; also supports `lamin/lomin/lamax/lomax` bounding boxes).
- **Anonymous tier:** 400 credits/day per IP; a **global** query costs
  4 credits → ~100 global snapshots/day → **one poll every 15 minutes**
  fits with margin (96/day). 10-second data resolution, newest-only.
- **Registered tier:** 4,000 credits/day, 5-s resolution. Auth is now
  **OAuth2 client-credentials only** (basic auth "no longer accepted"):
  exchange `client_id`/`client_secret` for a 30-minute bearer token.
  ⚠ Embedding a `client_secret` in a shareable HTML file leaks it — see §5.
- **Payload:** state-vector array per aircraft — index 5 `longitude`,
  6 `latitude`, 7 `baro_altitude` (m), 9 `velocity` (m/s), 10 `true_track`
  (deg), plus `callsign`, `icao24`. Global snapshots run to a few MB —
  parse once, downsample (see §4.3).
- **Terms:** research/non-commercial orientation; attribution to
  "The OpenSky Network" planned in the legend. CORS undocumented —
  Phase 0 check.

**Backup — airplanes.live** ([API guide](https://airplanes.live/api-guide/)):
free, keyless, 1 req/s, but geographic queries capped at **250 nm radius**
— global coverage would take dozens of calls per refresh. Use instead as a
"regional spotlight" mode (live detail around a clicked LQ city) or as
failover if OpenSky quota is exhausted. Non-commercial use indicated; no
SLA. [adsb.lol](https://api.adsb.lol/docs) is a similar community option;
its docs page is JS-rendered (couldn't verify mechanically) — evaluate at
implementation time.

### 2.3 Ships — aisstream.io WebSocket (only viable free global feed)

Source: [API reference](https://aisstream.io/documentation)

- **Endpoint:** `wss://stream.aisstream.io/v0/stream`; subscribe within
  3 s of connect with JSON: `APIKey`, `BoundingBoxes`
  (`[[[lat1,lon1],[lat2,lon2]], …]`), optional
  `FilterMessageTypes: ["PositionReport"]`.
- **Key:** free after sign-in (GitHub login) at aisstream.io/apikeys.
- **Volume:** ~300 messages/second for a whole-world subscription —
  must throttle/aggregate before rendering.
- **Fields:** MMSI, ship name, lat/lon, SOG (speed), COG (course),
  heading, nav status, UTC timestamp.
- **Constraints (both matter to us):**
  1. Docs state **cross-origin browser use is unsupported** — "backend
     consumption with controlled client delivery is recommended."
  2. "API Keys were not designed to be shared on the open internet" —
     baking the key into a distributable HTML file violates the spirit
     of the terms and gets the key revoked.
- **Status:** beta, no SLA.

**Consequence:** the ships layer needs a **relay** that (a) holds the key
server-side, (b) eats the 300 msg/s firehose, (c) serves the globe a
downsampled snapshot. Two free deployment options in §4.4.

**Rejected alternatives:** MarineTraffic / VesselFinder / Spire (paid);
AISHub (free only if you feed data from your own receiver); national feeds
(Norway etc. — regional coverage only, keys required).

---

## 3. Architecture: the Feed Manager

One new subsystem in the existing engine, three thin adapters. Simulation
is never removed — it is the zero-config default and the automatic
fallback.

```
CONFIG (top of file)
  LIVE = {
    iss:  { enabled:true,  pollSec:10 },
    air:  { enabled:true,  pollSec:900, oauth:null },   // null = anonymous
    sea:  { enabled:false, relayUrl:"" }                 // off until relay exists
  }

FeedManager
  ├─ per-feed state: mode SIM|CONNECTING|LIVE|STALE|FAILED
  ├─ poll loops with exponential backoff (10s → 5min cap, jitter)
  ├─ staleness watchdog (no data 3× poll interval → STALE → sim blend)
  ├─ pauses polling when document.hidden (battery + quota courtesy)
  └─ status line in HUD/legend: "AIR: LIVE · 42S AGO" / "SEA: SIM"
```

Interpolation rule for every live layer: never teleport markers. Each
feed update sets *targets*; positions slerp toward targets, and between
updates objects **dead-reckon** along their last known course/speed
(planes: `velocity` + `true_track`; ships: SOG + COG; ISS: last two fixes).
This turns a 15-minute ADS-B cadence into continuous motion.

---

## 4. Implementation Phases

### Phase 0 — Verification spike (~0.5–1 h) — *do first, it de-risks everything*
1. From a browser console on (a) an `https:` page and (b) the local
   `file://` globe, run `fetch()` against wheretheiss.at and OpenSky;
   confirm CORS headers and note `X-Rate-Limit` behavior.
2. One throwaway WebSocket attempt at aisstream from the browser to
   document the refusal mode (clean close vs. policy error).
3. Record findings in this file; adjust phases if surprises.

### Phase 1 — ISS live (~1–2 h)
- Poll every 10 s; map `latitude/longitude/altitude` →
  `llToVec(lat, lng, 1 + altKm/6371)` (the current stylized 1.066 radius
  is already the real ~420 km scale — the marker will barely move).
- Slerp between fixes; real orbital speed (~0.067°/s ground track) replaces
  the current 20× stylized speed. Tooltip gains `LIVE · AGE 8S` line and
  the sub-point lat/lng.
- 2 consecutive failures → revert to sim track, badge `ISS: SIM`.
- Keep [M]/[T]/[N] behavior untouched.

### Phase 2 — Aircraft live (~3–4 h)
- Anonymous OpenSky global poll every 15 min; parse states array.
- Downsample for the phosphor aesthetic and perf: keep aircraft with
  valid position + velocity, then grid-thin to ~400–600 rendered dots
  (one per ~2° cell, prefer highest velocity) — the globe reads as
  "world air traffic," not a data dump.
- Dead-reckon each dot between polls; fade trails stay.
- Quota ledger in memory; if the 400-credit budget nears exhaustion
  (or 429s appear), stretch cadence, then fall back to sim.
- Optional `LIVE.air.oauth = {clientId, clientSecret}` path for the
  registered tier — personal use only (§5).
- Legend: `AIR: LIVE (OPENSKY) · N AC · 6 MIN AGO` + attribution line
  "AIRCRAFT DATA: THE OPENSKY NETWORK".

### Phase 3 — Ships live (~4–6 h including relay)
- **Relay option A (local, zero cost):** ~25-line Node script —
  connects to aisstream with the key from an env var, subscribes to
  world bounding box + `PositionReport`, keeps a `Map<MMSI, last fix>`,
  downsamples to ~1,500 vessels (grid-thin), serves
  `GET http://localhost:8787/ships.json` snapshot every 30 s.
  Globe polls it when `LIVE.sea.relayUrl` is set. Run it only while
  watching the globe.
- **Relay option B (always-on, free tier):** same logic as a Cloudflare
  Worker + Durable Object (or tiny fly.io app); key stays in Worker
  secrets; globe fetches `https://<worker>/ships.json`. Slightly more
  setup; survives laptop sleep.
- Ships render at surface radius with COG-aligned dead reckoning;
  white-list the 10 existing lanes is dropped — live replaces sim wholesale
  when connected.
- Legend: `SEA: LIVE (AISSTREAM RELAY) · N VESSELS` / `SEA: SIM`.

### Phase 4 — Polish (~1–2 h)
- Per-feed status block in the boot sequence
  (`> UPLINK ISS FEED ...... [LIVE]` / `[SIM]`).
- `[L]` key cycles each layer LIVE→SIM for demos.
- Config read from URL hash (`#air=off&sea=relay:https://…`) so the same
  file can be shared with feeds off — never with keys inside.
- Extend the Playwright suite with mocked fetch fixtures (deterministic
  offline tests: inject fake OpenSky/ISS payloads, assert marker motion,
  fallback transitions, quota ledger).

**Total estimate:** ~10–14 focused hours across four sittings.

---

## 5. Keys, Legal, and Terms Compliance

Flagged for the file's owner (attorney hat on — these are the analogous
"engagement terms" of each data provider):

1. **No secrets in the artifact.** The HTML file is shared (chat card,
   artifact gallery, Documents folder). OpenSky `client_secret` and
   aisstream keys must never be pasted into it. Anonymous OpenSky and the
   relay pattern exist precisely to avoid this. If the registered OpenSky
   tier is wanted, keep that copy of the file private or feed credentials
   via URL hash at runtime only.
2. **Non-commercial scope.** OpenSky and airplanes.live are
   research/hobby/non-commercial feeds. An internal LegalQuants
   visualization is comfortably inside that; reselling or embedding in a
   paid product would not be. Re-check terms if the globe's audience
   changes.
3. **Attribution.** Add to the legend/boot: "AIRCRAFT: THE OPENSKY
   NETWORK · SHIPS: AISSTREAM.IO · ISS: WHERETHEISS.AT". Cheap, courteous,
   and OpenSky expects it.
4. **No redistribution of raw feeds.** The relay must serve *your* globe,
   not the public; keep the Worker URL unlisted or auth it.
5. **No SLA anywhere.** All three are best-effort/beta. The permanent
   sim fallback is not optional — it is the design.
6. **Rate-limit good citizenship.** Backoff on 429/5xx, pause when the
   tab is hidden, never busy-loop reconnects (aisstream disconnects
   clients that lag — handle `close` with delay + jitter).

---

## 6. Risk Register

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | CORS blocks wheretheiss/OpenSky from `file://` or webview | Med | Layer can't go live in-file | Phase 0 spike; if blocked, route through the same relay as AIS |
| 2 | aisstream rejects browser WS entirely | High (documented) | Ships need relay | Relay is already the plan of record |
| 3 | OpenSky anonymous quota tightens further | Med | Fewer snapshots | Cadence auto-stretch; registered tier; airplanes.live regional fallback |
| 4 | API shape/terms change post-research | Med | Rework | Feature flags per feed; sim fallback; this doc's §2 re-verified at build time |
| 5 | Live counts hurt WebGL perf on laptops | Med | Jank | Grid-thinning caps (§4.2/4.3); trails off for live layers if needed |
| 6 | Key leakage via shared file | Low (by design) | Key revocation | §5.1 rules; hash-param injection; relay holds secrets |

---

## 7. Acceptance Criteria (v10.0 done =)

- [ ] ISS marker follows the real station within one poll interval; tooltip shows data age; survives API outage by reverting to sim with visible badge.
- [ ] Aircraft layer shows live OpenSky traffic, ≤600 rendered, dead-reckoned motion between 15-min polls, within anonymous quota all day.
- [ ] Ships layer streams via relay with key never present in the HTML; ≤1,500 vessels rendered; graceful SIM fallback when relay is down.
- [ ] Legend/boot honestly state LIVE vs SIM per layer at all times.
- [ ] Attribution lines present; no credentials in the distributed file.
- [ ] Playwright suite green with mocked feeds; manual live smoke on desktop.

---

## Sources

- wheretheiss.at developer docs — https://wheretheiss.at/w/developer
- Open Notify ISS API (rejected: HTTP-only) — http://open-notify.org/Open-Notify-API/ISS-Location-Now/
- OpenSky Network REST API docs (auth, credits, /states/all) — https://openskynetwork.github.io/opensky-api/rest.html
- airplanes.live API guide — https://airplanes.live/api-guide/
- adsb.lol API (secondary; docs JS-rendered, verify at build) — https://api.adsb.lol/docs · https://www.adsb.lol/
- aisstream.io documentation (WSS, key, browser guidance) — https://aisstream.io/documentation
