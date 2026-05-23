# Data Scientist

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects show a broad data science workflow: CRISP-DM analysis of World Bank GDP indicators, a packaged employee-performance dashboard, testable NLP pipelines with scikit-learn and Transformer features, and recommendation methods for IBM Watson Studio articles. The repositories emphasize reproducible analysis, software engineering for data products, model pipelines, dashboard delivery, and recommender-system evaluation.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/World-Gdp-2021-Analysis) | Analyzes socioeconomic indicators associated with GDP per capita. |
| Project 2 | [Repository](https://github.com/gour6380/dsnd-dashboard-project) | Packages SQL logic and dashboard views for employee performance monitoring. |
| Project 3 | [Repository](https://github.com/gour6380/dsnd-pipelines-project) | Builds testable NLP pipelines with custom transformers. |
| Project 4 | [Repository](https://github.com/gour6380/WatsonStudioArticleRecommender) | Compares recommendation strategies for Watson Studio articles. |

### Project Details

#### Project 1: World Bank Development Indicators GDP Analysis

**High-level goal:** Identify which 2021 World Bank development indicators are most strongly associated with country-level GDP per capita using the CRISP-DM analysis process.

**Technologies used:** Python, pandas, NumPy, Matplotlib, Seaborn, regression analysis, CRISP-DM, World Bank World Development Indicators, country-level numeric data

**Scope:** The repository focuses on tabular numeric indicators, cleaning country-level aggregates, exploring socioeconomic relationships, and modeling GDP per capita with regression. The README frames the work around CRISP-DM and communicates which development variables are most associated with economic output.

#### Project 2: Employee Performance Dashboard

**High-level goal:** Provide managers with an interactive FastHTML dashboard for monitoring employee and team performance, productivity trends, and predicted recruitment risk.

**Technologies used:** Python, FastHTML, SQLite, SQL query package, `employee_events.db`, dashboard UI, reusable data-access layer

**Scope:** The project packages SQL logic for querying an `employee_events.db` SQLite database and pairs it with an interactive dashboard for employee-level and team-level performance exploration. It is structured as a software-engineering-for-data-scientists deliverable rather than a notebook-only analysis.

#### Project 3: DSND Pipelines Project

**High-level goal:** Build production-ready, testable machine learning pipelines for predicting clothing-review recommendations from mixed numeric, categorical, and text features.

**Technologies used:** Python 3.9+, pandas, NumPy, scikit-learn, spaCy `en_core_web_sm`, Hugging Face Transformers, torch, Matplotlib, pytest, women’s clothing reviews dataset

**Scope:** The repository uses 18,442 customer reviews from `starter/data/reviews.csv` with eight input columns and the `Recommended IND` target. It implements custom transformers for lemmatization, POS/NER feature extraction, and sentiment scoring, combines them with numeric and categorical features in sklearn pipelines, reports train/test metrics, and includes pytest coverage for transformers, pipeline smoke tests, and evaluation logic.

#### Project 4: Watson Studio Article Recommender

**High-level goal:** Recommend IBM Watson Studio articles to users with different history depths by comparing popularity, collaborative filtering, content clustering, and latent similarity methods.

**Technologies used:** Python, Jupyter Notebook, pandas, NumPy, Matplotlib, scikit-learn, TF-IDF, KMeans, Truncated SVD, cosine similarity, IBM Watson Studio interaction data

**Scope:** The notebook analyzes 45,993 user-article interactions from 5,149 users and 714 articles, builds rank-based recommendations for cold-start users, user-user collaborative filtering, TF-IDF title clustering with 50 KMeans clusters, and SVD-based article similarity with 200 latent features. It includes project test artifacts, top-article reference pickles, and an exported HTML notebook for review.

## Certificate

![Certificate](../../certificates/images/data-scientist.png)
