# CEPA Security Lab

![CEPA Security Lab](Cepa_Security_Lab.png)

**CEPA Security Lab** is the first public research release exploring the application of **Contextual Event Pattern Analysis (CEPA)** to cybersecurity event analysis.

This experimental research prototype demonstrates how contextual analysis can be used to examine sequences of events, identify behavioural patterns and support security-related decisions.

## Interactive Demonstration

[**Open CEPA Security Lab – Interactive Demo (EN / PL)**](https://adbusterofficial.github.io/AdBusterOfficial/cepa-security-lab/CEPA_Security_Lab_Research_Prototype_PL_EN.html)

The demonstration supports English and Polish, with English selected by default.

## First Experimental Evaluation

The initial evaluation contains 1,000 test histories and compares CEPA with a baseline method.

| Metric | Baseline | CEPA |
|---|---:|---:|
| Decision accuracy | 57.9% | **74.7%** |
| Correctly identified threats | 420 | **422** |
| False alerts | 341 | **175** |
| Missed threats | 80 | **78** |

The initial results show improved decision accuracy and a substantial reduction in false alerts within the tested dataset.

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

## Research Status

**Status: Experimental Research Prototype**

This is an initial research publication, not a finished cybersecurity product.

The reported results apply to the defined test dataset. They do not yet establish detection effectiveness in real-world cybersecurity environments. Further testing, validation and development are required.

The objective is to investigate the potential of contextual event analysis as an alternative approach to security event interpretation.

---

© 2026 D.P-G. | AdBuster Research Labs, Dublin
