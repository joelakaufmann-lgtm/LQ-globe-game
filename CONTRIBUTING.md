# Contributing to LQ Globe

Thanks for your interest in improving the LegalQuants Globe. This document
covers how the project is organized, the rules every change must respect,
and the roadmap of future improvements.

By submitting a contribution you agree it is licensed under the
[Apache License 2.0](LICENSE) (see §5 of the license — contributions are
accepted under the same terms, with no additional conditions).

---

## 1. How the project works

- **Single-file philosophy.** The globe is one self-contained HTML file
  (`index.html`) plus three companion data scripts
  (`legalquants-arcgis-topo-v13.js`, `legalquants-infra-v14.js`,
  `legalquants-worldgrid-v25.js`) referenced relatively. No bundler, no
  framework, no external CSS/JS beyond those files. Vanilla JavaScript,
  broadly ES5-style to match the existing code. Companion files are
  optional at runtime — the page must keep working (with fallback data)
  when one is missing.
- **Change notices.** Per Apache-2.0 §4(b), modified files must carry
  prominent notices stating what changed — keep the version banner comment
  near the top of `index.html` current, and summarize changes in your PR.

## 2. Hard rules (the project's contract)

These are enforced by the built-in audits and by convention. A change that
breaks any of them will be rejected:

1. **Pure-green flashing beacons mean LQ locations — nothing else.**
   Infrastructure, traffic, meetups, and decorations must never reuse the
   LQ green flash, the beacon texture, or the selection halo.
2. **SIM fallback is permanent by design.** Every live feed must degrade to
   a clearly labeled deterministic simulation. Honesty in the HUD at all
   times: LIVE / STALE / SIM / OFF chips must reflect reality.
3. **No secrets in the artifact.** API keys, OAuth secrets, and tokens
   never go in the repository — use keyless sources, URL-hash injection at
   runtime, or a local relay/bridge that holds the key
   (see `docs/LQ-MCP-Integration-Guide.md`).
4. **No spoilers — ever.** The pre-boot terminal's entry phrase must not
   appear in plaintext anywhere in this repository: not in code, comments,
   docs, tests, issues, PR descriptions, or commit messages. The gate
   compares FNV-1a hashes only; keep it that way. Review your diff for
   accidental leaks before pushing. Any post-boot command grammar that
   overlaps the gate must be assembled at runtime from source-split tokens.
5. **Privacy.** Member data stays at city granularity — city, country,
   coordinates of the city center, timezone. Never add names or anything
   more precise.
6. **Attribution.** Every data source gets a legend/README credit, and its
   terms of use must permit this project's use of it.
7. **Rate-limit good citizenship.** Back off on 429/5xx, pause polling when
   the tab is hidden, never busy-loop reconnects.
8. **Keyboard map stays coherent.** Check the footer hint line before
   claiming a key; update the hint when you add one.
   Free keys as of v28: `S`, `V`, `X`, `Z` (`D` is the discovery Terminal;
   `H` is the news ticker).

## 3. Testing a change

The gate phrase is intentionally undocumented (rule 4). Maintainers share
it with contributors out-of-band; automated harnesses should receive it via
an environment variable (e.g., `LQ_GATE`) injected at run time — never
hard-coded in a committed test file.

Once past the gate and boot screen, confirm in the console:

```js
window.__lqV20VisualAudit().ok          // true
window.__lqV21IntelWeatherAudit().ok    // true
window.__lqSignalIsolationAudit().ok    // true
window.__lqDiscoveryAudit().ok          // true (v28)
```

Discovery changes must also be tested from empty, partial, and complete
states. Confirm local persistence across reload, duplicate-command safety,
found/remaining count conservation, and that locked markers cannot render,
raycast, hover, select, or leak through Panel filtering. Construct test
commands at runtime from the out-of-band `LQ_GATE` value; never hard-code a
gate-overlapping prefix in committed tests.

If your feature adds state, expose a `window.__lq<Feature>State()` debug
hook in the same style (the financial ticker's `__lqFinTickerState()` is
the model), and add an audit if the feature has invariants worth locking
in. Headless testing works with Playwright; a `reducedMotion: 'reduce'`
context fast-paths the boot sequence.

## 4. Proposing a change

1. Fork and branch.
2. Make the change; keep the diff minimal and anchored — small, clearly
   commented insertions in `index.html` rather than reflows.
3. Run the audits above and a manual smoke test (gate, boot, panel tabs, a
   few layer toggles, your feature's on/off/fallback paths).
4. Sweep your diff for rule-4 leaks and rule-3 secrets.
5. Open a PR summarizing: what changed, which audits you ran, any new data
   source and its terms/attribution, and any new keyboard key claimed.

## 5. Roadmap — future improvements

Items are unordered; pick one and say so in an issue so work isn't
duplicated.

**Stated direction: future editions will have a live MCP connection as a
first-class data path.** The weather and finance bridge hooks that exist
today are the first steps; the goal is a standing local bridge (one narrow
endpoint per capability) so any MCP server — weather, finance, legal data,
news — can feed the globe. See `docs/LQ-MCP-Integration-Guide.md`.

### Live-data completion (docs/LQ-Globe-Live-Data-Integration-Plan.md)

- [ ] **Realistic flight-pattern data with per-aircraft labels**: each
      rendered plane identified by callsign/registration with its origin →
      destination shown on hover and in the intel panel. OpenSky state
      vectors carry position/velocity but not routes, so this needs a
      route-lookup source (e.g., OpenSky's route metadata or an open
      route database) behind the standard relay pattern — and honest
      labeling where a route is unknown.
- [ ] **More real ship data**: live AIS positions at scale with vessel
      name, type, heading, and destination-port labels, via the keyed
      relay (Cloudflare Worker / fly.io variant so it survives laptop
      sleep; key stays server-side; globe polls a downsampled snapshot).
- [ ] OpenSky registered tier via runtime hash-param OAuth (never
      committed); airplanes.live "regional spotlight" mode around a
      selected LQ city.
- [ ] ISS TLE + satellite.js client-side propagation for outage resilience.
- [ ] Playwright suite with mocked fetch fixtures: deterministic offline
      tests for marker motion, fallback transitions, and quota ledger.

### Weather (docs/LQ-Weather-MCP-Bridge-Integration-v1.md)

- [ ] **Live weather-radar data** (precipitation radar mosaics) replacing
      the WX SIM layer, through the weather bridge.
- [ ] Ship the loopback Node weather bridge (persistent weather-mcp child,
      `POST /api/weather`, normalized `lq.weather.request.v1`).

### New data layers

- [x] **World news ticker** — shipped in v25 (`[H]`): GDELT headlines with
      Hacker News fallback and an MCP/NewsAPI bridge hook
      (`lq.news.snapshot.v1`), inspired by
      [mrhrifat/world-news](https://github.com/mrhrifat/world-news).
      Follow-on: per-jurisdiction headlines on beacon selection.
- [ ] **Forest-fire / wildfire layer**: active-fire detections rendered as
      a toggleable layer with intel on selection. Candidate source: NASA
      FIRMS active-fire data (open, attribution required); keep the
      keyless-or-relay rule and a SIM fallback.
- [ ] **AI operability globe layer**: a dedicated toggle that paints the
      live provider statuses from the `[O]` AI OPERABILITY panel onto the
      AI data-center markers themselves (status-colored halos), with its
      own hotkey from the free-key pool.
- [ ] **Better grid geometry**: v24 added 454 real cross-border
      interconnectors from the Global Transmission Database (CC-BY-4.0).
      Next step is replacing the generalized domestic corridors with real
      line geometry from open datasets catalogued in the
      [Awesome Electrical Grid Mapping](https://github.com/open-energy-transition/Awesome-Electrical-Grid-Mapping)
      list (e.g., country open-data portals, OSM-derived extracts) —
      region by region, license-checked, downsampled for the phosphor
      aesthetic.

### Financial ticker (docs/LQ-Financial-Ticker-Integration-v1.md)

- [ ] Stock indices (S&P 500, NASDAQ, Dow, FTSE, Nikkei) via a keyed
      provider behind the MCP bridge — key never in the repo.
- [ ] Commodities (gold, oil) via the same bridge.
- [ ] Click-a-ticker-item → intel panel with a mini price-history sparkline.
- [ ] Per-symbol configuration via URL hash (e.g. `#fin=syms:BTC,EUR`).

### MCP access (docs/LQ-MCP-Integration-Guide.md)

- [ ] **Live MCP connection shipped by default**: a single multiplexing
      loopback bridge exposing one narrow endpoint per capability
      (weather, finance, court dockets, news, fire/radar layers) with
      allowlists — the standing goal for future editions.
- [ ] Court-calendar / docket layer sourced from a legal-data MCP server,
      rendered on the existing COURTS markers.

### UI / general

- [x] **Discovery Terminal and collectible directory progression** — shipped
      in v28 (`[D]`), with persistent found/remaining state and found-only
      marker, raycast, selection, and Panel visibility.
- [ ] Mobile layout pass for the left-HUD stack and ticker.
- [ ] Optional NOTICE file assembly for downstream redistributors.
- [ ] Additional (non-spoiling) terminal easter eggs.

## 6. Conduct

Be professional and courteous. Disagreements are resolved by reference to
the contract (§2) and the docs; when in doubt, the maintainer
(Joel A. Kaufmann) decides. And once more: no spoilers.
