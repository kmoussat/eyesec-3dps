# Phase 1 spike: can a Pixel 9 range to cheap anchors well enough?

Status: draft 2026-12-16. Owner: Ken. Labels: DOCUMENTED (from vendor/spec docs, not re-checked on our devices), UNVERIFIED (must be confirmed by this spike).

## 1. Goal and decision
Decide go/no-go for each positioning method on our own hardware:
- A. Wi-Fi RTT (802.11mc FTM) ranging from a Pixel 9 to anchors we control.
- B. RSSI ranging (baseline, also against the SFR box and repeater).
- C. 3D solve (trilateration) from A and/or B with 4 anchors at different heights.

Output: `docs/PHASE1_RESULTS.md` with an accuracy table and a go/no-go per method. Nothing else is built before this.

## 2. Hypotheses to test
- H1: The Pixel 9 supports Wi-Fi RTT (UNVERIFIED).
- H2: ESP32-S3 boards (ESP-IDF FTM responder in softAP mode) answer Pixel RTT requests (DOCUMENTED for the SoC family, UNVERIFIED with the Pixel).
- H3: Line-of-sight range error is at most 1.5 m median for distances up to 8 m after per-anchor offset calibration.
- H4: Non-line-of-sight (one wall, or body blocking) median error is at most 3 m.
- H5: 4 anchors at mixed heights give median 2D error of 2 m or less and correct floor/height band in the 3D solve.
- H6: Ranging rate is at least 2 Hz per anchor set while the app is in the foreground.
- H7: The SFR box and repeater do not answer RTT (expected; if they do, they become free anchors).

## 3. Free checks first (no purchase, about 1 hour)
1. `adb shell pm list features | grep -i rtt` on the Pixel (feature `android.hardware.wifi.rtt`). Needs USB debugging on; Ken enables it on the phone.
2. Minimal Android app or a free RTT/Wi-Fi analyzer: list scan results with `ScanResult.is80211mcResponder()`. Check only Ken's own SFR box and repeater. Do not store neighbours' SSIDs or BSSIDs (privacy).
3. Record results in the devlog. If H1 fails, stop and re-plan (other phone, or AP-side observation only).

## 4. Shopping list (about 50 to 70 EUR, prices are estimates)
| Item | Qty | Why |
|---|---|---|
| ESP32-S3 dev board (must be S2/S3/C3/C6 class; the original ESP32 has no FTM) | 4 (+1 spare) | FTM responder anchors |
| USB power supplies or power banks | 4 | Power at mounting points |
| Tape measure (5 m or more), masking tape, 2 to 3 small tripods or shelf/ceiling mounts | 1 set | Known positions at different heights |
| Optional: second Android phone | 1 | Later test of peer ranging (Wi-Fi Aware) |

Purchase is Ken's decision; nothing is bought by us.

## 5. Software components (repo layout)
- `firmware/esp32-ftm-anchor/`: ESP-IDF project based on the official FTM example; softAP with `ftm_responder = true`, fixed SSID per anchor (`EYESEC-A1` to `A4`), fixed channel, 40 or 80 MHz if supported, serial log of boot and station connections. Flash from the Mac (ESP-IDF supports macOS).
- `android/rtt-logger/`: Kotlin app, minimal UI: Start/Stop, anchor list, label field (point ID), per-sample CSV/JSONL log. Uses `WifiRttManager.startRanging`, `RangingRequest` (up to `getMaxPeers()` anchors per request), permissions `ACCESS_FINE_LOCATION` and `NEARBY_WIFI_DEVICES` (API 33+), Wi-Fi and location enabled. Also logs `WifiManager` scan RSSI for the same BSSIDs (baseline B). Records phone orientation and barometer pressure per sample.
- `analysis/`: Python (numpy, scipy, pandas, matplotlib) on the Mac: loads logs, computes error stats, fits per-anchor RTT offset, fits RSSI log-distance model, runs nonlinear least-squares multilateration, plots error CDFs.
- Log record: `{ts, point_id, true_x, true_y, true_z, anchor_id, rtt_distance_mm, rtt_stddev_mm, rtt_rssi, scan_rssi, attempted, successful, orientation, pressure_hpa}`.

## 6. Test protocol
Setup: choose one room plus one adjacent room. Put anchors A1 to A4 at known coordinates, at different heights (for example 0.3 m, 1.2 m, 2.2 m, 2.5 m), not all in one plane or one line. Measure with tape; origin at one room corner; record in `docs/PHASE1_RESULTS.md`.

Tests:
1. **Range calibration (A, B)**: one anchor, phone at 1, 2, 4, 6, 8 m in line of sight, phone height fixed, 100 samples per distance, 3 repeats on different days or after re-placing. Gives bias, standard deviation, per-anchor offset.
2. **NLOS (A, B)**: same distances with one wall in between, and with the phone held against the body (body shadowing). 100 samples each.
3. **Position grid (C)**: 4 anchors on, 20 marked points (including the second room and at least 3 different heights, such as floor, table, standing). 50 samples per point. Solve offline.
4. **Rate and robustness (H6)**: record success ratio and sample rate with all 4 anchors in one request; screen on, app foreground; then screen locked (expected to degrade, documented not fixed).
5. **Baselines**: SFR box and repeater: RSSI vs measured distance at 1 to 8 m; confirm H7.
Tape measurement error (about 2 cm) is ignored.

## 7. Metrics and pass/fail
- Range: bias, standard deviation, median and 90th percentile absolute error, success ratio.
- Position: 2D error median and 90th percentile; z error; floor/height band correct (yes/no).
- Pass: H1 to H6 as stated above. Partial pass: RTT works but H3 or H5 missed by up to 50 percent; then add fusion with RSSI and fingerprinting in Phase 2 and re-test.
- Fail: H1 or H2 fails (no RTT path), or H3 error above 3 m after calibration. Fallback: RSSI plus AP-side observation, or buy a different anchor type (OpenWrt AP with FTM, UWB/BLE as accuracy upgrade).

## 8. Risks and notes
- RTT results are sensitive to channel width and anchor placement; log the channel and width per run (UNVERIFIED which ESP32 widths the Pixel accepts).
- Android may throttle or reject requests; log errors and status codes per request (rate limits UNVERIFIED on Android 15/16).
- Metal, people and furniture change results; repeat on a second day.
- Anchors powered close together create self-interference; keep at least 1 m apart and use distinct channels if possible.
- Privacy: only our own devices; no neighbour identifiers stored; no secrets in the repo.
- Cooperative localization (peer ranging) is out of scope here; stretch goal if a second Android phone is available (Wi-Fi Aware ranging).

## 9. Timeline
- Day 1 (about 2 h): free checks, decision on purchase.
- Weekend 1: flash anchors, build rtt-logger, tests 1 and 2.
- Weekend 2: tests 3 to 5, analysis, write results, go/no-go.

## 10. Documentation rule
Each session adds a DEVLOG entry: what was done, exact command or action, result, time, how to undo. Raw logs are stored in `data/phase1/` (gitignored if large; summaries committed).
