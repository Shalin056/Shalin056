<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Shalin Bhavsar, Data Scientist and ML Engineer" width="100%">
</picture>

**M.S. Data Science, Analytics & Engineering, Arizona State University (4.0 GPA)** · Redmond, WA

[LinkedIn](https://linkedin.com/in/shalinbhavsar) &nbsp;·&nbsp; [Email](mailto:shalin03bhavsar@gmail.com) &nbsp;·&nbsp; [Selected work](#selected-work) &nbsp;·&nbsp; [Toolbox](#toolbox)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" alt="Key results: 35 to 40 percent AutoIRT error cut, 0.842 ROC-AUC, 5,000 Hugging Face datasets profiled, 30 percent less manual laytime work" width="100%">
</picture>

</div>

## I build models I can defend

I like the part of machine learning that comes after the first good number: checking whether it's real, explaining why it works, and putting it somewhere people can use it.

In my AutoIRT research, the headline finding was an unflattering one: on brand-new questions with no answers, it reaches only **31–45%** of its with-answers ranking accuracy, no better than logistic regression. On my YouTube model, I wrote the evaluation rules down before running anything, then ran the frozen code once per country. I report what the data shows.

## Right now

- **Research Assistant at ASU, with Dr. Yi Zheng:** testing AutoIRT on two public datasets (5.0M answers). Accuracy levels off at about 20 answers per question, and tracing the bias to the model-fitting step cut its error by 35–40%. First-author paper in preparation.
- **DataTrust, the Dataset Trust Report:** license, lineage and health scores for Hugging Face datasets, built end to end with free tools. 5,000 datasets profiled so far (in progress).
- **Looking for** new-grad roles in **data science, ML engineering and software engineering**.

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### DataTrust: Dataset Trust Report *(in progress)*
License, lineage and health scores for Hugging Face datasets. A Spark job and a separate DuckDB version give identical results on the license-conflict check.

**5,000 datasets collected with 0 errors** · 39% have no README and 52% no license tag · 13 license conflicts flagged · lineage mapping at 0.76 precision / 0.51 recall · 190+ tests

`PySpark` `DuckDB` `Docker` `pytest`

</td>
<td width="50%" valign="top">

### [Earnings Intelligence](https://github.com/Shalin056/Earnings-Intelligence)
ASU capstone. Fuses FinBERT embeddings, Loughran–McDonald sentiment and financial ratios to predict 3-day abnormal returns.

**0.633 held-out ROC-AUC** · DeLong p = 0.012 vs. sentiment-only · 863 features from 917 S&P 500 calls · LangGraph orchestration, Streamlit app

`FinBERT` `XGBoost` `SHAP` `LangGraph`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Customer Churn Prediction System](https://github.com/Shalin056/churn-prediction-system)
Leakage-safe churn model on the real IBM Telco data, with a cost-sensitive ROI framework instead of a vanity metric.

**0.842 ROC-AUC** · 2.86× top-decile lift · $13,111 incremental net value over random targeting · Streamlit app for real-time and batch scoring

`scikit-learn` `Random Forest` `SHAP` `Streamlit`

</td>
<td width="50%" valign="top">

### [YouTube Engagement & Viral Prediction](https://github.com/Shalin056/youtube-engagement-optimizer)
Predicts before publishing whether a video lands in the top 25% of its month's trending videos, using only earlier-video channel history and a time-based split.

**0.718 test AUC, +0.105 over a category-only baseline** (95% CI +0.067 to +0.146) on 6,351 real videos · held up in five other countries (AUC 0.75–0.92) · FastAPI service, 86 tests on GitHub Actions

`XGBoost` `scikit-learn` `SHAP` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [AutoIRT Research](https://github.com/Shalin056/Autoirt)
Stress-testing AutoIRT, a method that calibrates adaptive-test questions from their content, against two public datasets and a 100-run simulation.

**35–40% less error** after tracing its bias to the model-fitting step · beat AutoGluon on held-out answers (log-loss 0.4746 vs. 0.4942, better on 7 of 9 splits, p = 0.039)

`Python` `NumPy` `SciPy` `AutoGluon`

</td>
<td width="50%" valign="top">

### [Industrial Training](https://github.com/Shalin056/industrial-Training)
Production laytime calculator built during my time at ArcelorMittal Nippon Steel India, plus structured QA that raised reliability by 25%.

**30% less manual calculation time**

`React` `Django REST` `PostgreSQL`

</td>
</tr>
</table>

Also on my profile: [Art Portfolio Website](https://github.com/Shalin056/ArtPortfolio), a portfolio for my drawings, built in Django and exported as a static site on Cloudflare Pages · [Hybrid Swarm Text Classification](https://github.com/Shalin056/HybridSwarm_TextClassification), an LSTM tuned by PSO and GWO that reaches 89.3% test accuracy on AG News.

## Toolbox

| | |
| :-- | :-- |
| **Modeling** | scikit-learn · XGBoost · LightGBM · AutoGluon · PyTorch · TensorFlow/Keras · SHAP · LSTM · reinforcement learning |
| **NLP & LLMs** | FinBERT · LangChain · LangGraph · spaCy · NLTK · Gensim · topic modeling (LDA) |
| **Statistics** | item response theory · EM and maximum likelihood · Monte Carlo simulation · A/B and hypothesis testing · Wilcoxon and other nonparametric tests · regression · time-series CV |
| **Engineering** | Python · SQL · R · Java · JavaScript · Django · React · FastAPI · pytest · Docker · GitHub Actions |
| **Data & cloud** | Pandas · NumPy · SciPy · PySpark · DuckDB · BigQuery · PostgreSQL · MongoDB · AWS · Oracle Cloud · Tableau · Streamlit |

## Credentials

Oracle Cloud Infrastructure **Data Science Professional** · **Generative AI Professional** · **AI Foundations Associate** (2025) &nbsp;·&nbsp; AWS Academy **Cloud Foundations** &nbsp;·&nbsp; Google Cloud **Computing Foundations**

<br>

<div align="center">

*If you're hiring for data science or ML engineering, [I'd love to talk](mailto:shalin03bhavsar@gmail.com).*

</div>
