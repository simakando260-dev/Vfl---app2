# OPU — Trap Signal Mining & Integration Report

## Source and method

The analysis used the user-supplied `vfl-warehouse-2026-12-27.csv` (6,520 rows, 119 columns) and the supplied v26 `index.html`. The warehouse contains BetPawa records only. Settled results were sorted by kick-off time. For each posted pick, team form was reconstructed from that team's settled matches with kick-off strictly earlier than the target fixture; same-kickoff results were excluded. The app's existing rolling profile definitions were mirrored for GF/GA, Over/Under rates, scoreless rates, and venue splits.

The target sample was the 84 graded posted Over 2.5 picks in the CSV: 31 losses and 53 wins. The supplied audit JSON contains additional audit records, but this report's target denominator is the 84 graded posted picks actually present in the CSV.

## Active signals

All four signals are installed as BetPawa hard vetoes in the live `evaluate()` path. Any one hit adds an `OPU_TRAPS` blocking stage, changes the candidate to non-GREEN, and records the named ID and explanation in the audit. The signals are not controlled by shadow/experimental settings. They use only pre-kickoff team history and do not use odds.

| ID | Name | Rule |
|---|---|---|
| OPU-TRAP-01 | Away Concession + Dual Over-Rate Trap | Away GA5 ≥ 1.670 AND both teams' Over10 rates ≥ 0.700 |
| OPU-TRAP-02 | Home Venue Attack / Away-Split Divergence Trap | Home team has ≥3 home and ≥3 away venue matches; home venue GF ≥ 2.199 AND its away-venue Over rate ≤ 0.700 |
| OPU-TRAP-03 | Home Attack Spike + Combined Blank Exposure Trap | Home GF5 ≥ 2.200 AND (home blank10 + away blank10) ≥ 0.395 |
| OPU-TRAP-04 | Home Defensive Chaos / Attack-Output Split Trap | Home GA3 ≥ 2.333 AND home GF5 ≤ 1.600 |

### Historical coverage by signal

| Signal | Losses matched | Winners also matched | Total matches |
|---|---:|---:|---:|
| OPU-TRAP-01 — Away Concession + Dual Over-Rate Trap | 16 | 8 | 24 |
| OPU-TRAP-02 — Home Venue Attack / Away-Split Divergence Trap | 12 | 6 | 18 |
| OPU-TRAP-03 — Home Attack Spike + Combined Blank Exposure Trap | 10 | 5 | 15 |
| OPU-TRAP-04 — Home Defensive Chaos / Attack-Output Split Trap | 3 | 1 | 4 |

## Combined result

- Posted picks examined: **84**
- Losses: **31**
- Winners: **53**
- Losses matched by at least one OPU signal: **31/31 (100%)**
- Winners also matched: **12/53 (22.6%)**
- Unique matches blocked by the union: **43**
- Historical loss recall in this batch: **100%**
- Historical winner-block rate in this batch: **22.6%**

The rules therefore catch every loss in this particular CSV sample, but they also reject 12 winners. This is the trade-off in the observed sample; it should not be represented as perfect discrimination.

## Ordered 60/20/20 diagnostic

The 84 picks were ordered by kick-off and divided into 50 development, 17 middle, and 17 final picks. The installed rules were mined on the full 84-pick batch, so the final segment is **not** an untouched holdout and these figures are chronological diagnostics only.

| Segment | Picks | Losses caught | Winners blocked |
|---|---:|---:|---:|
| First 60% | 50 | 17 | 8 |
| Middle 20% | 17 | 8 | 2 |
| Final 20% | 17 | 6 | 2 |

## Integration and checks

- Updated static app entry point: `index.html`.
- Added `OPU_TRAPS` as a distinct blocking stage after the existing independent scoring gates and before final GREEN approval.
- All four signals are hard-active on BetPawa and are not exposed as shadow or experimental rules.
- Triggered trap IDs and human-readable explanations are attached to `trapResearch.hardTrapSignals` and `signals`.
- SportyBet is deliberately excluded because the supplied CSV provides no SportyBet validation data.
- Extracted JavaScript was checked with `node --check` and passed syntax validation.
- ZIP contents and archive integrity were checked before packaging.

## Limitations

The 100% loss coverage is retrospective and specific to these 84 posted picks. The rule thresholds were selected after examining this batch, which makes in-sample coverage optimistic. The 12 blocked winners demonstrate that the traps are not loss-exclusive. Future performance can differ materially. No hit-rate guarantee is made. The four signals are scoped to BetPawa; SportyBet needs its own provider-specific mining before activation there.
