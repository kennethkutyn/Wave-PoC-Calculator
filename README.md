# Wave PoC impact calculator

A single self-contained page (`index.html`, inline CSS and vanilla JS, no build step, no JS dependencies) that estimates the realistic metric impact of an Amplitude Wave proof-of-concept. Open `index.html` in a browser; everything recalculates live. The only external request is the Inter web font (falls back to system sans-serif offline).

## Formulas

Inputs are sanitised first: blank or non-numeric values fall back to the field minimum (with an inline note), integers are rounded, and values are clamped to their min/max.

| Output | Formula |
| --- | --- |
| Iteration cycle (weeks) | `ceil(PoC weeks / (iterations - 1))`; if iterations = 1, equals the PoC length. Days = weeks x 7. |
| Accepted per cycle | `ceil(opportunities x accepted% / 100)` |
| Experiments per cycle | `ceil(accepted x implemented% / 100)` |
| Total experiments | `experiments per cycle x iterations` |
| Required sample per variant | `n = (z_a/2 x sqrt(2 p̄ (1-p̄)) + z_b x sqrt(p1(1-p1) + p2(1-p2)))^2 / (p2-p1)^2`, rounded up, where `p1` = baseline, `p2 = p1 x (1 + relative MDE)`, `p̄ = (p1+p2)/2` |
| Raw duration (days) | `ceil(2n / (weekly traffic / 7))` |
| Experiment duration | raw duration rounded **up** to a whole multiple of the business cycle (days) |
| Total expected uplift | `experiments x win rate x average uplift x conservative factor` (relative % on the key metric) |

Sample-size assumptions: two-sided z-test for two proportions, alpha = 0.05 (`z = 1.959964`), power = 80% (`z = 0.841621`), 50/50 split, relative MDE = the expected-uplift input.

## Timeline and "completes within PoC"

- Iteration `i` (1-based) starts on day `(i - 1) x cycle days`. Its experiment round starts at `start + implementation days` and ends `experiment duration` days later.
- An iteration's experiments count as completed only if the end day is `<=` PoC length in days. Experiments of one iteration are assumed to run in parallel and to each have access to the full weekly traffic.
- The headline uplift uses only completed experiments; the "if all planned experiments complete" figure uses the total.
- Because iterations are spaced `ceil(PoC / (N - 1))` apart starting from day 0, the final iteration starts at or after the PoC end whenever N > 1, so its experiments can never complete inside the PoC. The page flags this explicitly rather than hiding it.

## Verification with the defaults

PoC 6 weeks, 3 iterations, 8 opportunities, 30% accepted, 50% implemented, 3 days to implement, 10,000 users/week, 10% baseline, 7-day business cycle, 4% relative uplift, 20% win rate, 50% conservative factor:

- Cycle = `ceil(6 / 2)` = 3 weeks = 21 days
- Accepted = `ceil(8 x 0.30)` = `ceil(2.4)` = 3; experiments per cycle = `ceil(3 x 0.50)` = `ceil(1.5)` = 2; total = 6
- p1 = 0.10, p2 = 0.104: `n` = 89,864.56, rounded up to **89,865 per variant** (179,730 total)
- Daily traffic = 10,000 / 7 = 1,428.57; `179,730 / 1,428.57` = 125.8, rounded up to 126 days, which is already a multiple of 7, so **duration = 126 days (18 weeks)**
- Iteration experiment ends: day 129, 150, 171, all after PoC end (day 42), so 0 of 6 experiments complete and the headline uplift is 0%
- If all completed: `6 x 0.20 x 4% x 0.5` = **2.4%** relative uplift (10% to 10.24%)

With 200,000 users/week and a 10% expected uplift, the duration drops to 7 days and 4 of 6 experiments complete (4% headline, 6% if all completed).

## Assumptions and limits

- Uplifts from different winning experiments are summed linearly, not compounded, and treated as independent.
- The conservative factor is a flat haircut on the expected uplift.
- The expected uplift per winning experiment doubles as the minimum detectable effect used for the duration calculation.
- Reference points for defaults: [average lift of A/B tests](https://blog.analytics-toolkit.com/2018/analysis-of-115-a-b-tests-average-lift-statistical-power/) and [experiment win rates](https://dl.acm.org/doi/pdf/10.1145/3534678.3539160).
- This is an estimation aid, not a forecast.
