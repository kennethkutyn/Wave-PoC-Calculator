# Wave PoC impact calculator

A single self-contained page (`index.html`, inline CSS and vanilla JS, no build step, no JS dependencies) that estimates the realistic metric impact of an Amplitude Wave proof-of-concept. Open `index.html` in a browser; everything recalculates live. The only external request is the Inter web font (falls back to system sans-serif offline).

## Formulas

Inputs are sanitised first: blank or non-numeric values fall back to the field minimum (with an inline note), integers are rounded, and values are clamped to their min/max.

| Output | Formula |
| --- | --- |
| Iteration cycle (days) | `PoC weeks x 7 / iterations`, **not rounded**, so the stated number of cycles fits exactly in the PoC (the last Wave Investigation bar ends on the PoC end). 12 weeks / 12 iterations = 7 days, 12 / 20 = 4.2 days, 12 / 5 = 16.8 days; 1 iteration = the PoC length. Shown as weeks when it is a whole number of weeks (`1 week`), otherwise as days to one decimal with a weeks equivalent (`4.2 days (~0.6 weeks)`). |
| Accepted per cycle | `ceil(opportunities x accepted% / 100)` |
| Experiments per cycle | `ceil(accepted x implemented% / 100)` |
| Total experiments | `experiments per cycle x iterations` |
| Required sample per variant | `n = (z_a/2 x sqrt(2 p̄ (1-p̄)) + z_b x sqrt(p1(1-p1) + p2(1-p2)))^2 / (p2-p1)^2`, rounded up, where `p1` = baseline, `p2 = p1 x (1 + relative MDE)`, `p̄ = (p1+p2)/2` |
| Raw duration (days) | `ceil(2n / (weekly traffic / 7))` |
| Experiment duration | raw duration rounded **up** to a whole multiple of the business cycle (days) |
| Total expected uplift | `experiments x win rate x average uplift x conservative factor` (relative % on the key metric) |

Sample-size assumptions: two-sided z-test for two proportions, alpha = 0.05 (`z = 1.959964`), power = 80% (`z = 0.841621`), 50/50 split, relative MDE = the expected-uplift input.

## Additional benefits

All based on experiments that complete within the PoC (`completed`), except the accepted-opportunity count.

| Output | Formula |
| --- | --- |
| Winning experiments | `completed x win rate` |
| Validated learnings | `floor(2 x winning experiments)` (experiments that reached statistical significance) |
| Negative experiences not shipped | `floor(winning experiments)` (losers caught before shipping) |
| Total accepted opportunities | `accepted per cycle x iterations` |

Validated learnings, negative experiences not shipped and total accepted opportunities are whole numbers (the first two are rounded down). Winning experiments themselves can be fractional (for example 0.8) and are only used inside the formulas.

## Timeline and "completes within PoC"

Each iteration row has two bars, named in the left label column rather than on the bars: a **Wave Investigation** bar (one cycle long) and one combined **Experiment implementation + run time** bar. The implementation part is drawn in a lighter shade and the run part in solid blue. Any part that falls after the PoC end is hatched red. Exact dates are in the bar tooltips.

- Iteration `k` (1-based) starts on day `(k - 1) x cycle days`. Its experiment round starts at `start + implementation days` and ends `experiment duration` days later.
- An iteration's experiments count as completed only if the end day is `<=` PoC length in days. Experiments of one iteration are assumed to run in parallel and to each have access to the full weekly traffic.
- The headline uplift uses only completed experiments; the "if all planned experiments complete" figure uses the total.
- Start days can be fractional. Experiment duration is still rounded up to a whole multiple of the business cycle, and the completion check (`experiment end <= PoC length in days`) uses the exact, unrounded values.

## Verification with the defaults

PoC 12 weeks, 3 iterations, 8 opportunities, 30% accepted, 50% implemented, 3 days to implement, 40,000 users/week, 10% baseline, 7-day business cycle, 4% relative uplift, 20% win rate, 50% conservative factor:

- Cycle = `12 x 7 / 3` = 28 days = 4 weeks; iterations start on days 0, 28 and 56
- Accepted = `ceil(8 x 0.30)` = `ceil(2.4)` = 3; experiments per cycle = `ceil(3 x 0.50)` = `ceil(1.5)` = 2; total = 6
- p1 = 0.10, p2 = 0.104: `n` = 89,864.56, rounded up to **89,865 per variant** (179,730 total)
- Daily traffic = 40,000 / 7 = 5,714.29; `179,730 / 5,714.29` = 31.5, rounded up to 32 days, then up to the next multiple of 7: **duration = 35 days**
- Experiment windows: days 3 to 38, 31 to 66, and 59 to 94. PoC ends on day 84, so iterations 1 and 2 finish and iteration 3 does not: **4 of 6 experiments complete**
- Winning experiments `4 x 0.20` = 0.8; validated learnings `floor(1.6)` = **1**; negative experiences not shipped `floor(0.8)` = **0**; total accepted opportunities `3 x 3` = **9**
- Headline uplift: `4 x 0.20 x 4% x 0.5` = **1.6%**; if all 6 completed: `6 x 0.20 x 4% x 0.5` = **2.4%** relative uplift (10% to 10.24%)

### Example: 20 iterations (other defaults unchanged)

- Cycle = `84 / 20` = 4.2 days (shown as "4.2 days (~0.6 weeks)"); iteration k starts on day `4.2 x (k - 1)`, and iteration 20's Wave Investigation ends exactly on day 84
- Funnel and duration are unchanged: 2 experiments per cycle, so 40 experiments in total, 35 days each
- An iteration completes if `4.2(k - 1) + 3 + 35 <= 84`, i.e. `k <= 11` (iteration 11 ends on day 80, iteration 12 on day 84.2); iterations 12 to 20 end between days 84.2 and 117.8
- Winning experiments `22 x 0.20` = 4.4; validated learnings `floor(8.8)` = **8**; negative experiences not shipped `floor(4.4)` = **4**; total accepted opportunities `3 x 20` = **60**
- **22 of 40 experiments complete**; headline `22 x 0.20 x 4% x 0.5` = **8.8%**; if all complete `40 x 0.20 x 4% x 0.5` = **16.0%**

## Assumptions and limits

- Uplifts from different winning experiments are summed linearly, not compounded, and treated as independent.
- The conservative factor is a flat haircut on the expected uplift.
- The expected uplift per winning experiment doubles as the minimum detectable effect used for the duration calculation.
- Reference points for defaults: [average lift of A/B tests](https://blog.analytics-toolkit.com/2018/analysis-of-115-a-b-tests-average-lift-statistical-power/) and [experiment win rates](https://dl.acm.org/doi/pdf/10.1145/3534678.3539160).
- This is an estimation aid, not a forecast.

## Language toggle (EN / 日本語 / 한국어)

- The EN / 日本語 / 한국어 pill in the top-right of the header switches every user-facing string, including dynamic warnings, tooltips, the timeline, and number and unit formatting (Japanese: 日, 週間, 人, 件; Korean: 일, 주, 명, 건).
- The choice is saved in `localStorage` (key `wavePocLang`). `?lang=en`, `?lang=ja` or `?lang=ko` in the URL overrides it. `<html lang>` and the page title follow the selection.
- All text lives in one dictionary, `STR.en` / `STR.ja` / `STR.ko`, near the top of the script in `index.html`. Placeholders use `{name}`, and plurals use `key_one` / `key_other` variants chosen by the `n` parameter. To add a string, add the same key to all three languages and reference it with `data-i18n="key"` in the HTML or `t("key", params)` in JS.
- Fonts: Inter first, then Noto Sans JP and the macOS and Windows Japanese system fonts. Japanese text uses strict line breaking so it wraps cleanly. For Korean the stack is Inter, then Noto Sans KR, Apple SD Gothic Neo and Malgun Gothic, and Korean text uses `word-break: keep-all` so words are not split mid-syllable-block.
- Product names (Amplitude, Wave) stay in English in both languages.

## Layout and breakpoints

The page uses two columns (inputs | results) from 900 CSS px wide and up. Below 900 px it collapses to one column. The inputs column is a fluid `minmax(300px, 380px)`, and the results column is `minmax(0, 1fr)` so it can shrink. The previous breakpoint was 1180 px with a fixed 400 px sidebar. Any browser window whose CSS viewport was 1180 px or narrower rendered as one column. That includes a 1440 px display at 125% browser zoom, a window with docked DevTools, and Safari with a sidebar or split view.

Screenshots in `screenshots/`: `wave-poc-calculator-desktop-en.png`, `-ja.png` and `-ko.png`.
