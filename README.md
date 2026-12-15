# Functional Additive Expected Shortfall Models

**FESR** is an R package for estimating a conditional quantile and the mean response in the lower tail of a distribution. For example, given a wheat spectrum, the model estimates both the 10th percentile of protein content and the average protein content below that threshold.

The model represents each curve by its functional principal component (FPC) scores and fits a separate cubic spline to each retained score. The package implements two-step and joint estimation.

[Download FESR 1.0.0](./FESR_1.0.0.tar.gz) · [Read the reference manual](./FESR_Manual.pdf)

## Installation

Use R 4.1.0 or later with `quantreg` (≥ 5.98) and `esreg` (≥ 0.6.2). Download the source archive above and open R in the folder containing it.

```r
install.packages(c("quantreg", "esreg"))
install.packages("FESR_1.0.0.tar.gz", repos = NULL, type = "source")
library(FESR)
```

## Quick start with wheat spectra

Fit the two-step estimator on 67 wheat samples and predict the remaining 33. Each row of `X` contains one spectrum measured at 701 grid points. The split index fixes the training and test sets.

```r
library(FESR)

d <- fesr_data("wheat")
idx <- fesr_split("wheat", split = 1L)

fit <- fesr_fit(
  d$X[idx$train, , drop = FALSE], d$y[idx$train], d$grid,
  tau = 0.1, selection = "cpv", method = "two_step"
)
pred <- predict(fit, newdata = d$X[idx$test, , drop = FALSE])
head(data.frame(observed = d$y[idx$test], pred))
```

The columns `quantile` and `es` give predictions on the original response scale. For new curves, keep the same grid and column order used for training. The prediction method applies the transformations learned from the training sample.

## Compare the two estimators

Use the same held-out observations for both methods. The metrics table also includes an intercept-only benchmark that ignores the curves.

```r
result <- fesr_application("wheat", split = 1L, tau = 0.1,
                           selection = "cpv", method = "both")
result$metrics[, c("method", "MQEP", "FZ")]
```

MQEP summarizes prediction error relative to the observed responses. The Fissler–Ziegel (FZ) score evaluates the quantile and expected shortfall together. Lower values are preferable within each metric for the same data and tail level. One split illustrates the workflow. The paper averages over 400 paired splits.

| Dataset   | Functional predictor                         | Response            | Training / test |
| --------- | -------------------------------------------- | ------------------- | --------------- |
| `"wheat"` | Near-infrared spectrum                       | Protein content     | 67 / 33         |
| `"air"`   | Hourly CO measurements in Changping, Beijing | Same-day mean PM2.5 | 1,000 / 450     |

Use `"air"` in place of `"wheat"` in `fesr_application()` for the air-quality analysis. The air data come from the [UCI Beijing Multi-Site Air Quality dataset](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data). Eight days with no CO observations are imputed using training data during fitting.

## Run one simulation

This example compares the estimators under homoscedastic Gaussian errors. The integrated squared error (ISE) measures recovery of the known ES component functions.

```r
sim <- fesr_replicate(n = 500L, tau = 0.1, hetero = 0L,
                      noise = "normal", replication = 1L,
                      selection = "cpv", df = 4L)
sim$summary[, c("method", "seed", "K", "es_ise")]
```

Use `noise = "t3"` for heavy-tailed errors or `hetero = 1L` for varying error scale. Set `selection = "cv"` for five-fold cross-validation or `"cpv"` for cumulative proportion of variance.

The paper reports mean ISE over 1,000 replications per setting. The single-replication function uses the primary seed. The historical batch retry procedure is separate from this package.

## Function guide

| Task | Functions |
| --- | --- |
| Fit a model and inspect its coefficients | `fesr_fit()`, `coef()` |
| Predict responses or extract component contributions | `predict()` |
| Compute scores and fit a benchmark | `fesr_score()`, `fesr_baseline()` |
| Load data and reproduce a paired split | `fesr_data()`, `fesr_split()`, `fesr_application()` |
| Generate curves and evaluate recovery | `fesr_simulate()`, `fesr_ise()`, `fesr_replicate()` |


## Use and redistribution

Version 1.0.0 is a research replication build. Its bundled `LICENSE` grants no new public redistribution rights. See `inst/extdata/README.txt` in the source archive for data provenance and consult the original providers' terms before redistributing data.
