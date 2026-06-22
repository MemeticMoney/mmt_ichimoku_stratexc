# Phase 2 2D Findings Report

## Purpose

This focused pass tested whether a separate `2D` MMT Ichi profile pair could increase trade frequency while preserving the strong profitability and drawdown profile seen in the existing profile strategy.

The answer is useful but selective:

- `2D` is strategically useful for selected symbols.
- `2D` should remain a separate tool, not a blanket replacement for the existing 3D / weekly profile model.
- Experimental `240` confirmation rows remain research-only because `240` is a lower confirmation frame than the 2D chart.
- After the June 2026 `bearishTkCross` fix and optimizer rerun, `KRE` no longer earns 2D promotion.

## Scope

- Symbols: core 8
- Chart timeframe: `2D`
- Confirmation candidates: `W`, `D`, and experimental `240`
- Direction diagnostics: `Long Only`, `Short Only`, and `Both`
- Official direction defaults: long for all symbols except `LQD`, which remains short
- Strategy defaults: `75%` equity, `0.1%` commission, `1` slippage, no pyramiding

## Promotion Rules

- `2D Strategic`: passing non-4H result, profit factor at least `1.75`, max drawdown at or below `25%`, and materially useful trade frequency.
- `2D Tactical`: passing non-4H result that improves frequency but is meaningfully weaker than the current strategic anchor.
- `Experimental 4H Review`: best result came from the lower-timeframe `240` confirmation path.
- `Do Not Promote`: failed quality gates, was thin-data, relied only on an unsuitable branch, or underperformed after post-fix revalidation.

## Post-Fix Revalidation Results

The `2D` optimizer was rerun after correcting the `bearishTkCross` state transition in the profile Pine scripts. These are the non-4H rows now used for evidence classification.

| Symbol | Revalidated 2D Class | Best Non-4H HTF | 2D Cloud | 2D PF | 2D Win % | 2D DD % | 2D Trades | Current Anchor | Anchor PF | Decision |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | --- |
| `COINBASE:BTCUSD` | 2D Strategic Candidate | `D` | `20/73/96/36` | `16.59` | `68.75` | `15.18` | `16` | `3D 22/40/104/64` | `13.98` | Keep 3D primary; monitor 2D candidate |
| `COINBASE:ETHUSD` | 2D Tactical Candidate | `W` | `7/22/60/26` | `4.84` | `57.89` | `24.60` | `19` | `3D 11/26/44/30` | `4.21` | Keep 3D primary; use 2D context |
| `COINBASE:SOLUSD` | Research Only / Do Not Promote | `D` | `22/40/104/64` | `3.00` | `30.00` | `24.03` | `10` | `3D 7/22/52/22` | `4.05` | Do not promote 2D |
| `SPY` | 2D Strategic Revalidated | `D` | `14/64/80/52` | `5.48` | `54.00` | `13.99` | `50` | `2D 14/64/80/52` | `5.48` | Keep 2D primary |
| `GLD` | 2D Tactical Candidate | `D` | `14/64/128/40` | `9.20` | `47.62` | `10.19` | `21` | `1W 11/30/44/26` | `12.59` | Keep 1W primary; use 2D context |
| `DBC` | 2D Tactical Revalidated | `W` | `7/26/60/26` | `3.44` | `46.15` | `13.54` | `26` | `3D 7/22/60/30` | `5.77` | Keep 3D primary; use 2D tactically |
| `LQD` | 2D Tactical Revalidated | `W` | `7/30/60/30` | `4.40` | `55.56` | `3.09` | `18` | `3D 9/26/60/30` | `8.27` | Keep 3D primary; use 2D tactically |
| `KRE` | Do Not Promote | `D` | `11/26/44/22` | `0.99` | `34.78` | `27.30` | `46` | `3D 20/61/96/30` | `4.96` | Downgrade 2D; use 3D primary |

## Practical Takeaway

The clean post-fix promotion is `SPY` on `2D` with `D` confirmation. `DBC` and `LQD` remain useful tactical 2D context, but their 3D anchors are higher quality. `BTCUSD`, `ETHUSD`, and `GLD` have interesting 2D candidates, but the existing anchors remain cleaner strategic defaults. `SOLUSD` and `KRE` should not use 2D as promoted evidence from this run.

Treat `240` confirmation rows as research leads only. They can be studied manually, but they should not drive production evidence or default profile promotion without a separate approval step.
