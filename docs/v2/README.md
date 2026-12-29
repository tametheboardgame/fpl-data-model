# Project Oracle | FPL V2

**29 December 2026.** All 13 [research reports](research.md) and the [S1 decision record](decisions.md) are complete. Next is [S2 independent review](review-brief.md). See the [register](plan.json) for task status. V1 continues to provide all live advice. This plan starts no jobs and grants no permission to change the model, publish forecasts or act on an FPL account.

The question for January is which changes help a manager make better decisions with the squad, money and information actually available at each deadline. A simpler model, a targeted repair or keeping part of V1 are all valid findings. Research can change the architecture, scope, order, dates and even whether a full rebuild is worthwhile.

## What the research changed

Keep V1 as the points benchmark. First reconstruct legal squads and finances, then test availability and minutes by fixture. [The archived forecast comparison](research/R13.md) explains why. [The free data assessment](research/R5.md) recommends a European fixture pilot with no additional spend, subject to coverage and [publication checks](research/R11.md). [January priorities and proposed tests](decisions.md) are open to revision in S2.

## Pick up the work

1. Read [AGENTS.md](../../AGENTS.md), [PROJECT_STATE.md](../../PROJECT_STATE.md), [ROADMAP.md](../../ROADMAP.md) and the [production policy](../../data/model/ensemble_production_policy.json) on current `main`. Check the branch head, open PRs and CI for newer work.
2. Open the [task register](plan.json). It records Oracle task status, dependencies, target dates and output paths. All paths in it are relative to the repository root. Output paths are prospective until a report is saved. Check linked work and open PRs before starting a task.
3. **`Start ORACLE-NEXT`** means resume your unfinished brief or take the first ready research or review task whose dependencies are complete, in register order. **`Start ORACLE-R4`**, for example, selects the optimisation brief directly. Completed briefs can be inspected by ID. Reopen one only for a new question or new evidence. [Read the briefs](research.md) and the [dated V1 findings](baseline.md) first.
4. For a single-brief request, stay with that brief. For a programme-wide request, save each investigation separately and continue in scope. For shared work, record `in_progress`, the contributor or work link and the next step so others can avoid duplicating it. Record the findings at its output path. When saving progress, update its status and evidence reference in the register, then update both root handover files for material changes. Leave a specific next step for unfinished work. Preserve other contributors' changes.
5. If no research or review task is eligible, report the outstanding dependencies or the decision needed. A date passing cannot unlock implementation. `FPL-NEXT` and `FPL-22E` retain their live gameweek meaning.

## Target calendar

All dates are inclusive in UK time. Recheck the [fixture schedule](../../data/chatgpt/fixtures.csv) and official deadlines when work resumes. The [January transfer window](https://www.premierleague.com/en/news/4508636) runs from 1 January to 23:00 GMT on 1 February 2027.

- **29 December 2026 to 3 January 2027 | Research.** R1 to R7 and follow-up investigations R8 to R13 completed on 29 December. See [all results](research.md).
- **4 to 7 January | Synthesis and challenge.** S1 was completed early on 29 December. S2 independently tests the proposed design and acceptance criteria and may start early. Decide what to keep, change, defer or drop before committing to a build.
- **8 to 15 January | Provisional development window.** GW20 currently ends on 7 January and GW21 starts on 16 January. If authorised, prioritise a reproducible baseline, legal replay and the smallest testable improvement. Move unfinished work to a later window.
- **16 to 31 January | Parallel forecasts.** Aim to freeze separate V1 and V2 forecasts before the GW21, GW22 and GW23 deadlines. Skip any missed deadline. Score each week only after official finality, including GW23 matches on 1 February.
- **1 to 4 February | Review.** After the transfer window closes, reconcile transfers, roles and eligibility. Review results and unresolved risks. Defer the decision if results are incomplete.
- **GW24 onwards | Earliest possible production consideration.** Three live comparisons are an initial operational check. They cannot establish superiority on their own. Extend shadow testing as needed. Only an explicit, evidence-backed production decision can change the live model.

## How research changes the roadmap

The [S1 decision record](decisions.md) links proposals to supporting and conflicting evidence, costs, alternatives and tests. For S2, have an independent reviewer try to disprove the case. Document disagreements and any changes before implementation. Revise this page, the register and the root handovers together. Keep the original target dates and the reason for any revision in the decision record.

Before evaluating candidates, specify the comparison periods, minimum evidence, metrics, thresholds and failure conditions. Honour the [existing validation restrictions](../backtesting.md), including the closed 2025/26 holdout and exposed FPL-22C evidence. Keep genuinely unseen observations for prospective evaluation. Never relax a gate because a preferred candidate failed.

## Candidate build sequence

These packages describe the longer-term scope. The [S1 work order](decisions.md#proposed-january-work-order) narrows the first build, subject to S2. Use the eight-day window for the highest priorities and replan any remaining packages.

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
