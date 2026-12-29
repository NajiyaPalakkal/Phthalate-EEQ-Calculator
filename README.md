# Phthalate EEQ Calculator

Which phthalate contributes most to the estrogenic activity of a chemical mixture, and how much does the answer depend on which published potency values are used?

This project has two parts: a spreadsheet calculation (Part 1) and a Python uncertainty analysis (Part 2). It uses published potency values and **simulated** concentrations. No unpublished or restricted data are used.

## Method
1. For each phthalate, concentration x relative estrogenic potency (REP, relative to 17β-estradiol = 1) gives the estradiol equivalent (EEQ).
2. EEQs are added to give a mixture total (ΣEEQ), assuming concentration addition.
3. Each compound's percentage contribution to ΣEEQ is calculated.

## Part 1: Spreadsheet calculation
File: `Project 1-Phthalate eeq calculator.xlsx` (formulas and bar chart included).

REP values from Arfaeinia et al. (2020), Table 1. Simulated concentrations (µg/L): DEP 20, DnBP 30, BBP 10, DEHP 100.

| Compound | REP | Contribution to ΣEEQ |
|---|---|---|
| DEP | 5 × 10⁻⁷ | 0.3% |
| DnBP | 4.1 × 10⁻⁵ | 37.6% |
| BBP | 2 × 10⁻⁴ | 61.2% |
| DEHP | 3 × 10⁻⁷ | 0.9% |

ΣEEQ = 0.00327 µg E2-equivalents/L. DEHP has the highest concentration but contributes under 1%, because its potency is very low.

## Part 2: Uncertainty analysis in Python
File: `phthalate_eeq_uncertainty.ipynb` (Google Colab notebook).

Published REP values differ between studies. Here the calculation is repeated 10,000 times. In each round, every compound's REP is picked at random between its lowest and highest published value (log scale; DEHP picked evenly between 0 and its upper value; DEP fixed). The compound with the largest EEQ in that round "wins".

| Compound | Lowest REP | Highest REP | Sources |
|---|---|---|---|
| DEP | 5 × 10⁻⁷ | 5 × 10⁻⁷ | Harris 1997; Arfaeinia 2020 (same value, one independent source) |
| DnBP | 1 × 10⁻⁷ | 4.1 × 10⁻⁵ | Harris 1997; Arfaeinia 2020 |
| BBP | 1 × 10⁻⁶ | 2 × 10⁻⁴ | Harris 1997; Arfaeinia 2020 |
| DEHP | 0 (inactive) | 3 × 10⁻⁷ | Harris 1997; Arfaeinia 2020 |

**Result (about, varies by a point or two per run):** BBP is the top contributor in about 61% of rounds, DnBP in about 36%, DEHP in about 3%, and DEP in 0%.

![Top contributor to estrogenic activity](top_contributor_plot.png)

**Interpretation:** BBP is the most likely top contributor, but DnBP wins a large share of rounds, so the ranking depends on which study's potency values are used.

## Sources
- Arfaeinia L, et al. (2020). Phthalate acid esters (PAEs) in highly acidic juice packaged in PET container. *Microchemical Journal* 155, 104719. https://doi.org/10.1016/j.microc.2020.104719
- Harris CA, Henttu P, Parker MG, Sumpter JP (1997). The estrogenic activity of phthalate esters in vitro. *Environmental Health Perspectives* 105(8), 802-811. https://doi.org/10.1289/ehp.97105802
- Milligan SR, Balasubramanian AV, Kalita JC (1998). Relative potency of xenobiotic estrogens in an acute in vivo mammalian assay. *Environmental Health Perspectives* 106, 23-26.

## Limitations
- Concentrations are simulated, so results show the method, not a real exposure.
- Only a small number of sources are used, and REP values come from different assays. The range reflects assay differences, not only random variation.
- The original source of Arfaeinia's REP values was not traced; its DEP value matches Harris's.
- In an in vivo mouse assay, Milligan et al. (1998) found no effect of BBP or DBP at doses up to 10⁻⁴ mol (it tested dioctyl phthalate, not DEHP), so in vivo potency may be lower than the in vitro values used here.
- Assumes concentration addition (no synergy or antagonism) and independent random sampling of each REP.
- The source paper (Arfaeinia et al.) gives a mixed estrogenic risk conclusion: its abstract says the average ΣEEQ could have long-term adverse effects, while Section 3.3.2 says it did not raise serious concerns. This project uses only its REP values, not its risk conclusion.
- This is an illustration, not a regulatory risk assessment.
- Earlier cells in the notebook that use a 0.5 to 2 times range were practice and are not part of the final result.

## Background
Inspired by my MSc research on phthalate migration from PET food packaging. Only public data are used here.

## Author
Najiya P · linkedin.com/in/najiyapalakkal
