# Physics notes: locating a Wi-Fi emitter in 3D (research 2026-12-16)

Methods: ToA/trilateration (spheres, 4 synchronized receivers for xyz), TDoA/multilateration (hyperboloids, no transmitter clock needed), AoA/DoA (antenna arrays, azimuth + elevation), hybrids, RF fingerprinting. Rule of thumb: 1 ns of timing error = 0.3 m.

## Measured results found (not re-run by us)
- 802.11mc FTM: typically 1 to 2 m; median position error 1.57 m and 2.65 m in two buildings (survey, arXiv 2509.03901).
- 802.11az: meter-level in LOS on 80/160 MHz, about 5 m in NLOS; 2D static +/-1.2 m (arXiv 2511.17935, Nov 2025). Sub-meter figures (0.4 m, 0.1 m) are survey or standard targets, not confirmed field results.
- CSI AoA (SpotFi, SIGCOMM 2015): 40 cm median in the authors' best case, 1.6 m in their office comparison; independent harsh-case studies 2.6 to 3.5 m. Needs multi-antenna APs and calibrated CSI; commodity AP firmware rarely exposes CSI.
- Vertical: conventional least squares needs >=4 NON-coplanar anchors; ceiling-mounted APs are coplanar, so z is ill-conditioned (simulation-only fix in INASS 2025). CSI fingerprinting reported 0.80 m vertical MAE for 90% of points with a single AP (MDPI Sensors 2025, own experiment).
- One-sided RTT with legacy APs: 3 to 4 m in clutter; two-sided with 80 MHz: 1 to 2 m (Horn, MIT).
- Gap: no closed-form vertical DOP for our layouts found; we derive it ourselves in the simulator.

## Design consequences
1. Fuse ToA (RTT) + RSSI + AoA-where-available + fingerprint in one filter, do not pick a single method.
2. Place anchors at different heights (wall, ceiling, floor level) and on several floors to fix z conditioning.
3. Use floor classification + barometer for z, continuous z as best effort.
4. Bandwidth is accuracy: prefer 80/160 MHz FTM.
5. Simulator must model multipath/NLOS bias, not only Gaussian noise.

## Cooperative (peer-to-peer) localization idea (Ken, 2026-12-16)
Idea: devices 1,2,3 locate device 4, then roles rotate; fixed box/repeater as known reference.
- This is "cooperative / network localization". Solve it as ONE joint estimation over all pairwise measurements (MDS refinement or factor graph), not as sequential rotations: sequential use re-uses the same data and compounds errors.
- Pairwise ranges alone give shape up to rotation/translation/mirror. Absolute frame needs >=4 non-coplanar known points in 3D (>=3 non-collinear + mirror disambiguation). Box + repeater = 2 points: leaves rotation about their axis free. Add gravity (accelerometer), barometer, compass or a 3rd fixed point to close it.
- Needs peer ranging. Android Wi-Fi Aware (NAN) ranging between phones (documented, UNVERIFIED on Pixel 9); UWB/BLE channel sounding are alternatives. Laptops/macOS cannot range. RSSI between peers is noisy (3 to 5 m+).
- Devices clustered together give degenerate geometry; gains need spatial spread and many links.
- Plan: model in the simulator first (Phase 2), validate with the Pixel + ESP32 anchors; needs a second Android phone to test peer ranging.
