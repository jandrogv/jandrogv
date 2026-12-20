# Alejandro Gil Villar

**Data Scientist** · Machine Learning & Analytics

I joined **SDG Group** as a Data Analyst and now work as a **Data Consultant**. I migrate data pipelines and reports, then check that the same inputs still produce the same results.

[**View my portfolio**](https://jandrogv.github.io/) · [Connect on LinkedIn](https://www.linkedin.com/in/alejandro-gil-villar-data-scientist/)

<details>
<summary><strong>Professional experience</strong> · SDG Group &amp; Mistral</summary>

**SDG Group** · Oct 2024 – Present

Data Analyst → **Data Consultant**

- Rebuilt a daily record-matching process in Python. It ran faster, and I checked the results against the original output row by row.
- Migrated reports from Qlik Sense to Power BI and checked measures using the same filters and Snowflake tables.
- Moved ETL logic into SQL views so I could inspect each calculation step separately.

**Mistral** · Data Analyst Intern · Jan 2024 – Apr 2024

I created synthetic datasets, data models and report pages for BI demos covering HR, finance and sales.

**Education** · Master’s in Artificial Intelligence · Bachelor’s in Data Science

[See four examples of my work](https://jandrogv.github.io/#experience)

</details>

<p align="center">
  <a href="#atp-insight"><picture><source media="(max-width: 600px)" srcset="assets/identity/atp-small.svg"><img src="assets/identity/atp.svg" width="23%" alt="01 · ATP Insight"></picture></a>
  <a href="#water-use-in-spain"><picture><source media="(max-width: 600px)" srcset="assets/identity/water-small.svg"><img src="assets/identity/water.svg" width="23%" alt="02 · Water use in Spain"></picture></a>
  <a href="#fraud-detection"><picture><source media="(max-width: 600px)" srcset="assets/identity/fraud-small.svg"><img src="assets/identity/fraud.svg" width="23%" alt="03 · Fraud detection"></picture></a>
  <a href="#parcelas"><picture><source media="(max-width: 600px)" srcset="assets/identity/parcelas-small.svg"><img src="assets/identity/parcelas.svg" width="23%" alt="04 · Parcelas"></picture></a>
</p>

## ATP Insight

**Who has the edge on clay?** Compare two players’ recent form, rankings and surface-specific Elo ratings in my tennis analytics app.

[**Try ATP Insight**](https://atpinsight-two.vercel.app/) · [Compare Alcaraz and Sinner](https://jandrogv.github.io/#atp) · [View the repository](https://github.com/jandrogv/tennis-atp-predictor) · [Read the evaluation](https://github.com/jandrogv/tennis-atp-predictor/blob/main/docs/evaluation.md)

[![ATP Insight home page with tournament and match previews](assets/projects/tennis-home.png)](https://atpinsight-two.vercel.app/)

I cleaned historical ATP records, compared models and built an interactive view of the signals behind each experimental match prediction.

`Python` `XGBoost` `Next.js` `TypeScript`

> Two Elo features in the October 2026 evaluation included the match result. Those scores cannot tell us how well the model predicts an unseen match.

[![Match detail with both players’ estimated win probabilities and model signals](assets/projects/tennis-atp-insight.png)](https://atpinsight-two.vercel.app/)

<details>
<summary>How to interpret the match probabilities</summary>

The same matches were used to select the model and report its performance.
Historical coverage varies and published data can lag behind recent matches.
The estimates are experimental, carry no guarantee and do not constitute betting advice.

</details>

## Water use in Spain

**How much water reaches households each day?** For my bachelor’s thesis, I combined public population records (1975–2021) and water supply data (2000–2020) in R. I built a multilingual Power BI dashboard so readers can compare regions and years.

[![Power BI dashboard comparing water distribution, household use and regional supply in Spain](assets/projects/water-dashboard.png)](https://github.com/jandrogv/spain-water-birth-rate-analysis/blob/main/docs/power-bi-dashboard.md)

Household supply fell from about **170 to 120–130 litres per person per day** in the series described in [my thesis, page 77](https://github.com/jandrogv/spain-water-birth-rate-analysis/blob/main/report/bachelor-thesis-es.pdf#page=77). The analysis does not establish a cause.

`R` `R Markdown` `Power BI`

[**Browse the six dashboard screenshots**](https://jandrogv.github.io/#water) · [View the repository](https://github.com/jandrogv/spain-water-birth-rate-analysis)

## Fraud detection

**How many alerts would an analyst have to review?** For my master’s thesis, I compared PCA, an autoencoder and a variational autoencoder. I flagged transactions whose reconstruction error exceeded the 95th percentile of training errors.

![Autoencoder test results. Recall was 86.65% of fraud cases and precision was 11.77% of alerts.](assets/projects/fraud-recall-precision.svg)

The autoencoder trained on normal transactions detected **86.65% of fraud cases**, yet only **11.77% of alerts** corresponded to fraud. That means roughly 88 of every 100 alerts were false positives.

`Python` `TensorFlow` `Keras`

These are historical academic results. The original transaction data is excluded.

[**Compare the models and their false alerts**](https://jandrogv.github.io/#fraud) · [View the repository](https://github.com/jandrogv/fraud-detection-autoencoders)

## Parcelas

**What’s left to do on this plot?** I’m building a field notebook for growers in Spain. It keeps observations and unfinished tasks together. After an initial online setup, growers can log work offline.

<picture>
  <source media="(max-width: 600px)" srcset="assets/projects/parcelas-small.svg">
  <img src="assets/projects/parcelas.svg" alt="La Loma, one of six fictional plots. The grower has cleaned the irrigation filter and still needs to measure water flow at the end of the line.">
</picture>

In this example, a grower noticed uneven water pressure at La Loma. The checklist shows exactly where to resume the irrigation check on the next visit.

`TypeScript` `HTML` `CSS`

[**Explore the six fictional plots**](https://jandrogv.github.io/#parcelas) · Private prototype

---

**Want to discuss a project or a role in data?** [Connect on LinkedIn](https://www.linkedin.com/in/alejandro-gil-villar-data-scientist/)
