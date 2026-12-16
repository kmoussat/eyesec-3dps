# DEVLOG

## 2026-12-16 Phase 0: project created
- Read old repo kmoussat/EyeSec_GPS_Prototype via GitHub API (public, master, pushed 2016-05-25): Android app, 4 Java files, LocationManager GPS/network only, no Wi-Fi code. Decision (Ken): scrap, start greenfield.
- Created this local repo (`git init`), README, docs/PLAN.md (approved plan copy), this log.
- Not done: no GitHub remote, nothing pushed (needs Ken's OK on name and visibility).
- Undo: delete this folder.
- Next: Phase 1 bench spike; need Ken's inventory of phones, laptops, APs.

## 2026-12-16 Physics research and Fusion note
- Ken: VMware Fusion available locally for Photon OS appliance work (Phase 6). Ken asked whether smart radio calculations (ToA, TDoA, AoA, fingerprinting) improve Wi-Fi-only positioning.
- Web research (3 searches) summarized in docs/PHYSICS.md. Unverified: all figures are from papers/surveys, none reproduced.
- Memory note and MEMORY.md index line added (outside repo). Undo: delete docs/PHYSICS.md.

## 2026-12-16 Repo published
- Ken's hardware: Pixel 9 (Android, has Wi-Fi RTT hardware per Google spec, UNVERIFIED on device), macOS laptop, home network in France with an SFR box and one repeater.
- Created public repo github.com/kmoussat/eyesec-3dps (API, personal token from Keychain via credlib, not printed) and pushed branch main.
- Undo: delete the repo on GitHub; `git remote remove origin`.

## 2026-12-16 Phase 1 spike spec written
- Added docs/PHASE1_SPIKE.md (hypotheses H1-H7, free checks, shopping list, components, protocol, pass/fail, timeline).
- Pushed to origin/main (earlier local commits included).
- Undo: git revert the commit; delete docs/PHASE1_SPIKE.md.
