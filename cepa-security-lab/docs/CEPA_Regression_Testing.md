
# CEPA Regression Testing

## 1. Purpose

CEPA Regression Testing is an experimental quality-control process designed to identify unintended changes in the behaviour of Contextual Event Pattern Analysis (CEPA Logic).

Its primary objective is to determine whether modifications to CEPA rules, scoring mechanisms, thresholds, or contextual interpretation introduce regressions in previously evaluated security event histories.

The process supports systematic testing, comparison, and traceability throughout the ongoing development of CEPA Security Lab.

## 2. Original Reference Dataset

The initial regression reference consists of 1,000 synthetically generated cybersecurity event histories used in the first CEPA evaluation.

The original evaluation results are preserved as a reference point for subsequent comparisons.

The reference dataset should remain unchanged during regression testing.

Each history should retain its original identifier and reference classification.

Where available, the original audit record should also preserve:

- Reference classification.
- Original CEPA decision.
- Original decision score.
- Activated rules.
- Individual rule contributions.
- Original baseline decision.

The original results must not be silently overwritten by subsequent evaluations.

## 3. When Regression Tests Should Be Performed

Regression testing should be performed after significant changes to:

- CEPA decision rules.
- Contextual event interpretation.
- Scoring and weighting mechanisms.
- OBSERVE and ALERT thresholds.
- Event classification logic.
- Rule activation conditions.
- Decision aggregation mechanisms.
- Relevant data-processing components.

It should also be performed before accepting a new experimental version as a replacement for the previous reference implementation.

## 4. Decision Consistency Verification

Each history should be evaluated against its original audit record.

The comparison should identify:

- Unchanged decisions.
- Changed NORMAL decisions.
- Changed OBSERVE decisions.
- Changed ALERT decisions.
- New alerts.
- Alerts that are no longer generated.

Decision changes should be recorded individually.

A changed decision is not automatically an error. It requires examination to determine whether the change is intended and supported by the research objectives.

## 5. Score and Rule Regression

The regression process should compare the current analysis with the original recorded analysis.

The comparison includes:

**Decision scores**
- Original score.
- Current score.
- Score difference.

**Threshold behaviour**
- OBSERVE threshold.
- ALERT threshold.
- Whether either threshold has been crossed.

**Rule activation**
- Rules previously activated.
- Rules currently activated.
- Newly activated rules.
- Rules no longer activated.
- Changes in individual rule contributions.

This makes it possible to identify not only changes in the final classification, but also changes in the reasoning path that produced it.

## 6. Classification Performance Comparison

The regression report should compare the main evaluation metrics.

| Metric | Original CEPA |
|---|---:|
| Decision accuracy | 74.7% |
| Threat detection precision | 70.7% |
| Threat detection recall | 84.4% |
| F1 score | 76.9% |
| False alerts | 175 |
| Missed threats | 78 |

The new evaluation should report the same metrics using the same classification definitions.

The report should calculate differences between the original and current results.

Particular attention should be given to:

- Increases in false alerts.
- Increases in missed threats.
- Changes in threat detection recall.
- Changes in decision accuracy.
- Changes in precision and F1 score.

## 7. Individual Case Examination

Aggregate metrics alone are insufficient to understand regression behaviour.

Every significant difference should be traceable to an individual experimental history.

For each changed case, the examination should include:

1. Original event history.
2. Reference classification.
3. Original CEPA decision.
4. Current CEPA decision.
5. Original and current scores.
6. Activated rules before and after the change.
7. Explanation of the observed difference.
8. Assessment of whether the change is expected or unexpected.

This approach helps identify the specific conditions responsible for changes in system behaviour.

## 8. Regression Classification

Detected differences should be classified into the following categories:

**A. Expected improvement**

A change that corrects a previously identified weakness without introducing unacceptable new errors.

**B. Unintended regression**

A change that introduces new errors or worsens previously correct behaviour.

**C. Behavioural change requiring investigation**

A change in decision, score, or rule activation that cannot yet be classified as an improvement or regression.

**D. Reproducibility discrepancy**

A difference between the current analysis and the original recorded result that cannot be explained by the documented software or configuration changes.

## 9. Regression Report

Each regression run should produce a separate report containing:

- Test date and time.
- CEPA software version or revision identifier.
- Dataset identifier.
- Configuration and threshold information.
- Number of histories evaluated.
- Number of unchanged decisions.
- Number of changed decisions.
- Original and current evaluation metrics.
- New false positives and false negatives.
- Rule activation differences.
- Individual cases requiring investigation.
- Final assessment.

Previous reports should remain available for historical comparison.

## 10. Preventing Evaluation Bias

The original 1,000-history dataset is a regression reference, not an unlimited optimisation target.

Repeatedly modifying CEPA to improve results on the same histories can lead to overfitting.

For this reason:

- Original reference results should remain immutable.
- Changes should be documented.
- Improvements should be evaluated against additional histories.
- A separate holdout dataset should be preserved for independent evaluation.
- Results from regression testing should be distinguished from results on previously unseen data.

A better result on the original dataset does not automatically demonstrate improved generalisation.

## 11. Research Continuity

Regression testing is intended to remain an ongoing part of CEPA Security Lab.

Each significant development stage should be accompanied by a comparison with previous experimental results.

The objective is to establish a traceable development history showing how CEPA behaviour changes over time, which problems have been corrected, and whether those corrections introduce new weaknesses.

## 12. Conclusion

CEPA Regression Testing provides a structured approach to examining the stability and evolution of contextual event analysis.

By preserving original results, comparing individual decisions, examining rule activation, and evaluating classification performance, the process supports more transparent and controlled development of CEPA Logic.

The objective is not simply to improve evaluation scores, but to ensure that changes are understood, documented, and independently examined.

---

**Project:** CEPA Security Lab  
**Research framework:** Contextual Event Pattern Analysis (CEPA Logic)  
**Research environment:** AdBuster Research Labs, Dublin  
**Author:** D.P-G.  
**Status:** Experimental Research and Ongoing Development  
**Year:** 2026
