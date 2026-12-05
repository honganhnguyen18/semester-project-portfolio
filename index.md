---
layout: default
---

# Nguyen Le Hong Anh (Cady)

Master of Science in Data Science student focused on Python analysis, reproducible workflows, and clear visual communication.

## Skills

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter · data cleaning · exploratory analysis · visual design

## Featured semester project

### Economic Development and Obesity: A Global Cross-Country and Regional Analysis, 1990–2024

**Team:** CISC7204 Class B, Team 04. **My role:** Quality Reviewer. **Status:** Completed.

**Research question:** How did the country-level relationship between GDP per capita and adult obesity prevalence change from 1990 to 2024, and how did obesity prevalence vary across world regions?

The team analyzed five benchmark years, annual Pearson and Spearman correlations, and regional median obesity prevalence across six world regions. GDP per capita and adult obesity prevalence were positively associated in the benchmark years. The pooled associations generally weakened over time, while median obesity prevalence increased in all six regions. These patterns describe countries and do not establish that economic development causes obesity or predict individual outcomes.

**My quality-review contribution:** I checked the cleaning and country-year coverage documented in the notebook, compared the reported correlation and regional summaries with the figures, and reviewed the wording of conclusions against the data. This review helped keep missing values, changing coverage, and non-causal interpretation visible to readers.

### Visual evidence

**Five benchmark years.** Countries with similar GDP per capita can have different obesity prevalence.

![Five benchmark-year scatterplots of GDP per capita and adult obesity prevalence](https://raw.githubusercontent.com/honganhnguyen18/cisc7204-semester-project/main/figures/fig1_benchmark_scatter.png)

**Association over time.** Pearson and Spearman correlations remain positive and generally decline.

![Annual Pearson and Spearman correlations between GDP per capita and adult obesity prevalence](https://raw.githubusercontent.com/honganhnguyen18/cisc7204-semester-project/main/figures/fig2_annual_correlation.png)

**Regional trends.** Median obesity prevalence increases across all six regions.

![Regional median adult obesity prevalence from 1990 to 2024](https://raw.githubusercontent.com/honganhnguyen18/cisc7204-semester-project/main/figures/fig3_regional_median_obesity.png)

**How the charts fit together:** The scatterplots compare countries at selected points in time, the correlation chart tracks how the pooled cross-country association changes, and the regional chart shows that obesity prevalence can rise in every region even as that pooled association weakens. These are different summaries of the same broad pattern; the charts alone do not establish why the association changed.

[Read my public portfolio copy of the Team 04 project repository, notebook, data codebook, requirements, and run instructions](https://github.com/honganhnguyen18/cisc7204-semester-project) · [Watch the team demo](https://youtu.be/oDzsbP5Y5Gg)

### Data sources and reuse

The team archive identifies [Our World in Data's obesity and GDP chart](https://ourworldindata.org/grapher/obesity-vs-gdp) as the data delivery source. Adult obesity estimates originate from the [WHO Global Health Observatory](https://ourworldindata.org/grapher/share-of-adults-defined-as-obese); GDP per capita data come from sources including the [World Bank](https://ourworldindata.org/grapher/gdp-per-capita-worldbank). Our World in Data states that its own charts and material are CC BY, while third-party data remain subject to their original providers' terms. Consult the source metadata and provider terms before reusing the raw data.

### Limitations

This observational country-level analysis cannot establish causation or individual effects. It does not control for diet, physical activity, inequality, health policy, or other factors. Country coverage changes across years, and regional medians are not population-weighted.

### Feedback applied

Practice 09 instructor feedback led to clearer source and license attribution, association-based interpretation, and use of the live GitHub Pages URL for submission. A classmate reviewing this portfolio said the research question and limitations were clear, and suggested making my Quality Reviewer contribution more specific, connecting the three charts, and removing future-tense submission notes. I added the quality-review paragraph and the chart bridge above, and revised this section to describe completed work. The peer-feedback revision in my personal semester-project repository is documented in [commit e5e6683](https://github.com/honganhnguyen18/cisc7204-semester-project/commit/e5e6683). The corresponding portfolio-page edits are documented in [commit 12121f3](https://github.com/honganhnguyen18/semester-project-portfolio/commit/12121f342cfbaf21d6fa0ad6c3cdd03ca2f15877); the personal-repository link update is in [commit 8206820](https://github.com/honganhnguyen18/semester-project-portfolio/commit/8206820).

## Bonus assignment work

These guided course exercises are separate from the semester project. The repositories show selected code from my submitted work, with the original course prompts and saved outputs omitted. Each README names the provider of the exercise and data.

### Assignment 01: King County housing analysis

I cleaned missing values, explored relationships between property features and prices, and compared linear and Ridge regression models. The repository also documents my proposed role and preliminary figures for a paired Washington State EV adoption project; these are proposal artifacts rather than completed project findings. [Repository and run instructions](https://github.com/honganhnguyen18/cisc7204-assignment-01) · [Selected housing analysis notebook](https://github.com/honganhnguyen18/cisc7204-assignment-01/blob/main/analysis.ipynb) · [EV proposal figures](https://github.com/honganhnguyen18/cisc7204-assignment-01/tree/main/figures)

### Assignment 02: Automobile sales visualizations

I used Pandas, Matplotlib, Seaborn, and Folium to explore sales patterns across recession periods, vehicle types, advertising, consumer confidence, and unemployment, then built a Dash/Plotly dashboard with yearly and recession-period reports. [Repository and run instructions](https://github.com/honganhnguyen18/cisc7204-assignment-02) · [Part 01 visualization notebook](https://github.com/honganhnguyen18/cisc7204-assignment-02/blob/main/analysis.ipynb) · [Part 02 dashboard code](https://github.com/honganhnguyen18/cisc7204-assignment-02/blob/main/dashboard.py)

[GitHub profile](https://github.com/honganhnguyen18)
