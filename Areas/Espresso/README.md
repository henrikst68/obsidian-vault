# Espresso

Shot parameters, bean notes, grinder settings, and dialing-in logs.

## Machine
- **Sage SES995**, installed 2026-11-14. Dial-in is per bean and per machine state (cold or warm), see Current setting. Open: grinder drift during warm-up.
- **Dialed in** means: one recipe (grind, dose, target weight, temperature) hits the target ratio within ±0.1 and shot time within ±3 s, tastes good, and repeats on at least 2 shots on 2 separate occasions at the same machine state (decided 2026-12-12). Re-confirm recipes once with the paired scale.
- **Sage Dual Precision Scale**, added 2026-12-12. Paired with the SES995: the machine stops the shot at the set target weight (weight-based brewing). Replaces stopping the shot by hand on the scale in manual mode.
- Previous machine: Sage Oracle Touch (SES990), replaced 2026-11-14.
- Reference: [[Areas/Espresso/SES995 Machine Reference|SES995 Machine Reference]] (manual + reviews: volumetric stop, Auto Dial-In, purge, tamp height limits)
- Tamper height adjustment screw: factory default **22.86 mm** (noted 2026-11-17, before any adjustment).

| Date | Change | Screw (mm) | Effect on shots |
|---|---|---|---|
| 2026-11-17 | Factory default | 22.86 | — |
| 2026-11-17 15:40 | Extended 1 revolution (≈0.74 mm/rev) | 23.6 | 15:46 shot: grind 14, dose fell to 20.5 g (from 22.7 at same grind), 40 g in 24 s — faster |
| 2026-11-21 19:46 | Extended 1 more revolution (goal: ~18 g dose) | ≈24.3 (to measure) | Expected: dose ~19–20 g, faster flow → grind ~2 steps finer |

## Current setting
- Black Coffee Roasters Supreme (2026-11-22): tamper screw ≈24.3 mm, ~20 g dose, manual mode, stop by scale at 1:2 (~40 g).
  - ~45 min after cold start: **grind 19** → 40.8 g in 30 s, balanced
  - ~30 min after cold start: grind 20–21. Machine warm 1.5 h+: go finer (17–18) as the flow speeds up
  - Dose varies ±1 g; weigh each shot. Purge after grind changes.

## Dial-in logs
### 2026-11-17 Black Coffee Roasters Supreme (SES995)
Beans look medium roast (not light), matte, one quaker in a handful.

| Time | Grind | Dose (g) | Out (g) | Ratio | Time (s) | Taste |
|---|---|---|---|---|---|---|
| 08:08 | ? | 22.5 | 37 | 1:1.6 | 32 | Slightly bitter |
| 10:38 | 18 | 22.1 | 49 | 1:2.2 | 26 | — |
| 10:44 | 16 | 21.5 | 54 | 1:2.5 | 25 | Still bitter |
| 10:49 | 14 | 22.7 | 44 | 1:1.9 | ~30? | OK, no distinct notes; good as americano |
| 13:54 | 15 | 22.0 | 43 | 1:2.0 | 30 | Americano harsh/astringent |
| 15:46 | 14 | 20.5 | 40 | 1:2.0 | 24 | (tamper 23.6 mm) |
| 15:53 | 13 | 22.4 | 30.6 | 1:1.4 | 37 | (tamper 23.6 mm) — slow, near choke |
| 15:59 | 13 | 21.2 | 40 | 1:1.9 | 33 | (tamper 23.6 mm) — same settings as 15:53; dose −1.2 g. Straight: nice, good mouthfeel, maybe a bit of chocolate |

### 2026-11-18 Black Coffee Roasters Supreme (SES995), tamper 23.6 mm

| Time | Grind | Dose (g) | Out (g) | Ratio | Time (s) | Taste |
|---|---|---|---|---|---|---|
| ~07:15 | 14 | ? | — | — | — | First shot, cold machine. Choked completely |
| 07:24 | 18 | 21.4 | 23 | 1:1.1 | 39 | Grind set manually to 18. Still choked (0.59 g/s). Yesterday 10:38 at grind 18 (warm): 49 g in 26 s (1.9 g/s, tamper 22.86 mm) |
| 19:14 | 20 | 21.6 | 27 | 1:1.25 | 31 | Cold machine (evening). 0.87 g/s, still slow. Grind 20 set by Auto Dial-In. Cold flow ≈ +0.14 g/s per step → ~grind 23 for 1.3 g/s cold. Auto Dial-In stayed at 20 after this shot despite 1:1.25 ratio — it may judge by shot time, not yield (to check: how the shot was stopped). Next: grind 22 set manually |
| 19:21 | 22 | 19.8 | 41 | 1:2.07 | 28 | 1.46 g/s. Good ratio, slightly fast. Dose fell with coarser grind. Harsh, a bit bitter. Next: grind 21, purge first (machine still warming) |

| 19:25 | 22 | ? | 43.5 | — | 20 | 2.18 g/s. Same grind as 19:21, flow +50% in 4 min = warm-up drift. Next: grind 19, purge first |

| 19:29 | 19 | 20.2 | 40.6 | 1:2.01 | 31 | 1.31 g/s. On target. More pleasant, no distinct taste notes → beans likely the limit |

### 2026-11-21 Black Coffee Roasters Supreme (SES995), machine on 07:30

| Time | Grind | Dose (g) | Out (g) | Ratio | Time (s) | Taste |
|---|---|---|---|---|---|---|
| 08:03 | 20 | 22.3 | 22.8 | 1:1.02 | 34 | ~30 min after power-on. Ristretto (0.67 g/s). Good taste. Spent puck: faint screen ring, a few small pits, OK |
| 08:08 | 22 | 20.1 | 44.2 | 1:2.2 | 24 | 1.84 g/s, a bit fast (coarser + lower dose + warm-up). Spent puck: one clear pinhole right of centre (same spot as pits in 08:03 puck — check shower screen if it repeats). Next: grind 21 |
| 09:04 | 21 | 20.8 | ~46 | ~1:2.2 | 20 | ~2.3 g/s, gushed. Machine ~1.5 h on, drift continued. Next: grind 19 |
| 13:25 | 19 | 21.6 | 34.7 | 1:1.6 | 24 | 1.45 g/s — flow right, shot stopped early. For 1:2 run to ~43 g (~30 s) in manual mode. Machine on ~30 min (after being on until ~09:00) |
| 13:30 | 19 | 20.7 | 43 | 1:2.08 | 23 | 1.87 g/s. Manual mode, stopped on scale. Tastes better than usual, bit of chocolate. Next: grind 18 (drift) |

| 19:50 | 17 | 21.1 | 24.6 | 1:1.17 | 35 | Tamper ≈24.3 mm. 0.70 g/s, too slow. Dose hardly lower after extra turn. Next: grind 20 |

### 2026-11-22 Black Coffee Roasters Supreme (SES995), tamper ≈24.3 mm

| Time | Grind | Dose (g) | Out (g) | Ratio | Time (s) | Taste |
|---|---|---|---|---|---|---|
| (earlier) | ? | ? | ? | — | — | First shot of the day, pulled by someone else, not measured |
| 08:06 | 19 | 19.8 | 40.8 | 1:2.06 | 30 | 1.36 g/s. On target. Balanced. Machine on ~45 min after cold start, 2nd shot of the day |
| 11:49 | 18 | 20.6 | 39.9 | 1:1.94 | 23 | 1.73 g/s. Ratio right, fast. Machine was off between morning and now (on-time to confirm) → partly warm start after short break, like 2026-11-21 13:25. Next: grind 17 |
| 11:54 | 17 | 19.4 | ? | — | ? | Spurting and channeling |
| 11:58 | 17 | 21.5 | 42.3 | 1:1.97 | 32 | 1.32 g/s. On target. Early channeling that stopped once the puck was wet (minor).
| 15:07 | 17 | 20.8 | 33.3 | 1:1.6 | 29 | 1.15 g/s. Auto mode (volumetric stop) → short yield. Machine had been off. Next: grind 17, manual mode, stop at ~41 g |
| 15:11 | 17 | 20.4 | 43.9 | 1:2.15 | 27 | Manual. 1.63 g/s, flow +40% in 4 min (warm-up). Bit sour. Next: grind 16, stop at 41 g | Same grind as 11:54, only dose differs (+2.1 g) → light dose likely caused channeling. If repeated on light doses, return tamper to ≈23.6 mm |

### 2026-11-24 Black Coffee Roasters Supreme (SES995), tamper ≈24.3 mm

| Time | Grind | Dose (g) | Out (g) | Ratio | Time (s) | Taste |
|---|---|---|---|---|---|---|
| 07:17 | 20 | 21.7 | 41.3 | 1:1.90 | 40 | 2nd cup of the morning. 1.03 g/s, slow (machine still cool). Keep 20; go 21 if next > 36 s |
| 16:33 | 19 | 20.6 | 43.5 | 1:2.11 | 23 | After Roast 003–005 tests (machine warm). 1.89 g/s, fast. Next: grind 17 |

### 2026-11-25 Black Coffee Roasters Supreme (SES995), bag packed ~6 weeks ago (new bag?), tamper ≈24.3 mm

| Time | Grind | Dose (g) | Out (g) | Ratio | Time (s) | Taste |
|---|---|---|---|---|---|---|
| 08:02 | 20 | 20.8 | 40.1 | 1:1.93 | 38 | ~35 min after power-on. 1.06 g/s, a bit slow |
| 08:07 | 21 | 19.8 | 44.9 | 1:2.27 | 26 | 1.73 g/s, overshot (dose −1 g + warm-up). Next: grind 20, stop ~40 g |
| 15:21 | 17 | 22 | 36.8 | 1:1.67 | 42 | 0.88 g/s, slow |
| 15:24 | 18 | 20.6 | 54.1 | 1:2.63 | 34 | 1.59 g/s. Ran long (auto mode?). Next: grind 18, manual, stop at 41 g |

Method that works: manual mode, stop by scale at 1:2.

Note: at ~30 min after power-on, morning (full cold start) grind 20 → 0.67 g/s; afternoon (machine used until ~09:00) grind 19 → 1.45 g/s. Time since power-on is only a reliable reference after a full cold start; after a shorter break the grinder starts partly warm. After short breaks, start near the warm setting.

Practical idea: power on 45–60 min before the first shot (timer or Home Assistant), so shots are pulled on a warm, stable grinder. To check: does standby/auto-off (5–20 min, cannot be disabled) cool the grinder again?

Pattern across both machines (~40 shots): harshness recurs at many settings; best result only "nice, a bit of chocolate" (2026-11-17 15:59). Beans (Supreme, packed 2026-10-01, ~7 weeks) are outside Sage's 5–20 days window. Test a fresh bag (roasted within 2–3 weeks, roast date on bag) to separate bean age from settings.

Auto Dial-In is ON (does not change grind while idle; only after shots). After the 07:24 shot it moved grind 18 → 20 by itself. From here: no manual grind changes, log the grind Auto Dial-In picks after each shot, to see if it follows the warm-up drift.

**Finding: cold machine grinds much finer, same as on the Oracle Touch.** At grind 18, flow cold 0.59 g/s vs warm 1.9 g/s (~3×). Yesterday's warm setting grind 13 → today cold grind 14 choked. Same grinder-on-heated-machine design, same effect. Plan: cold start at ~grind 22, step finer as the machine warms (toward 13–14 when fully warm). Log time of each shot to map the drift.

Notes: grind time cannot be set on the SES995 — the machine sets the dose itself. Dose link to grind and tamper height is NOT confirmed: at 23.6 mm the dose was 20.5 g at grind 14 but 22.4 g at grind 13. Dose appears to vary ±1–2 g shot to shot. Weigh every dose; measure spread with repeated shots at one setting before concluding.

## Archive — Sage Oracle Touch (SES990)
- [[Archive/Espresso - Sage Oracle Touch SES990/2026-11-12 Black Coffee Supreme|2026-11-12 Black Coffee Supreme]] — shots 1–29 (12–14 Nov). Findings: hopper beans staling, single dose vs loaded hopper, grinder drifting ~7 steps coarser over ~3 h of power-on. Last settings: grind 15 cold, grind 8–10 after 1–3 h, 93 °C, ~19 g → ~39 g.
