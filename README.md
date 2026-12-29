# Phthalate EEQ Calculator

A small project showing how to estimate which phthalate contributes most to the estrogenic activity of a chemical mixture, using public literature values and simulated concentrations.

## Question
In a mixture of phthalates, is the chemical present in the highest amount also the one contributing most to estrogenic activity?

## Method
1. For each phthalate, the concentration is multiplied by its relative estrogenic potency (REP, relative to 17β-estradiol = 1). This gives the estradiol equivalent (EEQ).
2. EEQ values are added together to give a mixture-level value (ΣEEQ), assuming concentration addition.
3. Each compound's percentage contribution to ΣEEQ is calculated.

## Data
- **REP values:** Table 1 of Arfaeinia et al. (2020), *Microchemical Journal* 155, 104719. https://doi.org/10.1016/j.microc.2020.104719
- **Concentrations:** simulated example values chosen to illustrate the method. They are not measured data.
- DMP and DnOP are excluded because the paper reports no estrogenic potential value for them.
- No unpublished or restricted data are used in this project.

## Files
- `Project 1-Phthalate eeq calculator.xlsx`: the calculation (formulas included) and a bar chart.

## Results (with the simulated concentrations)

| Compound | Concentration (µg/L, simulated) | REP | Contribution to ΣEEQ |
|---|---|---|---|
| DEP | 20 | 5 × 10⁻⁷ | 0.3% |
| DnBP | 30 | 4.1 × 10⁻⁵ | 37.6% |
| BBP | 10 | 2 × 10⁻⁴ | 61.2% |
| DEHP | 100 | 3 × 10⁻⁷ | 0.9% |

ΣEEQ = 0.00327 µg E2-equivalents/L.

**Interpretation:** DEHP has the highest concentration but contributes under 1% of the estrogenic activity, because its potency is very low. BBP has the lowest concentration of the three main compounds but contributes the most (61%) because it is much more potent. A concentration-only view would rank the compounds differently from an activity-based view.

## Limitations
- Concentrations are simulated, so the results show the method, not a real exposure.
- Assumes concentration addition (no synergy or antagonism).
- REP values vary between studies and assays; one published set is used here.
- The source paper's own estrogenic risk conclusion is mixed: its abstract says the average ΣEEQ (above 1 ng E2/L) could have long-term adverse effects, while Section 3.3.2 says its results did not raise serious concerns. This project uses only the paper's REP values, not its risk conclusion.
- This is an illustration, not a regulatory risk assessment.

## Background
This project was inspired by my MSc research on phthalate migration from PET food packaging. It uses only public data.

## Author
Najiya P · linkedin.com/in/najiyapalakkal
