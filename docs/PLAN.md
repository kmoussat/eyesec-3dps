# EYESec 3DPS: feasibility, constraints and phased plan

## Context
Ken wants to revive an old engineering-school idea: locate Wi-Fi devices in a 3D building grid in real time, managed through a vSphere-like hierarchy.
- Local Management (LM, ESXi-like, Photon OS): tree of Routers / Boxes / Repeaters (the "anchors"), plus a per-building 3D view.
- Global Management (GM, vCenter-like, Photon OS): aggregates many LMs.
- Devices (VM-like inventory objects): anything with a Wi-Fi card; a device can have several cards. Optional client installed.
- UI: VMware Clarity, re-themed red/bordeaux.
- Goal order (Ken): learning/portfolio prototype first, then possible startup, then possible security product. Small steps.

Existing repo `kmoussat/EyeSec_GPS_Prototype` (read 2026-12-16): a May 2016 Android demo (4 Java files, `LocationManager` GPS/network provider, Start/Stop buttons, targetSdk 23). It has no Wi-Fi code, no server, no hierarchy. Ken decided it can be scrapped: **greenfield repo**, old repo kept only as history.

Decisions from Ken: all client types in scope (Android, laptops, iOS, passive IoT); anchors are off-the-shelf APs that we monitor; small-steps approach.

## Feasibility verdict (labels: DOCUMENTED = from my knowledge of specs/vendor docs, not re-verified today; UNVERIFIED = needs a bench test)
**Feasible as a prototype, with the right expectations.** Realistic outcome: real-time 2D position in a floor plan at roughly 1 to 3 m (RTT) or 3 to 6 m (RSSI), plus reliable floor detection. True continuous 3D (height within a floor) from Wi-Fi alone is not realistic with commodity hardware.

### What gets better since 2016
- **Wi-Fi RTT / FTM (802.11mc)**: time-of-flight ranging, about 1 to 2 m in good conditions. Android 9+ `WifiRttManager`. Needs FTM-capable APs. DOCUMENTED.
- **802.11az** (next-gen positioning, secure ranging) exists but consumer silicon and APs are rare. DOCUMENTED, adoption UNVERIFIED.
- **CSI** (channel state information) via research firmware (Nexmon CSI on Raspberry Pi, ESP32 CSI, Intel/Atheros tools): richer than RSSI, but research-grade and fragile. DOCUMENTED.
- ML fingerprinting plus filtering (Kalman/particle filter, map constraints) is cheap to run now.
- Barometer on phones gives floor changes independent of Wi-Fi.

### Hard constraints
1. **Physics**: RSSI trilateration indoors is 3 to 8 m raw; walls and bodies dominate error. Height (Z) from RSSI is only floor-level. Expect floor classification, not centimetre Z.
2. **iOS**: third-party apps cannot scan Wi-Fi or use RTT (only the restricted NEHotspotHelper entitlement). iOS is **passive-only** (seen by APs) or out of scope. DOCUMENTED.
3. **Android throttling**: foreground Wi-Fi scans limited to about 4 per 2 minutes (API 28+), background far less; RTT requests are rate-limited and need location (and `NEARBY_WIFI_DEVICES` on API 33+). Developer option can lift scan throttling for tests. Real-time "once per second" is only achievable with RTT in the foreground or with AP-side observation. DOCUMENTED.
4. **MAC randomization**: unassociated phones send probe requests with random MACs, so passive sniffing cannot identify them. Associated clients keep a per-SSID MAC, so AP-side observation of associated clients works, and a client app can register its own stable ID. DOCUMENTED.
5. **AP firmware access**: consumer routers rarely expose per-client RSSI or sniffer mode. OpenWrt-capable APs do (`hostapd`/ubus client signal, monitor-mode interface). Our "Router/Box/Repeater" support list is therefore a hardware shortlist problem, not a software one.
6. **Laptops**: Linux gives RSSI and, on Intel AX200/AX210 class cards, FTM initiator via `iw`/nl80211 (card-dependent, UNVERIFIED on our hardware). Windows and macOS are weak for raw data. Agent is Linux-first.
7. **Multiple Wi-Fi cards per device**: model as one Device with N radios (each with its own MAC); fuse them. Clean fit for the inventory model.
8. **Privacy/legal** (project is likely EU-based): location of identifiable devices is personal data (GDPR). Prototype: own devices, explicit opt-in, no storage beyond need. Product phase: DPIA, retention limits, consent UX. Security-product phase adds rogue-device legal questions (tracking people who did not consent).
9. **Competition (product phase)**: Cisco Spaces, Aruba, Juniper Mist, Apple/Google indoor maps, Quuppa (BLE), UWB vendors. Differentiator must be chosen later; do not decide now.
10. **Accuracy ceiling if Ken wants better**: BLE AoA/UWB anchors are an optional later add-on, outside the Wi-Fi-only brief.

## Recommended architecture (greenfield monorepo, new GitHub repo, name proposal `eyesec-3dps`)
Data flow: `Anchors (APs/boxes) + Device clients -> Local Manager (ingest, solve, store, 3D view) -> Global Manager (inventory, rollups, multi-site)`.

- **Anchor adapters** (Local Manager side): pluggable collectors. First: OpenWrt AP script/agent pushing per-client RSSI plus FTM responder config; second: Linux sniffer box (Raspberry Pi) in monitor mode.
- **Device client agents**: Android app (Kotlin; RTT + scan, stable device ID, opt-in), Linux agent (Python/Go; nl80211 scan/FTM). iOS: no agent, passive only. IoT: passive only.
- **Positioning engine** (service in LM): input = observations `{device, radio, anchor, rssi|rtt, ts}`; per-building floor plan and anchor coordinates (x,y,z); methods in order: (a) RTT multilateration, (b) RSSI log-distance model, (c) fingerprint kNN/ML after a survey walk; output filtered by Kalman/particle filter with wall map; floor via anchor-set plus barometer when available. Output `{device, x, y, floor, z_estimate, confidence, ts}`.
- **Local Manager** (Photon OS appliance): REST + WebSocket API, time-series store (SQLite/Timescale first; keep simple), inventory tree (Site > Building > Floor > Anchor; Devices with Radios), building editor and 3D viewer.
- **Global Manager** (Photon OS appliance): same inventory model one level up (Datacenter-like "Organization > Site"), LM registration/heartbeat, aggregated device search, no raw radio data by default (privacy-by-design).
- **Appliance packaging**: Photon OS base, services in containers (Docker/containerd ships in Photon), delivered as OVA first; ISO later. Verify current Photon release at implementation time.
- **UI**: Angular + Clarity (v18, NgModule-based; see `~/.claude/shared/clarity-design/INDEX.md`, foundations/themes.md, tokens). Re-theme by overriding `--cds-*` tokens (global brand/action colors, nav, header) to bordeaux (starting palette around #6D0F24 / #8B1A32 / light tints) in one theme stylesheet; check contrast (WCAG AA) per Clarity's a11y guidance. Inventory tree + datagrid + detail panels mirror vSphere Client patterns.
- **3D view**: Three.js (inside an Angular component): floor slabs from a floor-plan image or simple polygon editor, anchors as markers, devices as moving dots with confidence halos, floor selector plus orbit camera, trail history.
- **Simulator** (important): a synthetic building and walking devices generating observations with realistic noise, so the managers, UI and engine can be built and tested before radio hardware exists.

## Phases (small steps; each ends with a demo and a written log)
0. **Setup** (day 1): new repo, README with this feasibility summary, ledger/devlog, decision records. Old repo stays untouched.
1. **Bench feasibility** (hardware spike, 1 to 2 weeks): confirm on real kit: one Android phone with RTT (UNVERIFIED which phone Ken owns), 2 to 3 FTM-capable APs or OpenWrt devices, a Linux laptop card. Measure RSSI and RTT error at known points. Output: accuracy table and a go/no-go per method. Cheap: this decides everything.
2. **Simulator + positioning engine** in Python/Go with tests against ground truth (error CDF).
3. **Local Manager MVP**: API, inventory, ingest from simulator, Clarity bordeaux UI, 2D floor view live.
4. **3D view + multi-floor**.
5. **Real anchors + Android client**: replace simulator inputs with bench hardware; survey/fingerprint tool.
6. **Photon OS appliance packaging** (OVA) for LM.
7. **Global Manager MVP** (register LMs, global device search).
8. Later gates (only if Ken decides): privacy/DPIA and consent, scale test, rogue-device (security) mode.

## Open questions for Ken (not blocking Phase 0 and 1)
- Which phone(s), laptops and APs does Ken already own? This sets the Phase 1 spike.
- Language preference for backend (Python for speed of prototyping vs Go for appliance footprint). Default recommendation: Python + FastAPI for the engine/LM, Angular for UI.
- Hosting of the new repo (personal GitHub `kmoussat`, public or private; keep it personal, not on VCF GitHub).

## Verification (how we will know each step works)
- Simulator: engine error vs ground truth reported as median/90th percentile; unit tests in CI.
- Bench: logged measurement table with positions measured by tape; method accepted only if its median error is stated and reproducible across 3 runs.
- UI: Clarity theme checked at light/dark and contrast; Playwright smoke test for inventory tree and 3D view load.
- Appliance: boot OVA on a local hypervisor (Fusion/ESXi), health endpoint up, LM registers to GM.
- Every phase: devlog entry (what, command, result, undo), per Ken's Priority 1 rule; no secrets in the repo.

## Not inspected / unverified
Live spec and vendor status of 802.11az, current Photon OS release, specific AP models supporting FTM responder, Android RTT rate limits on the newest releases, and phone/AP hardware Ken owns. All to be checked at the start of Phase 1 with web search plus bench tests.
