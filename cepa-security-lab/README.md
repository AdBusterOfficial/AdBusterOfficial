# CEPA Security Lab

![CEPA Security Lab](Cepa_Security_Lab.png)

**CEPA Security Lab** is the first public research release exploring the application of **Contextual Event Pattern Analysis (CEPA)** to cybersecurity event analysis.

This experimental research prototype demonstrates how contextual analysis can be used to examine sequences of events, identify behavioural patterns and support security-related decisions.

## Interactive Demonstration

[**Open CEPA Security Lab – Interactive Demo (EN / PL)**](https://adbusterofficial.github.io/AdBusterOfficial/cepa-security-lab/CEPA_Security_Lab_Research_Prototype_PL_EN.html)

The demonstration supports English and Polish, with English selected by default.

## First Experimental Evaluation

The initial evaluation contains **1,000 test histories** and compares CEPA contextual rules with a baseline single-signal method.

| Metric | Baseline | CEPA |
|---|---:|---:|
| Decision accuracy | 57.9% | **74.7%** |
| Precision | 55.2% | **70.7%** |
| Recall (threat detection) | 84.0% | **84.4%** |
| F1 score | 66.6% | **76.9%** |
| Correctly identified threats | 420 | **422** |
| False alerts | 341 | **175** |
| Missed threats | 80 | **78** |

The initial results show that CEPA achieved nearly the same threat detection rate as the baseline while reducing false alerts by approximately **48.7%**.

Decision accuracy increased from 57.9% to 74.7%, indicating improved overall classification performance within the tested dataset.

### CEPA Decision Distribution

Across the 1,000 histories, CEPA produced:

- **597 ALERT** decisions
- **288 OBSERVE** decisions
- **115 NORMAL** decisions

Only ALERT is counted as a positive threat detection in the binary evaluation matrix. OBSERVE remains a separate decision and is not counted as an alert.

### Audit Replay Agreement

**1,000 / 1,000 histories (100%)**

The replayed CEPA results agreed with their recorded rule traces across all 1,000 test histories.

This measures consistency between the decisions and their recorded rule traces. It does not mean that all 1,000 security classifications were correct.

## How to Use the Demo

1. Open the interactive demonstration using the link above.
2. Select English or Polish.
3. Click **Run Test – 1,000 Histories**.
4. Review the overall results and the comparison with the baseline.
5. Explore individual histories and their events.
6. Inspect CEPA decisions, scores and activated or inactive rules.
7. Export the results as a CSV file for independent analysis.

## Research Transparency

The CSV export allows visitors to examine the individual test histories and evaluate the results independently.

The prototype also exposes decision information and audit traces, making it possible to investigate not only the final outcome but also the reasoning recorded by the experimental analysis.

The evaluation distinguishes between threat detection, false alerts, missed threats and the separate OBSERVE decision.

## Research Status

**Status: Experimental Research Prototype**

This is an initial research publication, not a finished cybersecurity product.

The reported results apply to the defined test dataset. They do not yet establish detection effectiveness in real-world cybersecurity environments. Further testing, independent validation and development are required.

The objective is to investigate the potential of contextual event analysis as an alternative approach to security event interpretation.

---

© 2026 D.P-G. | AdBuster Research Labs, Dublin
