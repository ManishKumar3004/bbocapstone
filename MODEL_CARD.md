# Model card: per-function Gaussian process Bayesian optimisation

Maintainer: Manish Kumar | Repository: https://github.com/ManishKumar3004/bbocapstone | Last updated: week 10 (4 December 2026)

This model card follows the "Model Cards for Model Reporting" framework (Mitchell et al., 2019), as used in Mini-lesson 21.2.

---

## 1. Overview

- **Name:** Per-function GP Bayesian optimisation with rule-based final rounds
- **Type:** Sequential Bayesian optimisation. A Gaussian process (GP) surrogate, cross-checked by other models, picks one query per function per week.
- **Version:** v10 (week 10 of 13). The approach changed every week; the history is in section 3.
- **Main components:**
  - Matern 5/2 GP with one length scale per input (scikit-learn);
  - noise-free GP for all functions except F2, which uses a noisy GP;
  - acquisition functions: expected improvement (EI), mean maximum;
  - curve fits through real readings along one input;
  - cross-check votes from four other models (second GP, local GP, SVR, local quadratic).

---

## 2. Intended use

**Suitable for**
- Maximising expensive black-box functions with very few evaluations (tens of points, 2-8 inputs).
- Situations where each decision must be explained and checked afterwards: every query is logged with its method and prediction.

**Use cases to avoid**
- High-dimensional problems (more than about 10 inputs) or problems with thousands of evaluations: the GP becomes slow and the hand-made rules do not scale.
- Very noisy functions where the goal is a single high reading: the method cannot tell a true peak from a lucky reading without repeated queries.
- Safety-critical settings (for example real drug dosing or chemical processes): there are no safety constraints, and a query can land in a very poor region.

---

## 3. Details: strategy across the ten rounds

| Weeks | What changed | Why |
| --- | --- | --- |
| 1 | GP with UCB, beta sweeps and trust regions | Baseline Bayesian optimisation |
| 2 | Output transforms and kernel chosen by leave-one-out validation; acquisition consensus (UCB, EI, PI, entropy search) | Week 1 queries far from data failed |
| 3 | Input-change check, adaptive trust regions, F1 source model, SVM/SVR cross-checks | F6 fell after moving an input the model wrongly called irrelevant |
| 4-5 | Neural networks (surrogate, backpropagation gradients, classifier), model scorecard, gradient tool with a trust gate | Needed per-input slopes and a record of which model was right |
| 6 | Explore-then-return round | Several functions had stalled; test whether higher peaks existed elsewhere |
| 7 | Hyperparameter tuning (input warping, linear + Matern kernel), track-record weights, two-hill test (found F3's second peak) | Exploration found nothing better; refocus on known peaks |
| 8 | Methods not covered in the course (LogEI, fully Bayesian GP, entropy search, slice fits), an LLM proposer experiment, six extra checks | Test whether newer methods or an LLM beat the GP |
| 9 | Tested the decision process: replay of past weeks, noise test, model adequacy (Bastos and O'Hagan), calibration; switched to a noise-free GP except F2 | Extra checks had overridden two good queries in week 8 |
| 10 | Scorecard of all 72 past queries; one rule per function | Use the evidence of what actually worked on each function |

**Week 10 rules by function**
- F1: tiny step on the spike.
- F2: point where a single noisy reading has the best chance of beating the best.
- F3: parabola through real x3 readings.
- F4: GP acquisition point.
- F5: repeat the winning x1 step.
- F6: parabola through real x4 readings.
- F7: GP expected improvement.
- F8: small single-input step.

**Exploration vs exploitation:** exploration was used in weeks 1-3 and 6. It produced only 3 new bests in 13 tries, so the final weeks only refine the known peaks.


### Methods not covered in the course

The course covered Gaussian processes and Bayesian optimisation, linear and logistic regression, SVMs, neural networks, hyperparameter tuning and LLMs. I also used the following methods, which were not covered in the course:

| Technique | Source | Week(s) | What it did here |
| --- | --- | --- | --- |
| Trust-region Bayesian optimisation | TuRBO (Eriksson et al., 2019) | 1-10 | Kept each query within a box around the best point, sized per function |
| Max-value Entropy Search | Wang and Jegelka (2017) | 2, 6 | Acquisition for functions where a second peak might exist |
| Output transforms (Yeo-Johnson) and acquisition ensemble | HEBO (Cowen-Rivers et al., 2022) | 2, 7 | Chose output transforms by validation; compared EI, PI and UCB together |
| Dimension-scaled length scales | Hvarfner et al. (2024) | 2 | Stopped the GP being overconfident in 6-8 dimensions (F7, F8) |
| Physical source model | Own model, based on the F1 brief | 3 | Modelled F1 as a contamination source instead of a smooth surface |
| Deep ensembles and backpropagation input gradients | Lakshminarayanan et al. (2017) | 4-7 | Five networks gave per-input slopes; used only when the networks validated well |
| Input warping and linear + Matern kernel | Snoek et al. (2014); HEBO | 7 | Kept where leave-one-out accuracy improved (F3, F5, F7) |
| SVR mean with GP uncertainty | Own hybrid | 7 | Replaced the GP on F6 when SVR ranked points better |
| Thompson sampling across several kernels | Standard BO method | 7 | Picks for F4 and F8 that were robust to the kernel choice |
| Two-hill tests (valley, mountain-pass, local-maxima, one-peak residual) | Own tests | 7-8 | Identified F3 as the function with two optima |
| LogEI | Ament et al. (2023) | 8 | Numerically stable expected improvement when gains are tiny |
| Fully Bayesian GP (MCMC over hyperparameters) | BoTorch | 8 | Second opinion that accounts for uncertainty in the GP settings |
| Joint Entropy Search | Hvarfner et al. (2022) | 8 | Information-based acquisition, compared with EI |
| Noisy expected improvement | Letham et al. (2019) | 8 | Handled F2's noise: compares against the true level, not a lucky reading |
| Chance that one noisy reading beats the best | Probability of improvement with noise included | 10 | Chose F2's week 10 point (x1 = 0.72) across the whole x1 range |
| Conformal calibration of GP uncertainty | Stanton et al. (2023) | 8-10 | Widened or narrowed ranges so stated chances match outcomes |
| LLM as a query proposer | Groq, openai/gpt-oss-120b | 8 | 62 calls testing prompt styles and decoding settings; no proposal beat the method picks |
| Slice fits, full quadratic with cross terms, gradient from real points | Response-surface methods | 8-10 | Model-free checks along single inputs; source of the F3 and F6 parabola picks |
| Back-tests and stability checks (head-to-head with joint GP samples, drop-one, bootstrap) | Own checks | 8 | Tested whether a pick held up when the data changed slightly |
| Model adequacy diagnostics (standardised leave-one-out errors) | Bastos and O'Hagan (2009) | 9-10 | PASS/FAIL test of whether to trust the GP near each peak |
| Near-peak ranking accuracy, replay of past weeks, learning curves, headroom curves | Own evaluation | 9 | Chose the noise-free GP; showed where more data still helped |
| Method scorecard and function profiles | Own evaluation | 10 | Set one rule per function for the last four weeks |

---

## 4. Performance (weeks 1-9; week 10 pending)

| Function | Best of starting data | Best found | Week of current best | Weeks that beat the previous best (out of 9) |
| --- | --- | --- | --- | --- |
| F1 | 7.7e-16 | 0.102236 | 8 | 3 |
| F2 | 0.611 | 0.723995 | 2 | 1 |
| F3 | -0.0348 | -0.015251 | 9 | 4 |
| F4 | -4.026 | 0.561963 | 9 | 4 |
| F5 | 1088.9 | 4717.918 | 9 | 8 |
| F6 | -0.714 | -0.235693 | 8 | 4 |
| F7 | 1.365 | 2.745846 | 9 | 6 |
| F8 | 9.598 | 9.977283 | 9 | 6 |

**Metrics used**
- **Improvement rate.** 36 of 72 weekly queries (50%) gave a higher value than the best found before that week.
- **Method success rate.** By method: GP acquisition 18 of 29 (62%), single-input steps 7 of 14, curve fits 4 of 8, gradient steps 2 of 4, exploration 3 of 13 (23%).
- **Prediction error.** Actual minus predicted, per week. In week 9, 7 of 8 results fell inside the predicted range; the miss was F6, over-predicted by 0.16.
- **Calibration.** How often stated chances came true: outcomes given a 95% range fell inside it only 82% of the time, so stated chances are discounted.
- **Near-peak ranking accuracy.** Share of nearby point pairs the model orders correctly: noise-free GP 0.87 across all functions, against 0.80 for the noisy GP.

**Two optima:** F3. One peak is near (0.398, 0.531, 0.374), best -0.0153; the second is at (0.600, 0.725, 0.066), -0.0364. Real readings between them are lower (-0.09 to -0.13).

---

## 5. Assumptions and limitations

**Assumptions**
- The functions are smooth (Matern kernel) and noise-free, except F2.
- The best values lie near the current best points (F3 has a second, lower peak).
- GP length scales correctly show which inputs matter. This is the riskiest assumption: in week 2 an input judged irrelevant on F6 caused a fall from -0.556 to -0.906.

**Constraints**
- One query per function per week, 13 rounds in total.
- 19-49 points in 2-8 dimensions.
- Laptop computation only (scikit-learn; analysis takes about one minute).

**Failure modes seen**
- Large steps or exploration far from data, e.g. F5 week 6: predicted 7,731, actual 9.8.
- Overconfident uncertainty on F3 and F6: ranges had to be widened about 5 times.
- Systematic over-prediction: F2 in 89% of weeks, F6 in 67%.
- Extra checks overriding good picks (F3 and F4 in week 8).
- Noise mistaken for progress (F2's 0.724).

**Strength:** every decision rests on evidence that is recorded, and the strategy adapts per function when that evidence changes.

**Limitation:** the evidence per function is thin. "3 of 4 wins" rests on four decisions, so the rules are specific to these functions and this sampling path.

---

## 6. Ethical considerations

- **Transparency and reproducibility.** Every query is stored with its method, the predictions of five models and the actual result. The code uses fixed random seeds and prints package versions, so another person can rerun each week and get the same candidates. Decisions that were judgement calls rather than rules are recorded with the options considered, because the code alone would not reproduce them.
- **Honest reporting.** Results are reported as found, including failures and lucky readings (F2). The final report states the best value found for each function, with a note where noise may have inflated it.
- **Real-world adaptation.** If these functions stood for real experiments (drug combinations, chemical yield, recipes), the method would need safety limits on inputs, repeated measurements for noisy outputs, and human review before each experiment. Recording the reasoning, as here, is what makes that review possible.
- **Data and privacy.** No personal data is involved. An LLM was tested in week 8 via an external API; the key was typed in at run time and never stored in code, files or this repository.

---

## Is this level of detail enough?

For this project, yes. The card covers what a reviewer needs to understand, check and reproduce the approach: what it is, when to use it, how it evolved, how well it worked, and where it fails. More detail (every test from every week) is kept in the weekly files under `results/`, which this card links to. Adding it here would make the card harder to read without making decisions easier to check.
