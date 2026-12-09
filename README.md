# Conformal Prediction for Ordinal Toxicity Classification

This repository contains the script, LaTeX files, dataset and figures for my Master's thesis, which use the Ranked Probability Score (RPS) on a QSAR dataset and compare it to LAC, APS and Ordinal APS using marginal and class-conditional conformal prediction.

## Repository Structure

```text
.
├── dataset/
│   ├── Evaluation_set.xlsx     # CATMoS evaluation set
│   └── TrainingSet.xlsx        # CATMoS training set
├── latex/
│   ├── chapters/
│   │   ├── 00-frontmatter.tex  # Title page, declaration and abstract
│   │   ├── 01-introduction.tex # Chapter 1: Introduction
│   │   ├── 02-background.tex   # Chapter 2: Background
│   │   ├── 03-related-work.tex # Chapter 3: Related Work
│   │   ├── 04-methods.tex      # Chapter 4: Methods
│   │   ├── 05-results.tex      # Chapter 5: Results
│   │   └── 06-conclusion.tex   # Chapter 6: Conclusion
│   ├── figures/
│   │   ├── figure-1.png – figure-6.png # Thesis figures
│   │   └── logo.png                    # University logo
│   ├── main.tex                # Main LaTeX file
│   └── references.bib          # BibTeX bibliography
└── main.ipynb                  # Experiment Jupyter Notebook
```

## Notes

- **Experiment:** Execute `main.ipynb` from top to bottom using the Excel files in `dataset/` (DOI `10.1289/EHP8495`).
- **LaTeX:** Compile `latex/main.tex` to build the thesis PDF.
- **Methods used in `main.ipynb`:**
  - RPS & MAMM from Haas et al. (2026), [`stefanahaas41/rps-ordinal-conformal-prediction`](https://github.com/stefanahaas41/rps-ordinal-conformal-prediction)
  - Ordinal APS from Lu, Angelopoulos & Pomerantz (2022), [`clu5/lumbar-conformal`](https://github.com/clu5/lumbar-conformal)
