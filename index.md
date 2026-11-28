---
layout: default
title: Fei Yue — Data Science Portfolio
---

# Fei Yue

Data science master's student at the University of Macau (CISC7204). I build analyses that start from
a real question, run end to end from public data, and end in figures that say something specific rather
than decorate a page.

## Semester project — *Is hotter weather really worse for ozone?* Hong Kong, 2020–2024

**Does daily maximum temperature raise ozone in Hong Kong — and is that association nonlinear and
season-dependent?** A CISC7204 team project (Class F, Team 01) that took the familiar claim "hot air is
bad air" and tested it against five years of official daily data. My role on the six-person team was
scribe: slide narrative, meeting minutes and the version log.

**Data and method.** Two open sources, inner-joined on date: daily maximum temperature (CLMMAXT, HKO
station) from the Hong Kong Observatory, and O₃, NO₂ and PM series from the EPD multi-station air-quality
network. The merged 2020–2024 daily panel had 0% missing values after the join. Analysis ran in pandas
and statsmodels: station-level plus city-average series, missingness audit, seasonal stratification as
the primary evidence, 0–3-day lag correlations, a `pygam` GAM, a Mann–Whitney U test and a Folium map.

![Monthly mean of daily maximum temperature against city-average ozone](images/ozone_temp_monthly.png)

**What the data show**

- The headline correlation is **weakly negative, not positive: r = −0.16** between daily maximum
  temperature and city-average O₃. On average, hotter days are not higher-ozone days.
- **Heatwave days (>33 °C) are not ozone days.** O₃ on those days sits *below* normal days
  (Mann–Whitney U, p = 3.77 × 10⁻⁹), so extreme heat alone does not lift ozone.
- **Season is the culprit.** Summer has the highest temperatures but the *lowest* O₃ (mean 5.2% of all
  exceedance days, against 40.6% in autumn and 32.4% in spring); spring and autumn carry the peaks.
- **The slope flips by season.** Spring is clearly negative, summer is flat, autumn and winter are
  positive — a single pooled "hotter → more ozone" slope is an artefact of ignoring season.
- **Lagged heat behaves differently by season.** 0–3-day lagged temperature correlates negatively in
  spring, weakly in summer and autumn, and most strongly positive in winter (Lag-1 and Lag-2).
- **The relationship is an inverted U.** The unadjusted GAM peaks near **25.2 °C** (predicted O₃ ≈ 65
  µg/m³) and then declines; the reversal is discussed through NOx titration, with NO₂ as a proxy.

![Seasonal temperature–ozone correlation at lags 0–3; the sign changes by season](images/ozone_seasonal_lag.png)

![Share of ozone exceedance days (>70 µg/m³) by season — autumn 40.6%, summer 5.2%](images/ozone_exceedance.png)

**What I would not claim.** Everything here is an association, not causation: the GAM is unadjusted and
reported without uncertainty bands, and wind speed, humidity, rainfall and boundary-layer height are
missing covariates. Station missingness and daily aggregation (which hides hourly peaks) are documented
limitations, and the report keeps "association" language throughout.

**Repository:** code, notebook and cleaned data are being finalised and will be published here as their
own repository before the course submission on 5 December 2026.

## Assignment 02 pair project — *Breathing Unequal*

**Has New York City's air-quality improvement reached every neighbourhood?** Fifteen years of PM2.5
across the city's 59 community districts, 2009–2024. This was the pair project for Assignment 02, built
with a partner, and it is the piece of work I would show first for visualisation.

The question: did the 59 districts *converge* as the city got cleaner, and is the variation that remains
explained by traffic and co-pollutants rather than by borough identity?

![Population-weighted citywide PM2.5 with all 59 district trajectories](images/fig1_citywide_trend.png)

**What the data show**

- The population-weighted citywide mean fell from **10.90 to 6.54 µg/m³** (−40%), but the improvement was
  uneven: absolute spread narrowed (SD 1.25 → 0.94) while relative spread did not (coefficient of
  variation 11.3% → 14.1%), and the dirtiest-to-cleanest ratio widened from 1.84× to 1.99×.
- The burden stayed in the core — Midtown, Greenwich Village/Soho and Clinton/Chelsea remain highest in
  2024 — and all **59 districts** are still above the WHO guideline of 5 µg/m³.
- The residual pattern looks like traffic: district PM2.5 correlates with traffic density at r ≈ 0.62 and
  with NO₂ at r ≈ 0.90, which points to a shared local source rather than geography.
- Pollution and health vulnerability are different maps: child asthma rates peak in the Bronx even though
  Manhattan has the highest concentrations, and the five-point correlation is only r ≈ 0.56.

![Each district's 2009 and 2024 value, ordered by 2024 level](images/fig2_district_change.png)

What I actually did: filtered and reshaped a long-format government indicator table into a district ×
year panel, joined 2010 census weights to convert concentrations into exposure, computed weighted trends
and dispersion measures, fitted and read correlation scatters, and designed all six figures inside a fixed
six-colour palette with finding-based captions. Everything runs offline from local CSVs; numbers in the
prose are produced by the notebook, not typed by hand.

**Repository:** [github.com/FEIYUE720/breathing-unequal](https://github.com/FEIYUE720/breathing-unequal)

## Course assignments

- **Assignment 02 — data visualization.** Matplotlib, Seaborn and Folium notebooks plus four interactive
  Dash dashboards (callbacks, multi-view flight-delay dashboards, a wildfire dashboard), each packaged
  with its app script and rendered screenshots.
  [Browse on GitHub](https://github.com/FEIYUE720/CISC7204-MC662131-2026GitHub/tree/cisc7204-Assgn02-2026-MC662131)
- **Assignment 01 — data analysis fundamentals.** Twelve notebooks covering data import, wrangling, EDA,
  regression modelling and model evaluation, plus two project notebooks and a self-chosen
  used-vehicle dataset analysis.
  [Browse on GitHub](https://github.com/FEIYUE720/CISC7204-MC662131-2026GitHub/tree/cisc7204-Assgn01-2026-MC662131)

## Practice project — Palmer Penguins

A smaller, deliberately self-contained project: can a penguin's species be predicted from four body
measurements? A k-NN classifier written from scratch in NumPy reaches ~99% test accuracy, far above the
40% majority-class baseline, and the write-up is honest about the limitation that species are nearly
confounded with island.

![Flipper length versus body mass, by species](images/fig2_flipper_vs_body_mass.png)

**Repository:** [github.com/FEIYUE720/data-science-project](https://github.com/FEIYUE720/data-science-project)

## Skills this portfolio demonstrates

- **Data handling:** pandas, NumPy — reshaping long government tables into analysis panels, joins on
  derived keys, population weighting, missing-data decisions written down as code.
- **Statistics:** seasonal stratification, lag correlation, a `pygam` GAM for a nonlinear relationship,
  Mann–Whitney U testing, dispersion and correlation measures, regression and classification evaluated
  against a baseline — with limitations stated rather than hidden.
- **Visualisation:** Matplotlib, Seaborn, Folium and Plotly Dash, including a fixed-palette design system,
  small multiples, paired charts and finding-based captions.
- **Reproducibility:** notebooks that run end to end from local data, `requirements.txt`, download scripts,
  READMEs that explain how to re-run rather than just what the files are.
- **Git and GitHub:** branch-per-assignment workflows, Pages publishing, README-driven project pages.

## About

Fei Yue (费越) · MC662131 · MSc Data Science, University of Macau
GitHub: [@FEIYUE720](https://github.com/FEIYUE720)

Coursework in this portfolio was developed with assistance from Doubao (LLM); all code was executed and
all results verified before publication.
