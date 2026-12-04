# BBO Capstone: Black-Box Optimisation of Eight Unknown Functions

Capstone project for the Imperial College AI and machine learning course.

## The challenge
Eight unknown functions (F1-F8, with 2 to 8 inputs) must each be maximised. The formulas are hidden: the only information is the output returned for each input submitted. Each week allows **one query per function**, over 13 rounds. The project also asks which function has two optima.

## Approach
Bayesian optimisation, run separately for each function:
- A **Gaussian process** surrogate (Matern 5/2, one length scale per input) predicts each function and how uncertain it is; F2 uses a noisy GP because its outputs are noisy.
- **Acquisition functions** (expected improvement, mean maximum) choose the next query, kept close to the best point found so far.
- **Cross-checks** from other models (second GP, local GP, SVR, local quadratic) vote on every candidate.
- From week 10, each function follows **one rule** chosen from a scorecard of which methods actually produced improvements on it.

Full details, including the methods used that were not covered in the course, are in the [model card](MODEL_CARD.md).

## Results so far (after week 9)
| Function | Best value found | Week |
| --- | --- | --- |
| F1 | 0.102236 | 8 |
| F2 | 0.723995 (likely a lucky noisy reading) | 2 |
| F3 | -0.015251 | 9 |
| F4 | 0.561963 | 9 |
| F5 | 4717.918 | 9 |
| F6 | -0.235693 | 8 |
| F7 | 2.745846 | 9 |
| F8 | 9.977283 | 9 |

36 of 72 weekly queries improved on the previous best. **F3 is the function with two optima.**

## Documentation
- [Datasheet](DATASHEET.md): what the data set contains, how it was collected, its gaps and intended uses
- [Model card](MODEL_CARD.md): the optimisation approach, how it evolved over ten rounds, performance, assumptions and limitations

## Author
Manish Kumar
