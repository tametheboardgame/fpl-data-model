# Oracle research briefs

[Plan](README.md) | [Task status and output paths](plan.json) | [V1 findings](baseline.md)

Each brief can be given to a separate researcher. Use the same evidence standard across all investigations so a later review can compare them. [The register](plan.json) tracks which reports have been written. Research covers the whole programme. Each brief has a separate output.

## Completed investigations

- [R1 | Football match prediction](research/R1.md)
- [R2 | Player returns and availability](research/R2.md)
- [R3 | FPL scoring and existing models](research/R3.md)
- [R4 | Squad optimisation and strategy](research/R4.md)
- [R5 | Data sources and reliability](research/R5.md)
- [R6 | Evaluation and decision quality](research/R6.md)
- [R7 | AI-assisted news and automation](research/R7.md)
- [R8 | Club line-ups and replacement minutes](research/R8.md)
- [R9 | Season scoring reconciliation](research/R9.md)
- [R10 | Deadlines and historical identity](research/R10.md)
- [R11 | Publication and storage review](research/R11.md)
- [R12 | Simulation precision and decision stability](research/R12.md)
- [R13 | Player forecasts against recent form](research/R13.md)

[Forecast comparison data](research/R13-results.json) · [S1 decisions](decisions.md) · [S2 review brief](review-brief.md) · [Independent verdict](review.md) · [Replication results](research/S2-results.json) · [Proposed test](review-protocol.md)

## Instructions for each investigation

Use `Start ORACLE-R1` through `Start ORACLE-R13` with the corresponding brief. Read the [prediction contract](../prediction_contract.md) and inspect the relevant implementation. Investigate published research, reproducible implementations and credible counterexamples. Distinguish evidence about predicting football from evidence that a method improves FPL decisions. Identify what was actually known at the time of each prediction.

Write a Markdown report at the path in the register. Include these sections.

- **Decision.** State the question, recommendation, strongest objection and what would reverse the conclusion.
- **Evidence.** Cite primary papers, official sources and reproducible code with links, dates, versions, seasons, sample sizes, baselines, results and limitations. Label claims that could not be independently verified.
- **Options.** Compare the existing approach, a simple alternative and any more complex method on the same criteria. Include a credible case for keeping V1.
- **Feasibility.** Identify fields, historical coverage, publication times, rights, fees, quotas, dependencies, compute and GitHub Actions runtime. Describe a fallback when information arrives late or is unavailable.
- **Experiment.** Give a testable hypothesis, leakage controls, comparator, decision metric, proposed success and rejection criteria, uncertainty and required sample. State what needs new prospective observations.
- **Roadmap impact.** Reference the relevant finding IDs and proposed B packages. Recommend retain, replace, investigate, defer or remove. Record remaining questions and the next handoff.

Use this phase for evidence gathering and design. Do not alter production data, buy access, deploy services or start model development as part of a brief.

## R1. Football match prediction

Which estimates of team scoring and conceding improve player forecasts? Compare home and away scoring rates, Poisson, Dixon-Coles, bivariate Poisson, Bayesian partial pooling, dynamic team strength, Elo, expected goals, machine learning, ensembles and market probabilities adjusted for bookmaker margin. Test schedule strength, promotions, new managers, low scores and home advantage. Compare with V1 fixture difficulty and simple averages. Require a route from team probabilities to player opportunities.

## R2. Player returns and availability

How should minutes, role and involvement evolve by fixture? Separate eligibility, fitness, starting, substitute appearances, playing 60 minutes and full matches. Investigate injury recovery, uncertain return dates, suspensions, parent-club exclusions, rest, congestion, replacement players, ageing, small samples and new clubs or leagues. Compare player xG, xA, set-piece shares and position-specific rates with simple recent form. Specify how to avoid penalising a returning player twice. Include at least one temporary absence and one gradual return example across six weeks.

## R3. FPL scoring and existing models

Which approaches have credible FPL-specific evidence? Review academic studies, open-source projects, public projection systems and documented methods from successful managers. Separate reproducible results from anecdotes and survivor bias. Compare independent player simulations with shared match outcomes for clean sheets, scorer and assister links, saves, defensive contributions, bonus competition, cards and captaincy upside. Account for scoring changes by season. Identify reusable tests and licence constraints.

## R4. Squad optimisation and strategy

How much does a better search improve legal net points? Compare the existing beam search with simple heuristics, mixed-integer optimisation, dynamic programming and stochastic or Monte Carlo methods. Include cheap enabling moves, bank and sale proceeds, price risk, transfer rollover and hits, bench coverage, automatic substitutions, captain fallback and joint transfer and chip timing. Consider all four chips, half-season expiry and confirmed versus possible blanks and doubles. Test a six-week rolling plan with a firm first action and later contingencies against a season-level chip budget. Quantify any extra cost of pursuing a rival.

## R5. Data sources and reliability

What can we legally, affordably and reliably obtain before each deadline? Inventory current feeds and gaps, official FPL data, historical archives, club reports, injury and training news, predicted line-ups, transfer registrations, event data, markets and set-piece roles. Verify actual access, redistribution terms, historical timestamps, identifiers, free-tier limits, update latency and failure modes. Compare an attainable free baseline with optional paid upgrades. Separate registered sources from those supplying usable observations. Show how to detect duplicate reports.

## R6. Evaluation and decision quality

How can we tell whether an improvement survives real deadlines? Design walk-forward tests that separate fixed-squad selection from a continuous, legal season replay. Include V1, ownership, simple form and hold benchmarks with equivalent information and resources. Specify how to handle missing snapshots, rule changes, finality, chips, selection bias and repeated trials. Compare calibration, ranking, minutes, haul detection, net points, regret and uncertainty across weeks. Explain how to preserve fresh evidence given the [previous evaluations](../../PROJECT_STATE.md). Propose gates before results are seen.

## R7. AI-assisted news and automation

Can structured extraction from club reports, press conferences and transfer news add reliable evidence beyond simpler rules? Compare manual review, deterministic parsing and language models. Specify source links, publication and observation times, player identity, confidence, expiry, conflicts, corrections, abstention and review. Test stale news, speculation, ambiguous names, fabricated claims and instructions embedded in source text. Measure extraction accuracy and downstream value separately. Require traceable evidence for every material change and a safe fallback on failure.

## R8. Club line-ups and replacement minutes

Check expected starts by club and by fixture against available slots. Quantify missing mass, identify problems with replacements and registrations, and compare constrained line-ups with independent player estimates. Avoid assigning absent players zero replacement cost or inflating everyone indiscriminately.

## R9. Season scoring reconciliation

Reconstruct points from final event rows for GW1 to GW17. Check exceptions, defensive contributions and tied bonus totals. Separate deterministic accounting errors from event forecast errors and define tests for unobserved edge cases.

## R10. Deadlines and historical identity

Investigate conflicting deadline records, old-season data and stable player or fixture keys. Establish the authority of each time field and safe replay rules for postponed games, transfers and new registrations.

## R11. Publication and storage review

Compare permitted access, retention and publication with the actual workflow paths. Design a no-cost fallback for sources where public redistribution has not been confirmed.

## R12. Simulation precision and decision stability

Measure the scale of random sampling error in the current forecasts, including repeatability of player and route comparisons. Propose low-cost numerical checks and separate statistical precision from genuine predictive uncertainty.

## R13. Player forecasts against recent form

Compare archived control points and minutes with a three-week baseline. Measure likely starters, position differences, shortlist performance and the effect of including zero-minute players. Keep forecast evaluation separate from a legal squad replay.

## S1. Synthesis

Read the seven original reports and the six additional investigations, including contrary evidence. Resolve differences in seasons, metrics, data availability and cost. Produce a prioritised decision record with dependencies, a feasible first experiment, a revised calendar and measurable acceptance criteria. Document rejected alternatives. Mark gaps explicitly and postpone dependent work if necessary.

## S2. Independent challenge

Have a reviewer independent of the design check the evidence, reproduce key comparisons where possible and challenge leakage, missing data, affordability, overfitting, operational cost, isolation and rollback. Record objections, responses, outstanding risks and a recommendation to proceed, revise or stop. Update the roadmap to reflect the decision. A positive review alone does not authorise implementation or promotion.
