# The Calibration Cost of Finding All Outliers with False Discovery Control

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-calibration-cost-of-finding-all-outliers-with-false-discovery-control.html) | [DOI](https://doi.org/10.5281/zenodo.25691432)

How many known null observations are needed to detect every outlier while controlling the false discovery rate?

Even if all outliers score above every null observation, uncertainty about the null distribution limits power. For any interval of possible signal counts we derive the exact minimax recovery probability under separation, allowing randomized procedures that use numerical scores. The optimal rule thresholds and caps the number of discoveries and can abstain. For k growing but sparse outliers among m tests, targeting exactly k instead of all counts at least k reduces the asymptotic full-power calibration cost from m/(αk) to m/(eαk) in successive limits as the error level α decreases. Extensions address overlapping scores and contaminated reference data.

Keywords: false discovery rate, conformal testing, outlier detection, calibration sample size, multiple testing
