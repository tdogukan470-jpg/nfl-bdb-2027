# Speed Travels: What 10 Hz Combine Tracking Tells Us About the NFL Pass Rush

**Track:** Open. The attached public notebook rebuilds every number and figure from the raw competition files; code, figures and results are mirrored at github.com/tdogukan470-jpg/nfl-bdb-2027.

**Bottom line for a front office.** (1) The 40's top speed is the one Combine movement number that reaches the field: it repeats almost perfectly and shows up in game speed, while drill first-step numbers repeat poorly and track game speed weakly. (2) Faster interior linemen cross the line of scrimmage sooner: about 36 ms per +0.5 yd/s of top speed, a link that holds when whole players are resampled in the pooled data, though adding speed does not improve get-off predictions for a held-out draft class. (3) They also tend to generate more pressure (odds ratio 1.22 per +0.5 yd/s, where 1.0 is no effect), but that gain is borderline once whole players are resampled (interval 0.99 to 1.42) and has not held out of class, so use it as a tiebreaker, not a rule. (4) For edge rushers, offensive linemen and receivers the 40 shows no consistent effect beyond size and draft slot.

## 1. The question

Which Combine movement traits carry over to regular-season NFL performance, and which do not?

Published studies find weak links between Combine tests and season production: sprint times mattered only for running backs in one [1], the tests explained about 3% of first-year performance in another [2], and correlations were scattered in others [3, 4]. Season totals mix talent with opportunity. We use per-snap outcomes from game tracking, movement rebuilt from the 10 Hz trace, one position group at a time, with size and draft slot held fixed.

## 2. What the Combine data measures

From each 10 Hz 40-yard trace we rebuilt start of motion, peak speed over 30 yd, speed at 10 yd, the 10 to 30 yd split and an acceleration time constant (Fig. 1). The stopwatch 40 is almost entirely top-end speed: across 418 prospects, tracking peak speed and stopwatch time correlate at r = -0.98. A sensor audit and data-hygiene checks are in Appendix A1.

![Fig. 1: Rebuilt 40-yard dash from 10 Hz tracking](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig1_forty.png)
*Figure 1. Left: mean speed curve of each player's fastest tracked 40 by position group (band = 1 SD). Right: tracking top speed against the stopwatch 40 time, one dot per prospect.*

**Reliability (Fig. 2).** Across repeat attempts, peak speed (0.99) and the 10 to 30 yd split (0.99) are nearly perfectly repeatable; the acceleration constant is 0.36. In the pass-rush drill, speed at 1.0 s is 0.54, at 0.5 s 0.40, first-step acceleration 0.36.

![Fig. 2: Reliability of Combine metrics (40 vs drill)](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig2_reliability.png)
*Figure 2. Test-retest reliability from repeat attempts (375 players with two 40s, 106 with two drill reps). Top speed repeats; first-step metrics do not.*

## 3. Drill first-step numbers travel weakly (Fig. 3)

For 59 linemen with both drill traces and game tracking, the 40's top speed tracks game speed one second after the snap within each group (interior r = 0.39, edge r = 0.37; pooled 0.77, inflated by the interior-edge gap). The drill's speed one second in tracks it weakly: r = 0.13 (CI -0.22 to 0.52), or 0.37 (0.17 to 0.57) without one outlier trace; the true first-step number, speed at 0.5 s, does not track it at all (r = 0.05, CI -0.26 to 0.39). We did not compute a within-group r for the drill, so the firm contrast is repeatability (Fig. 2), not a like-for-like gap in translation. The drill's peak speed does better (r = 0.47, repeatability 0.64), but that is top speed again. Trust top speed, not single-attempt first-step numbers.

![Fig. 3: Does Combine speed translate to in-game speed?](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig3_translation.png)
*Figure 3. Combine measures against in-game speed one second after the snap: the 40's top speed (left) carries over, the pass-rush drill's speed 1.0 s in (right) tracks it more weakly, and its r depends on one outlier. Dot size: game rushes.*

## 4. Method

From 2023 to 2025 regular-season tracking we computed, per snap, get-off (seconds from the snap until the rusher crosses the line of scrimmage: time to cross the line, not reaction to the snap, so it also reflects alignment depth and the blocker, which we cannot control) and pressure for pass rushers, pressure allowed for offensive linemen, and separation at pass-forward for WR/TE adjusted for route and coverage. The Combine feature is mean top speed across a player's 40 attempts, in units of +0.5 yd/s, about 0.2 s on the stopwatch at a lineman's speed. Models are GEE with standard errors clustered by player [8], controlling for weight, arm length, log draft slot, draft class, down and distance. Speed and weight correlate at -0.83 among interior linemen, so size is always in the model. Because a few heavy-usage players can make clustered intervals too narrow, every headline estimate is also re-checked by resampling whole players (a bootstrap that redraws players, each with all his snaps, 1,000 times).

## 5. Where speed shows up first: the get-off

For 75 interior linemen and 9,378 dropback rushes, each +0.5 yd/s of Combine top speed shortens get-off by 36 ms (0.14 SD; whole-player bootstrap 20 to 54 ms), about 47% of the spread in average get-off between interior players (SD 0.077 s among the 27 with 100+ rushes). The sign is the same in all three draft classes, though each class alone is imprecise (Fig. 4). This is the most direct Combine-to-game link in the data: speed measured in February shows up in the first second of an NFL rush.

![Fig. 4: Faster interior linemen cross the line sooner](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig4_getoff.png)
*Figure 4. Left: each interior lineman's raw mean get-off against his Combine top speed (players with 50+ rushes; unadjusted, so lighter players' speed advantage is mixed in; circled: the illustrative pair below). Right: the adjusted effect in milliseconds, pooled and by class, with clustered-SE (blue) and whole-player bootstrap (orange) intervals; only the pooled row excludes zero under resampling.*

**What that looks like.** A pre-specified pair (roster DT, NT or DE with 200+ rushes, same draft round, weight within 10 lb; the pair with the largest speed gap among 16 eligible players): Adetomiwa Adebawore (2023 class, round 4, 282 lb, 10.90 yd/s) averaged a 0.97 s get-off and 10.3% pressure over 408 rushes; Tyler Lacy (2023 class, round 4, 279 lb, 9.22 yd/s) averaged 1.11 s and 3.9% over 233. One pair proves nothing on its own; it shows what the averages look like for two real players.

Get-off then feeds pressure: in a formal mediation analysis [5], 20% (9% to 43%) of the speed-pressure link runs through get-off, under the assumptions in Appendix A4.

## 6. Pressure: suggestive, not confirmed

Each +0.5 yd/s raises the odds of pressure by 22% (odds ratio, OR, 1.22; clustered 95% CI 1.12 to 1.34; resampling whole players, 0.99 to 1.42). An OR of 1.0 means no effect. From the 10th to the 90th percentile of speed (9.1 to 10.7 yd/s) the adjusted pressure rate moves from 6.3% to 11.4% (Fig. 5). In scouting terms: for two interior prospects of the same size and draft range, 0.2 s on the 40 is worth about 1.4 pressures per 100 rushes. Read both as model illustrations: at a given weight interior linemen differ by only about 0.35 yd/s (1 SD), so a same-size gap of 0.5 yd/s is rare and the 10th-to-90th contrast is mostly a contrast between light and heavy players that the model holds fixed on paper.

**Table 1. Effect of +0.5 yd/s Combine top speed.** *Interior = lined up inside on the snap; 19 of the 75 are linebackers or defensive backs (3% of rushes). Roster DT, NT or DE only: OR 1.25 [1.15, 1.36], 56 players. Interior row with whole players resampled: 0.99 to 1.42. Edge: one class alone (2024) gives OR 1.39, player bootstrap 0.90 to 2.03.*

| Group | Outcome | Players / snaps | Effect (95% CI) | p |
|---|---|---|---|---|
| Interior | Pressure per rush | 75 / 9,378 | OR 1.22 [1.12, 1.34] | <0.001 |
| Edge | Pressure per rush | 95 / 10,448 | OR 1.07 [0.96, 1.19] | 0.20 |
| OL | Pressure allowed | 72 / 38,854 | OR 1.02 [0.92, 1.14] | 0.67 |
| WR / TE | Separation (yd) | 102 / 29,670 | -0.011 [-0.071, +0.049] | 0.72 |
| WR / TE, deep | Separation (yd) | 100 / 10,978 | -0.008 [-0.089, +0.073] | 0.85 |

![Fig. 5: Pressure rate vs Combine top speed (interior DL vs edge)](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig5_dose.png)
*Figure 5. Adjusted pressure rate against Combine top speed with cluster-bootstrap bands. Interior linemen rise across the speed range, though the whole-player interval on that slope just reaches no effect; the edge slope is weaker still.*

**Stress tests (Fig. 6).** Across 22 alternative specifications the odds ratio runs from 1.16 to 1.30. Only team fixed effects, sacks and the 2024 season alone have intervals touching 1.0. Dropping any single player gives 1.19 to 1.25; a permutation test gives p < 0.001. Single seasons share draft classes, so they are not independent checks.

Correcting for who reached the field, for game context and for sensor noise leaves the estimate between 1.17 and 1.23 (Appendix A1 to A3).

![Fig. 6: Robustness checks with clustered and player-bootstrap intervals](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig6_robust.png)
*Figure 6. The interior pressure effect under the baseline and key alternatives (the baseline plus all 22 alternatives are in results.json): fixed effects, outcome definitions, seasons, sensor cleaning, selection correction and the context model, with clustered-SE intervals; the orange bar resamples whole players. 1.0 is no effect.*

**Top speed, not burst.** Top speed carries the effect (OR 1.21) and burst carries none (OR 1.03, p = 0.54); the stopwatch 10-yard split adds nothing once the 40 is in (p = 0.35).

## 7. Does it hold for a new class?

A scout needs the finding to hold for the next draft, so we hide one whole draft class at a time, fit on the other two and score the hidden class. **In plain terms: for a class the model had not seen, knowing speed did not measurably improve predictions of either pressure or per-snap get-off.** Pressure: adding speed does not improve predictions for the hidden class (log-loss gain -0.48 x 10^-3, 95% CI -1.26 to +0.40; rank correlation 0.32 without speed, 0.25 with). Per class (Fig. 7) the pressure estimate exceeds 1 (2023 1.27, 2024 1.11, 2025 1.24; class difference p = 0.38), but only 2023's clustered interval excludes 1, and its player bootstrap (0.98 to 1.60) touches 1; without 2023, OR 1.09 [0.75, 1.57]. The data cannot separate a common effect from a 2023-only one. Get-off: adding speed changes held-out get-off prediction error by +0.4% (positive = worse; whole-player bootstrap -1.0% to +1.5%), plausibly because snap-to-snap noise swamps a 36 ms shift (a hypothesis we did not test); at the player level the rank correlation between predicted and actual get-off moves from 0.61 to 0.73 (33 held-out players with 50+ rushes; exploratory, no interval). A season split (fit through 2024, predict 2025) is mildly positive but its interval also includes zero (Appendix A6).

![Fig. 7: Interior pressure effect by draft class](https://raw.githubusercontent.com/tdogukan470-jpg/nfl-bdb-2027/main/figures/fig7_byclass.png)
*Figure 7. Interior pressure effect fit separately by draft class. Blue: clustered-SE intervals; orange: whole-player bootstrap. Every class leans positive; none is precise once whole players are resampled (2023 is the tightest). The last row, 2024 and 2025 together, was fit with clustered intervals only.*

## 8. How a team uses this

**Table 2. Exploratory draft-cycle and deployment matrix (small cells; cut-offs scanned, see note). POE is pressures per 100 rushes above context expectation.**

| Prospect profile | Evidence | Action |
|---|---|---|
| Interior, 10 to 30 yd split <= 2.12 s (37 players) | POE +1.7 [+0.3, +3.2] vs -0.5 for the rest; gap +2.3 [+0.5, +4.1] | Flag for a closer pass-rush look |
| Interior, split 2.12 to 2.20 s (15 players) | POE -0.2 [-2.4, +1.1] | Rely on tape and size |
| Interior, split > 2.20 s (23 players) | POE -0.9 [-1.9, +0.1] | Lower pass-rush priority; let tape decide |
| Interior up to 294 lb (the lightest band includes linebackers and DBs aligned inside) | Fast-minus-slow POE +2.3 [-4.3, +11.9] (<= 263 lb) and +3.1 [+0.6, +5.3] (264 to 294 lb) | Weigh the split here; the 264 to 294 lb gap excludes 0 |
| Interior 297+ lb (nose types) | Fast-minus-slow +0.5 [-2.4, +2.4] | No gap; use other traits |
| Edge, any speed x drill-path profile (16/18/18/15 players) | Fast: POE +1.5 [-1.8, +3.3] and -0.8 [-3.8, +0.5]; slow: -2.2 [-4.4, -0.4] and -3.0 [-6.2, +0.2] | Leans toward fast, but cells are small; judge on tape |
| OL, WR/TE | No detectable speed effect | Do not pay for speed alone |

Edge cells use the drill's path efficiency, which does not predict pressure on its own (main effect p = 0.44; speed x path interaction p = 0.54), so judge path directness on tape. Weight bands are light, mid and heavy, not positions. The fast tier (split <= 2.12 s) averages 251 lb, so "fast" there is partly "light". The split cut-off was chosen from 7 scanned values (2.01 to 2.27 s); only 2.12 s gives a fast-minus-slow gap whose interval excludes 0, so the interior rows are exploratory.

**In practice.** (1) Read speed off the 40's top speed (tracking or stopwatch), not the drill's first step. (2) Among interior prospects of similar weight and draft range, expect the faster one to cross the line about 36 ms sooner per 0.5 yd/s; treat any pressure edge as a tiebreaker. (3) *Proposed, not tested here:* get-off is logged on every rush, so a rookie's early-season get-off is a quick check on whether his Combine speed is reaching the field, long before his pressure rate settles.

## 9. Limitations

- Observational data: no causal claim beyond the mediation assumptions in Appendix A4.
- 75 interior and 95 edge players; decision-matrix cells are small.
- No single draft class pins down the pressure effect once whole players are resampled.
- The rush sample is defined by a recorded get-off, so rushes where a lineman never crossed the line are not in it; we could not test whether speed predicts that.
- No quarterback tracking, time to throw or line-up depth, so double-team and alignment are proxies.
- Edge and OL nulls mean no detectable linear speed effect, not zero.

## 10. Takeaway

At 10 Hz the 40 is a top-speed test, and its clearest game footprint is a quicker interior get-off. The pressure gain that follows (about 1.8x from slow to fast, whole-player bootstrap 0.96 to 2.75) is not yet proven out of class, so it should guide where scouts look, not replace the tape.

## Appendix A: robustness details

**A1. Sensor audit and data hygiene.** No frame in any of the 793 forty-yard attempts (2023 to 2025) exceeds 3.5 g (median peak 0.5 g), so quantization spikes do not drive the feature; rebuilding top speed with a Savitzky-Golay filter [9] or a 2.5 g limiter leaves it (r = 0.999) and the interior result (OR 1.23 and 1.22) unchanged. Public notebooks report [11] (not verified by us) that 2023-24 positions sit on a 1/60-yd grid while 2025 is full precision, so every model carries draft-class fixed effects; the 2025 and 2023 classes give similar point estimates (1.24 and 1.27; Section 7). We drop preseason and playoff games (21% of player-play rows) and keep regular-season dropbacks; including every game gives OR 1.23.

**A2. Are we only seeing the players good enough to play?** A fast lineman who never earns snaps is invisible here, which could flatter speed. Of 510 prospects, 79% appear in game tracking, but only 105 (21%) rush the passer and 48 (9%) rush 100+ times. Upweighting rushers whose profile made the field unlikely (stabilized inverse-probability weights; with AUC 0.96 the weights lean on few players) gives OR 1.17 (1.04 to 1.33), the same for 100+ rushes. A Heckman-type control function [7], with draft class as the excluded variable (so that outcome model drops class fixed effects), gives 1.22 and 1.19 (Mills ratio p = 0.16 and 0.63). The estimate shrinks slightly but survives.

**A3. Is it the player or the situation?** Some rushes are easier than others. We predicted each rush's pressure chance (xP) on 19,826 dropback rushes from game situation, formation and the distance to the nearest opposing lineman (a double-team proxy). Out of fold (folds grouped by rusher) a ridge logistic regression tied with a regularized LightGBM [10] (log loss equal to four decimals), but context predicts pressure only weakly (AUC 0.58; log loss improves 1.1% over the league rate), so POE stays close to the raw rate.

Pressure Over Expected (POE) is pressure minus xP: what the rusher adds beyond his situation. Adjusting for situation changes nothing: interior OR 1.22 (1.12 to 1.33), or 1.4 POE points per 100 rushes per +0.5 yd/s (0.8 to 2.0). Edge: OR 1.05 (0.94 to 1.18).

*Can we rank individual players? No.* A Beta-Binomial model that pulls each player's POE toward what his measurables predict cuts the spread of player POE from 13.2 to 1.6 points; at 500 rushes a player's own record gets 3% weight, because the fit finds almost no player-to-player variance beyond the measurables. Speed in that model carries OR 1.20 (likelihood-ratio p = 0.003, but player bootstrap 0.93 to 1.34): supportive, not decisive.

**A4. Mediation.** Imai-Keele-Tingley mediation [5] (1,000 draws), in pressures per 100 rushes per +0.5 yd/s. Interior: the indirect effect through get-off is +0.29 [0.15, 0.45] (p = 0.001) of a total +1.46 [0.81, 2.13]; speed at 1 s, path directness, depth and width carry no detectable share. Edge: faster edge rushers run faster in-game (indirect effect through speed at 1 s +0.69 [0.32, 1.08]) but take less direct paths (path efficiency -0.41 [-0.86, -0.13]); the total, +0.79 [-0.40, 1.98], includes zero. This assumes no unmeasured factor drives both path and outcome.

**A5. Multiple testing.** Of 114 tests, 62 keep q < 0.05 after Benjamini-Hochberg correction [6] (q is the p-value adjusted for the number of tests). Every interior headline test (Table 1, top speed, stopwatch 40, POE) has q at or below 0.002 except the Beta-Binomial likelihood-ratio test (q = 0.007; its player bootstrap interval includes 1); no edge, OL or WR headline test has q below 0.2.

**A6. Season split.** Fit through 2024 and predict 2025: for 22 interior linemen with 75+ snaps, adding speed lifts the rank correlation from 0.67 to 0.72 (change -0.11 to 0.23); the log-loss gain's interval includes zero. The same draft classes appear on both sides of a season split, which is why Section 7 holds out whole classes instead.

## Appendix B: references

1. Kuzmits FE, Adams AJ. The NFL combine: does it predict performance in the National Football League? J Strength Cond Res. 2008;22(6):1721-1727. doi:10.1519/JSC.0b013e318185f09d
2. Cook J, Ryan GA, Snarr RL, Rossi S. The relationship between the NFL Scouting Combine and game performance over a 5-year period. J Strength Cond Res. 2020;34(9):2492-2499.
3. LaPlaca DA, McCullick BA. National Football League Scouting Combine tests correlated to National Football League player performance. J Strength Cond Res. 2020;34(5):1317-1329. doi:10.1519/JSC.0000000000003479
4. Vincent LM, Blissmer BJ, Hatfield DL. National Scouting Combine scores as performance predictors in the National Football League. J Strength Cond Res. 2019;33(1):104-111. doi:10.1519/JSC.0000000000002937
5. Imai K, Keele L, Tingley D. A general approach to causal mediation analysis. Psychol Methods. 2010;15(4):309-334.
6. Benjamini Y, Hochberg Y. Controlling the false discovery rate: a practical and powerful approach to multiple testing. J R Stat Soc B. 1995;57(1):289-300.
7. Heckman JJ. Sample selection bias as a specification error. Econometrica. 1979;47(1):153-161.
8. Liang KY, Zeger SL. Longitudinal data analysis using generalized linear models. Biometrika. 1986;73(1):13-22.
9. Savitzky A, Golay MJE. Smoothing and differentiation of data by simplified least squares procedures. Anal Chem. 1964;36(8):1627-1639.
10. Ke G, et al. LightGBM: a highly efficient gradient boosting decision tree. Advances in Neural Information Processing Systems 30. 2017.
11. Data notes on preseason games, ball frames and the 2025 export come from the competition data page and public BDB 2027 notebooks by D. Afshar ("Combine Tracking Audit") and Yumeko ("DB Drills Decoded"), Kaggle, October 2026.

References 1-4 are cited from their abstracts and library records, not full texts.
