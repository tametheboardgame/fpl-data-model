# S2 | Independent review brief

[Decision record](decisions.md) · [Task register](plan.json) · [Baseline](baseline.md)

The author of S1 has prepared this checklist. It is not the independent verdict. A reviewer who did not design the proposal should record a separate assessment in `docs/v2/review.md`.

## Reconstruct before reading the conclusions

Use the register's baseline commit for the original files. Keep model versions and seasons separate. Do not fetch new provider data or refresh the live model for this exercise. Document any unrepeatable result and supply a counterexample where possible.

1. Use [the forecast manifest](research/R13-results.json) to locate the control snapshots. Verify cut-off, model and player counts against their source files. Independently join the three preceding rounds. Report how both points and minutes change for regulars. Test a tie-break and why the shortlist cannot be a legal season total.
2. Reconstruct a scoring week from player-fixture events without using total points as an input. Include a defender below 60 minutes, a bonus tie and a dismissal. Check whether the proposed replay distinguishes submitted from final scoring picks and handles vice-captaincy, substitutions and Free Hit reversion.
3. Reconstruct GW18 buying power from the transfer history and earlier chip usage. Verify a legal alternative and a rejected over-budget pair. Challenge assumptions about purchase price, price falls and unaffordable intermediate states. Record unknowns rather than using today's price by default.
4. Count observations by provider, team, fixture and forecast time. Distinguish pre-kick-off from pre-deadline. Verify whether the historic freeze, source timestamp and first receipt time are available. Inspect club joins after transfers and home-away consistency.
5. Challenge R8's independence stress test and R12's precision calculations. Distinguish an illustrative scenario from an observed production error. Identify the least expensive test that could disprove the proposed minutes-first approach.
6. Check permitted data handling, public exports, private cache cost, provider quotas, missing cup fixtures, isolated jobs and rollback. Identify a workable £0 path without new APIs. Check whether the timetable fits the actual runner and the review deadlines.

## Decision to record

For each material objection record the evidence, severity, proposed resolution and whether it changes scope or timing. Specify which assumptions would invalidate the comparison. Provide a realistic prospective design with stopping criteria, uncertainty and the position on insufficient evidence. Record **proceed**, **revise** or **stop** and the strongest reason against that conclusion.

Update the decision record, task register, root state and roadmap with the review outcome. Keep the original evidence and earlier conclusions visible. Do not start B1 merely because an assessment is favourable.
