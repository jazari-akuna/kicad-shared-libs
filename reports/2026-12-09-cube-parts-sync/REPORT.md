# 2026-12-09 — Cube parts sync

Brings KSL up to date with the parts the Cube boards (Audio, V4 power, LED FPC, LED strip receptacle) and the solder-practice kit use, and fixes broken symbol→footprint links found on the way.

## Added
| Part | Library | LCSC | Notes |
|---|---|---|---|
| TAS5805MPWPR | Audio_KSL (symbol + footprint + STEP) | C478472 | Footprint per TI drawing 4224480/A: 1.50×0.45 pads, ±2.90 rows, 3.10×4.05 EP, 12 × Ø0.2 vias on a 1.2 grid. The JLC import's 5.6×3.1 EP was wrong and was not used. Pin names checked against TI table 5-1. |
| TPS259470ARPWR | Power_Management_IC_KSL | C3662799 | Auto-retry variant of TPS259470L, same RPW package/pinout (TI comparison table). |
| GRM033R61A104KE15D | Capacitor_KSL | C76934 | 0201, C_0201_0603Metric_Receiver. |
| CL21A106KAYNNNE | Capacitor_KSL | C15850 | 0805, C0805. |
| Blackstar_Logo_10mm | Logo_KSL | — | From the V4 board. |
| FH34SRJ / FH19C / AFC01 / JAE-FA10 mates, JAE-FA1010SA1 | Connector_KSL footprints | — | Used by LED FPC / strip boards. |
| XRFWHP0740B-4R7M | Inductor_KSL footprint + STEP | C54529052 | JLC STEP replaces the scaled XGL7030 stand-in; datasheet stored locally. |
| LSM6DSV16XTR | Sensor_KSL | — | Datasheet was an LFS pointer, now the real ST PDF. |
| XL-1010RGBC-2812B DenseFlexDam | LED_KSL footprint | — | LED strip receptacle variant. |

## Fixed
- LDO_KSL TPS7A2033PDBVR pointed at `LDO_KSL:SOT-23-5_L2.9-W1.6-P0.95-LS2.8-BL`, which does not exist → `DC-DC_converter_KSL:` (same land pattern). That footprint had no courtyard or body outline; both added (courtyard ±1.70×±1.85).
- LED_KSL SK6805SIDE-FRGBW-BW-P6 footprint field had nickname `C7423108:` → `LED_KSL:`.
- LGA-14 BR/TL: courtyard and fab rectangles.

## Still broken (not touched)
- Connector_KSL `BM28B0.6-30DS-2-0.35V(51)` → `CONN-SMD_BM28B0.6-30DS-2-0.35V-51`, deleted in aab4727; only the `_CJ1-Camera` / `_LINKA-ICD` variants remain. Needs the owner to pick which.

## Gates
- check_models: new items pass (remaining failures are the pre-existing Harting 09231486921 / EG800Q seating).
- check_nda --scope all: clean.
- datasheets verify: all new parts OK except XRFWHP0740B-4R7M, which is bilingual (the maker's spec sheet is Chinese/English; no English-only version exists).
- Renders: `tas-*.png`, `xr-*.png`, `sot235-*.png`, `logo-*.png` — models seated, pin 1 matches.
- Used on a real board: the solder-practice kit loads every footprint from KSL by LCSC number; DRC 0 errors, 0 library-mismatch warnings.
