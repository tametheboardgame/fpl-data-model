# Project Oracle | FPL V2

**29 December 2026. [S2 recommends revision](review.md).** All 13 [investigations](research.md), [S1](decisions.md) and independent review are complete. No research or review brief is ready. The [register](plan.json) stops at a decision on an offline £0 B1 and B2 build. V1 remains live. No implementation, new feed, forecast job or release is authorised.

The question for January is which changes help a manager make better decisions with the squad, money and information actually available at each deadline. A simpler model, a targeted repair or keeping part of V1 are all valid findings. Research can change the architecture, scope, order, dates and even whether a full rebuild is worthwhile.

## What the research changed

Keep V1 as the points benchmark. Reconstruct sale proceeds and legal scores first. [Original forecast records](research/S2-results.json) show a specific gap after temporary absences, while V1 beats simple form on regulars' minutes RMSE. Test later fixtures separately if authorised. [The revised scope](decisions.md#s2-response-and-revised-scope) defers new sources, broader search and strategy changes. Review [publication permissions](research/R11.md) independently.

## Pick up the work

1. Read [AGENTS.md](../../AGENTS.md), [PROJECT_STATE.md](../../PROJECT_STATE.md), [ROADMAP.md](../../ROADMAP.md) and the [production policy](../../data/model/ensemble_production_policy.json) on current `main`. Check the branch head, open PRs and CI for newer work.
2. Open the [task register](plan.json). It records Oracle task status, dependencies, target dates and output paths. All paths in it are relative to the repository root. Output paths are prospective until a report is saved. Check linked work and open PRs before starting a task.
3. **`Start ORACLE-NEXT`** means resume your unfinished brief or take the first ready research or review task whose dependencies are complete, in register order. **`Start ORACLE-R4`**, for example, selects the optimisation brief directly. Completed briefs can be inspected by ID. Reopen one only for a new question or new evidence. [Read the briefs](research.md) and the [dated V1 findings](baseline.md) first.
4. For a single-brief request, stay with that brief. For a programme-wide request, save each investigation separately and continue in scope. For shared work, record `in_progress`, the contributor or work link and the next step so others can avoid duplicating it. Record the findings at its output path. When saving progress, update its status and evidence reference in the register, then update both root handover files for material changes. Leave a specific next step for unfinished work. Preserve other contributors' changes.
5. If no research or review task is eligible, report the outstanding dependencies or the decision needed. A date passing cannot unlock implementation. `FPL-NEXT` and `FPL-22E` retain their live gameweek meaning.

## Target calendar

All dates are inclusive in UK time. Recheck the [fixture schedule](../../data/chatgpt/fixtures.csv) and official deadlines when work resumes. The [January transfer window](https://www.premierleague.com/en/news/4508636) runs from 1 January to 23:00 GMT on 1 February 2027.

- **29 December 2026 to 3 January 2027 | Research.** R1 to R7 and follow-up investigations R8 to R13 completed on 29 December. See [all results](research.md).
- **4 to 7 January | Build decision.** S1 and S2 finished on 29 December. Consider the narrower B1 and B2 scope and review permissions.
- **8 to 15 January | Provisional development window.** If authorised, complete financial reconstruction and legal replay checks. Reserve the final two days for testing and stop for review.
- **16 to 31 January | Optional operational checks.** GW21–23 require separate readiness and approval. Skip any missed deadline. Score only after official finality.
- **1 to 4 February | Reconciliation.** Review transfers, coverage and available outcomes. The proposed third-round test for the first three origins needs results through GW25.
- **Release consideration deferred.** The original GW24 checkpoint cannot establish a forecast gain. See the [prospective design and stopping rules](review-protocol.md). Retain V1 unless sufficient independent evidence and explicit governance approval support a change.

## How research changes the roadmap

The [S1 record](decisions.md) preserves the original case and dates. The [independent review](review.md) records objections, counterexamples and revised priorities. Record any future changes here, in the register and in both root handovers.

Before evaluating candidates, specify the comparison periods, minimum evidence, metrics, thresholds and failure conditions. Honour the [existing validation restrictions](../backtesting.md), including the closed 2025/26 holdout and exposed FPL-22C evidence. Keep genuinely unseen observations for prospective evaluation. Never relax a gate because a preferred candidate failed.

## Candidate build sequence

The packages below describe the longer-term scope. [S2](review.md) limits the proposed first build to B1 and B2. The review requires a separate decision before proceeding to the next package.

- **B1 | Data and squad state.** Reconstruct prices, finances, club changes, chip history and the information available at each deadline. Flag unknowns. Keep confirmed actions distinct from published picks.
- **B2 | Legal replay.** Carry the same squad forward through a season, enforce the applicable rules and reconcile example weeks with official scores. Establish V1 and simple benchmarks before tuning.
- **B3 | Football intelligence.** Track returns, suspensions, eligibility, rotation, minutes, roles, transfers and source reliability by fixture.
- **B4 | Forecasts.** Compare simple baselines with team, player and shared match models. Validate minutes, scoring events, uncertainty and individual FPL returns.
- **B5 | Squad decisions.** Compare affordable routes for the full squad against doing nothing. Test combinations, bench cover, price scenarios and the value of retaining free transfers.
- **B6 | Strategy.** Evaluate transfers with chips, captaincy, vice-captaincy, expiry and fixture structure. Separate optional mini-league risk preferences from expected points.
- **B7 | Validation and release review.** Run historical comparisons and isolated shadow forecasts, inspect disagreements, test rollback and record a promote, extend, revise or reject decision.

## Repository and production boundaries

Keep one repository. Reuse collection, historical data, immutable snapshots, deadline monitoring, fixture checks and useful tests. In this plan **V1** means the existing live system, currently `player-sim-2.0`. **V2** is the proposed project name. The existing rejected challenger remains shadow-only.

A possible future layout uses `develop/v2`, `src/v2/`, shared code under `src/shared/`, benchmarks under `benchmarks/` and a tagged V1 reference. Keep V1 in place unless a reviewed migration justifies `src/v1/`. No branch, tag, move, switch or workflow change is required for research. If built, use separate output locations and jobs with the same input cut-off. V2 must never overwrite V1 evidence or feed live recommendations during comparison.

For every deadline, a useful report should explain the affordable action, hold option, alternatives, expected net gain, uncertainty, news that could change the call and implications for later weeks. Model the chance of winning a mini-league while keeping strategic preferences separate from mean expected points. The manager makes every FPL decision.
