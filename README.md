# 🛡️ E-Commerce Dark Pattern & Fake Urgency Detector
### Natural Language Processing & Machine Learning for Automated Deceptive UX Identification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E.svg?logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-11B59F.svg)

---

## 📖 Overview
E-commerce websites frequently deploy **"Dark Patterns"**—manipulative copywriting and interface designs engineered to exploit human cognitive biases (such as *loss aversion*, *scarcity heuristic*, and *social proof*). These tactics rush consumers into unintended purchases via artificial countdown timers, fake stock alerts, and guilt-tripping confirmation opt-outs.

This Google Colab notebook contains the **entire, end-to-end project**:
1. **Academic Dataset Generation & Augmentation** (2,790 labeled samples based on Princeton University taxonomy)
2. **Exploratory Data Analysis (EDA)** with interactive Plotly visualizations
3. **NLP Feature Engineering** (Unigram + Bigram TF-IDF with sublinear scaling)
4. **4-Model Machine Learning Benchmark** (Logistic Regression, Random Forest, XGBoost, Soft Voting Ensemble)
5. **Interactive Model Diagnostics** (Confusion matrices, metrics comparison, top trigger n-grams)
6. **Live Web Scraper Module** (BeautifulSoup with CSS priority targeting for e-commerce sites)
7. **Interactive GUI Widget** right inside Google Colab (powered by `ipywidgets`)
8. **Streamlit Deployment Cell** (Launch the full web dashboard directly from Colab via LocalTunnel)
