# Oracle research decisions | 29 December 2026

[Programme](README.md) · [Task status](plan.json) · [Original findings](baseline.md) · [Research questions](research.md)

**Recommendation for independent review.** Keep the existing points forecast as the control. Rebuild the way we establish which decisions were possible, score them and test them. Then change one prediction component at a time, beginning with availability and minutes. Keep incremental provider spend at **£0**. This is a proposal for S2. No model, account, data collection or deployment change follows from this record.

**Review completed.** The [S2 response](#s2-response-and-revised-scope) supersedes the work order below. The original S1 proposal and dates are retained for comparison.

## Why the priorities changed

[Thirteen weekly forecasts](research/R13.md) supplied 8,595 player-weeks comparable with a simple trailing form forecast. Among regular players V1 had lower points error (2.29 versus 2.69) but higher minutes error (17.55 versus 16.82 minutes). Results varied by position. The [weekly XI comparison](research/R6.md) against ownership tied on score 12 times and lost three times. These answer different questions. A better individual points estimate can coexist with poor squad decisions.

The strongest case for a larger rewrite is that missing replacements, independent match events and separate chip planning interact. The strongest case against it is that replacing all three at once would obscure the source of any change. Begin with a replay that can distinguish a rule correction, an improved forecast and a better use of unchanged forecasts.

## Decisions and alternatives

1. **Keep the collection and snapshot infrastructure, verify the time and permissions.** [R10](research/R10.md) identified conflicting dates and 25 historical club mismatches. The current team feature builder already uses the correct fixture side. Preserve it. Require season checks and effective dates for new consumers. [R11](research/R11.md) found a public raw export path with unresolved redistribution rights. Review that path before expanding ingestion. No history rewrite or repository visibility change is proposed.
2. **Prioritise affordable, legal decisions.** [R4](research/R4.md) found 422 feasible pairs in a narrow test. Two players outside their raw positional top ten formed the third-best pair on one-week mean. First implement true sale proceeds, integer budgets, Free Hit reversion and an exact test for small transfer pools. Compare joint Bench Boost and transfer choices with holding. Keep beam search for larger problems until the additional value of a solver is demonstrated.
3. **Reconcile outcomes before comparing strategies.** [R9](research/R9.md) reconstructed 15,562 historical points exactly from final attributed events. [R3](research/R3.md) identified simulator rule and distribution discrepancies. Separate the scoring contract from imperfect event forecasts. [R6](research/R6.md) found 3,448 of 61,976 market rows at or after FPL lock. Compare the last usable snapshot before the actual decision, preserving the separate pre-kick-off study. Give each simulated strategy its own continuous squad, bank, chips and hit ledger.
4. **Make minutes the first challenger.** [R2](research/R2.md) and [R8](research/R8.md) show that exclusions outlive their evidence and GW18 has 208.13 projected starting places versus 220 usual places. Test fixture eligibility, roles before absence, substitute probability and full-match chances first. Check club totals and allow unknown replacements. Avoid scaling every player's minutes upwards.
5. **Keep news processing small.** [R7](research/R7.md) found 27 percentage phrases duplicating an existing numeric field. Parse structured restrictions once. Treat dates as uncertain unless clearly binding. Require original source, timestamp and supported identity for additional assertions. Defer hosted language models and untraceable predicted line-ups.
6. **Test team and player forecasts separately.** [R1](research/R1.md) found a small clean-sheet gain in a simple diagnostic over 110 matches. This is insufficient to replace V1. Compare a cheap opponent-adjusted scoring baseline before fitting hierarchical or machine learning alternatives. [R13](research/R13.md) supports retaining V1 as a comparator. [R12](research/R12.md) shows why a deterministic seed cannot settle near ties. Test seed stability on shortlisted routes and reserve joint match simulation for a measured gap.
7. **Evaluate the free data option only after the core tests.** [R5](research/R5.md) proposes a football-data.org European schedule pilot. Its free schedules may lag. The first check is whether it identifies non-league midweek matches early enough to improve rest information. OpenFootball matched all 380 home-away pairs but only had 45 final scores against 170 in our sample. Use it for cross-checks only. Keep one quota-limited market source if permitted. Do not buy overlapping access.

## Proposed January work order

The original research target ran to 3 January. Finishing earlier creates time for independent review. It does not bring forward any live change.

- **Now to 7 January 2027.** S2 independently reproduces the main results, challenges the scope and identifies changes. Confirm the source policy, evaluation plan and build decision.
- **8 to 10 January, if authorised.** B1 identifies information available by deadline. B2 reconciles player scoring, manager state and sale proceeds. Include a test for a temporarily unaffordable intermediate transfer in an affordable pair. No new provider is needed.
- **11 to 13 January.** Prioritise a small legal replay with automatic substitutions, vice-captain fallback, chip limits and hold comparisons. Build a fixture-specific eligibility and minutes experiment only after the replay is sound. Test cheap linked transfers and Bench Boost on fixed inputs.
- **14 to 15 January.** Test the candidate in isolation, verify replay fixtures and data cut-offs, profile execution, check fallback and freeze the comparison. Defer anything unfinished. Use a narrower shadow or skip GW21 if needed.
- **16 to 31 January.** Shadow only, aiming at GW21–23. Log paired recommendations and misses before each deadline. No missed prediction can be backfilled as live. Track transfer registrations and postponements. Keep one V1 source of advice.
- **1 to 4 February.** Reconcile January transfers and finalised scores. Review coverage and operational safety. GW24 is the earliest possible consideration under the previous plan. Continue V1 if the evidence is insufficient, which is likely after three live weeks.

## First forecast experiment to pre-register

Use identical frozen inputs, player rate estimates, season rules, decision budgets, seeds and feasible squad pools. Compare unchanged V1, a three-gameweek minutes baseline and fixture-specific minutes with uncertainty over future return dates. Include the same handling of debutants and a separately reported cold-start cohort. Correct deterministic rule errors symmetrically for candidate comparisons and retain a separate as-served V1 audit.

- **Primary diagnostic.** Compare paired errors in the probability of playing at least 60 minutes for players defined before the deadline. Report likely regulars (at least 180 minutes in the prior three gameweeks), affected return and replacement episodes and the full pool. Freeze a genuine threshold probability per fixture for each arm. Mean minutes alone cannot identify the probability of reaching 60. Historical R13 cannot by itself test this forecast.
- **Secondary checks.** Minutes MAE, starts, full matches, points accuracy, legal net manager points, substitutions, missed alternatives, current-week and later-week calibration. Show the cost of optional mini-league risk-taking separately. Any claim of a better strategy needs a legal season replay and fresh evidence.
- **Hard failures.** Known ineligible starts, duplicate chips, illegal positions, unresolved money misrepresented as affordable, future data, unexplained point mismatches, unauthorised data exports, a production write from a shadow or a non-reproducible result under identical inputs. Fix or exclude the failing path before using it.
- **Review criteria.** S2 should predeclare the practical effect, paired design, coverage, cohort sizes, uncertainty, runtime and stopping dates. Challenge R6's illustrative 0.5-point hurdle against available statistical power. A small live sample is an operational check. It cannot bypass the [production policy](../../data/model/ensemble_production_policy.json) or reopen spent evaluation sets. No numeric threshold proposed here is an approved gate.

## Constraints and outstanding questions

The initial experiment uses existing data and offline computation. Record wall time, memory and marginal runner cost before scheduling. External credentials, private storage, hosted AI and new subscriptions are outside this research. No fee is authorised. Use synthetic events where evidence is missing and label them. If the required historical input could not have been observed then, collect fresh evidence instead.

The unresolved questions for independent review are whether historical financial state is reconstructible, whether publication is permitted, whether full-season comparison has adequate independent observations, and how much January work can safely fit. The next task is [S2](review-brief.md). Implementation, release and promotion are separate decisions.

## S2 response and revised scope

**29 December 2026. Revise.** [Independent review](review.md) · [Evidence](research/S2-results.json) · [Prospective protocol](review-protocol.md)

- **Keep** the control points model, the £0 budget and the original 8–15 January window as a proposal. The archived 13-week comparison held up, including the inputs recovered at each forecast. Regulars' absolute minutes error and squared error favour different models.
- **Narrow the build decision** to offline B1 and B2. Profit sharing changed the example GW18 budget by £0.3m. The GW8 strategy score omitted 18 valid bench points. Reconcile finances, legal scores and dated manager state before changing forecasts. Use 8–10 January for inputs and purchase history, 11–13 January for scoring and replay cases, and 14–15 January for testing if authorised. Carry over unfinished work.
- **Change the first forecast question.** Of 86 first qualifying players with a dated absence, 50 reached 60 minutes in at least one of the next five rounds after the immediate one. Evaluate the third-round probability directly. A blanket reset to recent minutes worsened absolute error on the paired cases. Keep the as-served audit. Require separate approval for B3 after B2.
- **Defer** the fixture feed, broad model replacement, solver and joint strategy changes. The permissions review remains open. No restricted inputs should enter new exports.
- **Revise the calendar.** S2 finished before the 4–7 January review window. Use that window for the scope decision. GW21–23 can check operations only if separately approved. By 1–4 February only the first of those three third-round outcomes can be final. Defer the original GW24 release consideration. Insufficient evidence means V1 continues.

The next instruction required is a decision on B1 and B2 implementation. No build, publication, account action or change in production policy follows from S2.
