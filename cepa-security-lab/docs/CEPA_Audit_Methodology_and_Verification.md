# CEPA Audit Methodology and Verification

## 1. Purpose

The CEPA Audit and Verification process is an experimental research mechanism designed to examine the consistency, reproducibility, and decision-making behaviour of Contextual Event Pattern Analysis (CEPA).

Its purpose is to verify not only the final classification, but also the internal decision evidence recorded during the analysis.

The audit provides a structured way to examine how CEPA evaluates security-related event histories and how its decisions compare with a reference dataset and a baseline method.

## 2. Experimental Dataset

The initial evaluation uses 1,000 synthetically generated cybersecurity event histories.

Both the baseline method and CEPA are evaluated against the same dataset to ensure a consistent comparison.

Each history has a reference classification generated as part of the experimental dataset.

These reference labels provide the basis for measuring classification performance. They should not be interpreted as independently verified real-world security outcomes.

## 3. Decision Verification

The audit examines three decision levels:

- NORMAL
- OBSERVE
- ALERT

It verifies whether the current CEPA analysis reproduces the decision recorded in the original audit.

OBSERVE is treated as a non-ALERT outcome when calculating binary threat-detection metrics, while remaining a separate decision category during detailed analysis.

The audit also compares CEPA decisions with the reference labels assigned to each experimental history.

## 4. Score and Rule Verification

The audit checks the recorded decision score and the rules activated during analysis.

The verification includes:

- Final decision score.
- Configured OBSERVE and ALERT thresholds.
- Activated decision rules.
- Points assigned by individual rules.
- Consistency between the current analysis and the original audit record.

For example, a history with a score of 1 point remains below the OBSERVE threshold of 2 and the ALERT threshold of 4.

A matching score confirms reproducibility against the recorded audit. It does not independently establish that the underlying decision is correct.

## 5. Baseline Comparison

CEPA results are compared with the baseline method using the same experimental histories.

The initial evaluation recorded:

| Metric | CEPA | Baseline |
|---|---:|---:|
| Decision accuracy | 74.7% | 57.9% |
| Threat detection recall | 84.4% | 84.0% |
| Correctly identified threats | 422 | 420 |
| False alerts | 175 | 341 |
| Missed threats | 78 | 80 |

The initial results indicate a 48.7% reduction in false alerts compared with the baseline.

These figures describe the evaluated synthetic dataset and should not be interpreted as established performance in operational cybersecurity environments.

## 6. False Positives and False Negatives

The audit examines classification errors in detail.

**False Positive (FP):** A normal history classified as ALERT.

**False Negative (FN):** A threat history classified as a non-ALERT outcome.

The purpose is to identify cases where CEPA generates unnecessary alerts or fails to identify histories labelled as threats.

OBSERVE decisions are also retained for detailed examination, even when counted as non-ALERT in binary evaluation.

## 7. Regression Testing

The original audit results serve as a reference point for subsequent evaluations.

After changes to CEPA rules, scoring logic, thresholds, or other decision components, the audit can be repeated to identify:

- Changes in final decisions.
- Changes in decision scores.
- Differences in activated rules.
- Newly introduced false positives.
- Newly introduced false negatives.
- Improvements or regressions across previously evaluated histories.

The original reference results should remain preserved.

A change that improves performance on the original dataset must not automatically be considered a general improvement.

## 8. Reproducibility and Audit Traceability

The verification process compares current analysis results with previously recorded audit information.

Depending on the available recorded data, this may include:

- Original reference classification.
- Original CEPA decision.
- Original decision score.
- Activated rules.
- Individual rule contributions.

Matching results indicate consistency with the stored reference record.

Any differences should be documented and investigated rather than silently overwritten.

## 9. Independent Evaluation

The initial 1,000-history dataset provides a controlled experimental reference.

Further evaluation should include additional histories that were not used during initial development or rule adjustment.

A separate test dataset is important for examining whether observed improvements generalise beyond the original experimental cases.

Independent examination should also consider different event combinations, ambiguous histories, and scenarios designed to expose weaknesses in contextual interpretation.

## 10. Research Limitations

The initial evaluation is based on synthetically generated cybersecurity histories.

Consequently:

- Synthetic labels are not equivalent to independently confirmed threat intelligence.
- Results do not establish effectiveness against real-world attacks.
- Reproducibility does not guarantee classification correctness.
- Performance on the original dataset does not establish generalisation.
- Further testing is required before drawing conclusions about operational deployment.

## 11. Research Direction

The CEPA Audit and Verification process is intended to remain an ongoing part of CEPA Security Lab research.

Its role is to support transparent experimentation, decision traceability, regression detection, and systematic evaluation of future changes to CEPA Logic.

The objective is not simply to obtain higher evaluation scores, but to understand why decisions are made, identify where they fail, and establish whether improvements remain consistent across different experimental conditions.

---

**Project:** CEPA Security Lab  
**Research framework:** Contextual Event Pattern Analysis (CEPA Logic)  
**Project:** AdBuster Research Labs, Dublin  
**Author:** D.P-G.  
**Status:** Experimental Research and Ongoing Evaluation  
**Year:** 2026
