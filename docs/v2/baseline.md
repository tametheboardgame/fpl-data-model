# V1 findings at GW18

[Oracle plan](README.md) | [Research briefs](research.md)

This is a dated diagnostic record for 29 December 2026. The links below pin [the reviewed revision](https://github.com/tametheboardgame/fpl-data-model/tree/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2). Recheck current behaviour before proposing a fix. Player examples describe test cases only. Use general rules in any implementation.

## Reproducible observations and proposed tests

### F1 | Transfer affordability

All 15 [published picks](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/my_team.json) lacked purchase and selling prices. The [route optimiser](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/fpl_multiweek.py#L484-L491) falls back to market value. The [GW18 recommendation](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/gameweek_report.md) used £5.0m for Verbruggen. The [transfer history](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/my_transfers.csv) implies a £4.5m purchase and £4.7m sale after profit sharing. With £0.3m banked and a £5.8m second sale, £10.8m was available against £11.0m required. The route was £0.2m short.

Test profit rounding, price falls, initial holdings, sales and repurchases, Wildcards, Free Hit reversions and confirmed changes between deadlines. Withhold a firm move if affordability cannot be established. Retain the existing free-transfer history checks.

### F2 | Six-week availability

[Availability](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/build_fpl_model.py#L554-L565) uses a next-round probability or status. [Player inputs are calculated before the fixture loop](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/build_fpl_model.py#L785-L812). For GW18 to GW23, all 22 [players](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/players.csv) with “Expected back” or “Suspended until” in their news had [zero expected minutes in all six fixtures](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/player_projections.csv). Some absences legitimately extend across the horizon.

Examples include a parent-club restriction for Grealish and dated absences for Truffert and Saka. Test eligibility for each kick-off, including two fixtures in one gameweek. Separate known exclusions from uncertain fitness and conditional minutes. Check whether recent missed starts depress forecasts even after clearance. An estimated return date alone cannot guarantee a start.

### F3 | Transfer and chip interaction

The [transfer search](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/fpl_multiweek.py) builds routes without chips. The [chip optimiser](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/fpl_chip_optimizer.py) then evaluates chip opportunities against those routes. In GW18, Bench Boost was recommended with a zero-point reserve keeper and a 9.297-point projected bench. Test whether different moves improve the joint result, including the opportunity cost of delaying the chip. Compare with holding transfers and with ordinary substitutions.

### F4 | Search and price assumptions

The [search](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/fpl_multiweek.py#L378-L414) limits candidate expansion. The [documented limits](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/docs/multi_gameweek_optimisation.md) include ten external candidates per position, two transfers per week and 60 retained states. At most 24 moves per intermediate squad survive one expansion. Future prices are fixed and a standard transfer friction applies.

These are design trade-offs. Measure missed cheap enabling moves, the value of saving transfers, price-change risk and runtime against small cases with known optima before increasing complexity.

### F5 | Strength of advice

The [decision record](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/fpl_decisions.json) flagged target ambiguity. The two leading route families differed by 0.193 against a separation threshold of 1.5. [Both could still justify acting](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/fpl_multiweek.py#L659-L681), and the deadline report allowed firm advice. Separate confidence in acting from confidence in particular players. Show the alternative and state what new information could change the choice.

### F6 | What the scores measure

The [15 weekly comparisons](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/prospective_evaluation.json) recorded 826 points for full-context selection, 828 without external context and 836 for ownership on the same starting squads. The differences were inconclusive. The 891-point system total includes independent recommendations for Wildcards in GW2 and GW3 and Triple Captain in GW14 and GW16, visible in the [weekly rows](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/prospective_evaluation.csv). It cannot represent one legal season.

The [weekly scorer](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/fpl_prospective.py#L420-L446) counts starters and captain directly. Add separate tests for formation-aware substitutions, vice-captain fallback, chip effects, transfer hits and cumulative squad state. Preserve fixed-squad comparisons as a different experiment. Report model advice, actual manager choices and simulated strategy separately.

### F7 | Missing and biased evidence

The [prediction evaluation](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/prediction_evaluation.json) covered 16 of GW1 to GW17. GW13 was absent from the [snapshot index](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/prediction_index.json). Only GW17 had a manager audit, with 58.552 predicted versus 50 official points. The [audit](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/build_fpl_model.py#L1371-L1400) reads the latest picks and requires exactly 11 positive multipliers, which also needs testing on Bench Boost weeks.

Mean forecast bias across the player pool was negative in all 16 reported weeks. Investigate by position, minutes and selection frequency before recalibrating. Archive historical picks with their dates, distinguish submitted from final scoring line-ups and identify missing evidence. Never present a retrospective reconstruction as an original forecast.

### F8 | External data and scoring

The [context summary](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/external_context_summary.json) recorded nine registered sources and 2,304 active rows out of 64,280. Only the market feed contributed. The [model summary](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/projection_summary.json) recorded zero scouting observations. Expired rows are history. Monitor coverage, freshness and independence by signal type.

The [evaluator](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/evaluate_external_context.py#L112-L134) treats every signal except expected minutes as a probability. This labels squared error on expected team goals as a Brier score in the [report](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/data/chatgpt/external_context_evaluation.json). Test binary probabilities separately from goal counts and minutes. Account for repeated updates to the same fixture.

## Further questions

The current [player simulator](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/player_return_simulator.py) draws individual outcomes. The [attack adjustment](https://github.com/tametheboardgame/fpl-data-model/blob/e8b13ca0a6db96d595e39ddd7262368b39b8b2b2/src/build_fpl_model.py#L810-L844) relies on fixture difficulty and venue. Investigate opponent strengths, joint match outcomes, bonus competition, defensive contributions and rotation. Test how new signings, tactical changes and late reports affect decisions. Any improvement over existing safeguards and simpler alternatives still needs evidence.
