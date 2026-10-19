---
layout: default
title: Fei Yue — Data Science Portfolio
---

# Hi, I'm Fei Yue

Data science master's student at the University of Macau (CISC7204). I enjoy
turning raw data into clear, reproducible analyses and communicating findings
with simple, honest visualizations.

## Technical Skills

- **Languages & tools:** Python, SQL, Git / GitHub
- **Data analysis:** pandas, NumPy, statistics, exploratory data analysis (EDA)
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** k-NN and linear regression (implemented from scratch in
  NumPy); scikit-learn basics
- **Reproducibility:** README-driven projects, `requirements.txt`, clean scripts

## Project Showcase

### Palmer Penguins: Exploratory Analysis and Species Classification

**Research question:** Can a penguin's species be predicted from physical
measurements, and how do body-size measurements differ across species and sex?

![Flipper length vs body mass](images/fig2_flipper_vs_body_mass.png)

**Findings:** Gentoo penguins are the heaviest (~5.1 kg) with the longest
flippers (~217 mm), while Adelie are the lightest (~3.7 kg). Flipper length and
body mass are strongly correlated (r ≈ 0.87), and a simple **5-NN classifier**
built on four physical measurements reaches **~99% test accuracy**, far above
the 40% majority-class baseline. Within each species, males are heavier than
females.

**Project repository:** [github.com/FEIYUE720/data-science-project](https://github.com/FEIYUE720/data-science-project)

**Status:** Ongoing — next steps are cross-validation and a causal analysis of
the species–island relationship.
