# Phase 2 2D Revalidation - 2026-06-15

## Why This Revalidation Exists

The profile Pine scripts had a `bearishTkCross` state-transition bug in the Profiles and 2D variants. The bearish line used the bullish prior-state check, so the 2D strategy results had to be rerun before any 2D promotion could be trusted.

This document records the post-fix 2D optimizer outcome and the resulting trust decisions for the core 8.

## Run Scope

- Config: `optimizer/phase2-2d-core8.json`
- Phase: `phase2`
- Total completed runs: `20,412`
- Chart timeframe: `2D`
- Confirmation candidates: `W`, `D`, and research-only `240`
- Default direction set: long for all symbols except `LQD`, which remains short
- Promotion basis: non-4H rows only

## Revalidated Decisions

| Symbol | Production Decision | Best Non-4H HTF | Cloud | PF | Win % | DD % | Trades | Notes |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| `COINBASE:BTCUSD` | Keep 3D primary; 2D candidate only | `D` | `20/73/96/36` | `16.59` | `68.75` | `15.18` | `16` | Strong row, but current 3D anchor remains cleaner and already established. |
| `COINBASE:ETHUSD` | Keep 3D primary; 2D tactical context | `W` | `7/22/60/26` | `4.84` | `57.89` | `24.60` | `19` | Useful frequency, but drawdown sits close to the quality target. |
| `COINBASE:SOLUSD` | Do not promote 2D | `D` | `22/40/104/64` | `3.00` | `30.00` | `24.03` | `10` | Thin and weak win profile; 3D remains the better evidence despite thin trade count. |
| `SPY` | Keep 2D primary | `D` | `14/64/80/52` | `5.48` | `54.00` | `13.99` | `50` | Best practical 2D revalidation result: good PF, strong sample, controlled drawdown. |
| `GLD` | Keep 1W primary; 2D tactical context | `D` | `14/64/128/40` | `9.20` | `47.62` | `10.19` | `21` | Strong 2D context, but 1W remains the cleaner strategic anchor. |
| `DBC` | Keep 3D primary; 2D tactical context | `W` | `7/26/60/26` | `3.44` | `46.15` | `13.54` | `26` | 2D adds frequency; 3D keeps the higher-quality profile. |
| `LQD` | Keep 3D primary; 2D tactical context | `W` | `7/30/60/30` | `4.40` | `55.56` | `3.09` | `18` | 2D is usable context; 3D remains stronger by PF and drawdown. |
| `KRE` | Downgrade 2D; use 3D only | `D` | `11/26/44/22` | `0.99` | `34.78` | `27.30` | `46` | The prior promoted 2D row failed after the fix and should not be trusted. |

## Production Trust Model

- `SPY` remains the only 2D primary strategic anchor from this revalidation.
- `DBC` and `LQD` are revalidated tactical context, not primary anchors.
- `BTCUSD`, `ETHUSD`, and `GLD` are context candidates only.
- `SOLUSD` and `KRE` are not promoted on 2D.
- `240` confirmation rows remain research-only and must not drive production evidence escalation.
