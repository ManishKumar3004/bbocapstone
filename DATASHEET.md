# Datasheet: BBO capstone query history and function evaluations

Maintainer: Manish Kumar | Repository: https://github.com/ManishKumar3004/bbocapstone | Last updated: week 10 (4 December 2026)

This datasheet follows the "Datasheets for Datasets" framework (Gebru et al., 2021), as used in Mini-lesson 21.1.

---

## 1. Motivation

**Why was the data set created?**
It records every input I submitted and every output I received in the Imperial College BBO (black-box optimisation) capstone. The organisers provide eight unknown functions. Each week I may query each function once, and the goal is to find each function's maximum.

**What task does it support?**
- Fitting surrogate models (Gaussian processes, SVR, neural networks) that choose the next query.
- Checking my own decisions: every query is stored with its method and its predicted value, so predictions can be compared with actual results.
- Answering the two project questions: reaching each function's maximum, and identifying the function with two optima (F3).

---

## 2. Composition

**What does it contain?** One record per evaluation: the input vector (inputs between 0 and 0.999999, six decimals) and the output value returned by the portal.

| Function | Inputs | Starting points | Weekly queries (weeks 1-9) | Total points | Context from the course brief |
| --- | --- | --- | --- | --- | --- |
| F1 | 2 | 10 | 9 | 19 | Detecting contamination sources (e.g. a radiation field); only readings close to a source are non-zero |
| F2 | 2 | 10 | 9 | 19 | Log-likelihood score of a mystery ML model; outputs are noisy and there are many local optima |
| F3 | 3 | 15 | 9 | 24 | Drug discovery: amounts of three compounds; output is the negative of adverse reactions |
| F4 | 4 | 30 | 9 | 39 | Product placement across warehouses: an ML model with four hyperparameters approximates an expensive calculation; output is the difference from that baseline; dynamic, with many local optima |
| F5 | 4 | 20 | 9 | 29 | Yield of a chemical process; typically unimodal (a single peak) |
| F6 | 5 | 20 | 9 | 29 | Cake recipe with five ingredients (e.g. flour, sugar, eggs, butter, milk); output is the negative of a combined penalty score |
| F7 | 6 | 30 | 9 | 39 | Tuning six hyperparameters of an ML model; output is a performance score |
| F8 | 8 | 40 | 9 | 49 | Tuning eight hyperparameters of an ML model; complex, so strong local maxima are a practical target |

Week 10 queries were submitted on 4 December 2026; their results will be added when they arrive. The project runs for 13 weekly rounds in total.

**Format and files**
- `data/f{1..8}_X.npy`: inputs, NumPy array of shape (points, inputs).
- `data/f{1..8}_Y.npy`: outputs, NumPy array of shape (points,).
- `results/results_log.csv`: one row per weekly query with columns `week, function, query, mode, predicted, y` (method used, prediction made before submitting, actual result).
- `results/predictions_weekN.csv`: every model's prediction for that week's queries (15 columns: chosen GP mean and range, a second GP, SVR, neural network, SVM classifier side).
- `results/weekN_*.txt`: the analysis output that each week's decisions were based on.

**Are there gaps?** Yes, and they matter:
- **Concentrated sampling.** 32 of the 40 queries since week 5 were within 0.07 of the current best point. Models are reliable near the peaks but know little elsewhere.
- **Inputs barely varied.** Inputs the models judged unimportant (F6 x2 and x5, F8 x5) have hardly been changed, so their effect is assumed, not measured.
- **Edges.** F5's best point has x2-x4 at the upper limit (0.999999), so the region beyond cannot be tested.
- **Noise.** F2 readings near the same point vary by about +/-0.09, so a single F2 value is not a reliable measure of the true function.
- **Very low outputs.** F1 outputs are close to zero almost everywhere (as small as 1e-124), so most F1 points carry little information.

---

## 3. Collection process

**How were the queries generated?** The starting points came from the course. Each weekly query was chosen by me with Python models fitted to all data received so far, then submitted on the capstone portal in the format `x1-x2-...-xn`.

**Strategy over time (one query per function per week):**
- Weeks 1-3: Gaussian process (GP) acquisition functions (UCB, EI, PI, entropy search) inside trust regions, plus deliberate exploration.
- Weeks 4-7: added neural network gradients, SVM/SVR cross-checks, a scorecard of model accuracy, and one exploration round (week 6).
- Weeks 8-9: tested the decision process itself (back-tests, noise tests, model adequacy, calibration) and switched to a noise-free GP for all functions except F2.
- Week 10: one rule per function, chosen from a scorecard of which methods had produced new bests.

**Time frame:** October to December 2026, one round per week (week 10 submitted 4 December 2026).

**Who collected it?** Manish Kumar. The portal (the black box) produced every output; no output was edited or estimated.

---

## 4. Preprocessing and uses

**Transformations**
- Raw data is stored unchanged.
- For modelling only: F5 and F7 outputs are log-transformed, because they span a wide range; all other outputs are used as returned.
- Inputs are used as given, already scaled between 0 and 1.
- No points were removed, including the poor results from exploration weeks, because they show where the functions are low.

**Intended uses**
- Reproducing my weekly decisions and checking them against outcomes.
- Studying Bayesian optimisation with very small budgets (19-49 points in 2-8 dimensions).
- Teaching: an example of a sampling path with its successes, failures and biases recorded.

**Inappropriate uses**
- Estimating the true shape of any function away from the sampled region: the sampling is biased towards the best points.
- Treating F2's best value (0.724) as its true maximum: it was most likely a lucky noisy reading.
- Drawing general conclusions about which optimisation method is best: the evidence comes from one path through eight specific functions.

---

## 5. Distribution and maintenance

**Where is it available?** In this public repository: https://github.com/ManishKumar3004/bbocapstone

**Terms of use:** Shared for educational purposes as part of the Imperial College capstone. The function definitions belong to the course and are not included; only the inputs I submitted and the outputs returned are shared.

**Who maintains it?** Manish Kumar. The data is updated each week until the project ends (week 13), when it will be frozen. Errors or questions can be raised as GitHub issues.
