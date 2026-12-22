
# CEPA Experimental Results

## 1. Overview

This document presents the initial experimental evaluation of Contextual Event Pattern Analysis (CEPA Logic) within CEPA Security Lab.

The experiment examines CEPA's ability to analyse contextual cybersecurity event histories and distinguish between normal and potentially threatening activity.

The evaluation uses 1,000 synthetically generated cybersecurity histories.

Both CEPA and the baseline method were evaluated using the same dataset.

The results represent an initial controlled experiment and are not a claim of validated performance in real-world cybersecurity environments.

## 2. Experimental Dataset

| Parameter | Value |
|---|---:|
| Total histories | 1,000 |
| Correctly labelled threat histories | 500 |
| Correctly labelled normal histories | 500 |
| Evaluation type | Synthetic experimental dataset |
| Comparison | CEPA vs Baseline |

The dataset provides a common reference for comparing the two decision-making approaches.

## 3. CEPA Results

The initial CEPA evaluation produced the following results:

| Metric | Result |
|---|---:|
| Decision accuracy | 74.7% |
| Threat detection precision | 70.7% |
| Threat detection recall | 84.4% |
| F1 score | 76.9% |
| Correctly identified threats (TP) | 422 |
| False alerts (FP) | 175 |
| Missed threats (FN) | 78 |
| Correctly identified normal histories (TN) | 325 |

### CEPA Confusion Matrix

| CEPA | Actual Threat | Actual Normal |
|---|---:|---:|
| ALERT | 422 | 175 |
| No ALERT | 78 | 325 |

The results indicate that CEPA identified 422 of the 500 histories labelled as threats while producing 175 false alerts.

## 4. Baseline Results

The baseline method produced the following results:

| Metric | Result |
|---|---:|
| Decision accuracy | 57.9% |
| Threat detection recall | 84.0% |
| Correctly identified threats (TP) | 420 |
| False alerts (FP) | 341 |
| Missed threats (FN) | 80 |
| Correctly identified normal histories (TN) | 159 |

### Baseline Confusion Matrix

| Baseline | Actual Threat | Actual Normal |
|---|---:|---:|
| ALERT | 420 | 341 |
| No ALERT | 80 | 159 |

The baseline method identified a similar number of threat histories but generated substantially more false alerts.

## 5. Comparative Evaluation

| Metric | CEPA | Baseline |
|---|---:|---:|
| Decision accuracy | 74.7% | 57.9% |
| Threat detection precision | 70.7% | 55.2% |
| Threat detection recall | 84.4% | 84.0% |
| F1 score | 76.9% | 66.6% |
| False alerts | 175 | 341 |
| Missed threats | 78 | 80 |

### Key Observations

**1. Reduced false alerts**

CEPA produced 175 false alerts compared with 341 for the baseline method.

This represents an approximately 48.7% reduction in false alerts.

**2. Similar threat detection recall**

CEPA achieved 84.4% recall, compared with 84.0% for the baseline.

The difference is 0.4 percentage points.

**3. Improved decision accuracy**

CEPA achieved 74.7% decision accuracy, compared with 57.9% for the baseline.

This represents an increase of 16.8 percentage points.

**4. Improved precision**

CEPA achieved 70.7% precision, compared with approximately 55.2% for the baseline.

This indicates a higher proportion of correct threat classifications among generated alerts.

## 6. Interpretation

The initial results suggest that contextual event analysis may help reduce unnecessary security alerts while maintaining a similar level of threat detection recall.

An important observation is that CEPA identified two more threat histories than the baseline while generating 166 fewer false alerts.

This is the principal experimental difference observed in the initial comparison.

However, these results should be interpreted within the limits of the synthetic dataset and its classification labels.

## 7. Transparency and Experimental Examination

CEPA Security Lab provides an interactive demonstration designed to allow examination of the experimental histories.

The research environment supports exploration of:

- All 1,000 experimental histories.
- Reference classifications.
- Baseline decisions.
- CEPA decisions.
- Decision scores and configured thresholds.
- Activated contextual rules, where recorded.
- Differences between reference labels and system decisions.

The associated audit and verification process provides an additional mechanism for examining whether current CEPA analysis reproduces previously recorded decisions and scores.

## 8. Experimental Limitations

The initial evaluation has several limitations:

- The dataset consists of synthetically generated histories.
- Reference classifications originate from the dataset generator.
- Synthetic scenarios cannot represent the full complexity of real-world cybersecurity environments.
- Results do not establish resistance to unknown or previously unseen attack techniques.
- Further independent testing is necessary to evaluate generalisation.
- Reproducing an original decision does not independently prove that the decision is correct.

The results should therefore be considered preliminary experimental evidence.

## 9. Future Research

Further research will focus on:

1. Repeating the audit after significant changes to CEPA Logic.
2. Examining individual false-positive and false-negative histories.
3. Evaluating new histories not used during initial development.
4. Testing ambiguous and overlapping event patterns.
5. Examining decision stability and rule activation.
6. Comparing future experimental results with the original reference dataset.

The original 1,000-history evaluation will be preserved as a regression reference.

## 10. Conclusion

The initial CEPA Security Lab experiment demonstrates a measurable difference between contextual event analysis and the baseline method within the evaluated synthetic dataset.

CEPA achieved higher decision accuracy and precision, while maintaining a similar threat detection recall and reducing false alerts by approximately 48.7%.

These findings provide a basis for further investigation of contextual event analysis in cybersecurity.

They do not yet establish operational effectiveness, but offer a transparent starting point for continued experimental research.

---

**Project:** CEPA Security Lab  
**Research framework:** Contextual Event Pattern Analysis (CEPA Logic)  
**Research environment:** AdBuster Research Labs, Dublin  
**Author:** D.P-G.  
**Status:** Experimental Research and Ongoing Evaluation  
**Year:** 2026
