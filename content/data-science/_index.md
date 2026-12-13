---
title: 'Data Science'
---

Portfolio projects and technical work in data analysis, statistics, SQL, and machine learning.

<div class="data-science-page">

## [Stack Overflow Data Analysis in BigQuery](https://console.cloud.google.com/bigquery)

An analysis of Stack Overflow data using BigQuery to investigate questions such as which programming languages are trending. The project combines SQL exploration with pandas-style transformations and visual analysis of query results. The code can be viewed at [Google Colab](https://colab.research.google.com/drive/1_SOlTZU_An0-FgK6kw2KDdsT8KCNCMHv?usp=sharing).

**Tools:** BigQuery, SQL, pandas-style transformations, visualization cells (screenshot below).

![Stack Overflow analysis in BigQuery](/images/bigquery_stackoverflow.png)


## [NYC Payroll Analysis](https://github.com/santimda/NYC-payroll-data-analysis)

Analysis of approximately two million NYC payroll records and understand which factors relate to total income. Public repository to the project in [GitHub](https://github.com/santimda/NYC-payroll-data-analysis).

**Approach:** Prepare data in PostgreSQL, explore it in Python, and compare a Random Forest regression workflow. Prepare a dashboard to visualize main findings.

**Result:** The analysis examines salary distributions, job titles, boroughs, hours worked, overtime, and tenure in a reproducible workflow.

**Tools:** PostgreSQL, SQL, Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Looker Studio.

![NYC payroll model performance](/images/model_performance.png)


## [Mock Salaries](https://github.com/santimda/mock_salaries)

Experiment to test whether models can recover known salary drivers without hiding proxy variables or bias. Public repository to the project in [GitHub](https://github.com/santimda/mock_salaries).

**Approach:** Generate a synthetic dataset with a known ground truth and compare Ridge Regression, Random Forest, and Gradient Boosting by both predictive performance and interpretability.

**Result:** The controlled experiment makes model behaviour and feature-importance differences explicit.

**Tools:** Python, feature engineering, preprocessing, scikit-learn, regression diagnostics.


![Comparison of feature importance across salary models](/images/feature_importance_comparison.png)


## [Data Science Job Market Analysis](https://github.com/santimda/data_science_job_market_analysis)

Compare requested skills, posting characteristics, and reported salaries across approximately 786,000 Data Science job postings from the US and Europe. Public repository to the project in [GitHub](https://github.com/santimda/data_science_job_market_analysis).

**Approach:** Clean and explore the postings, then analyse salary associations while treating the reported-salary subset as limited evidence rather than causal data.

**Result:** The project identifies patterns in skill demand and reported compensation with explicit uncertainty-aware interpretation.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Hugging Face Datasets.

![Skills and salary associations in the European data science job market](/images/06_skills_salary_europe.png)


## [Diamond Cut Classification](https://github.com/santimda/diamond-cut-classification)

A supervised machine-learning project investigating whether diamond cut quality can be predicted from physical, quality, and pricing attributes. I curated the dataset, engineered a `price_per_carat` feature, and compared gradient-boosting classifiers using cross-validation and hyperparameter tuning.

The analysis achieved approximately 78% classification accuracy and examined model errors and permutation feature importance. An important finding was the strong dependence between the diamond dimensions (x, y, z, and depth), highlighting the need to interpret feature importance in the context of correlated variables. The project is hosted in [GitHub](https://github.com/santimda/diamond-cut-classification).

![Diamond dimensions versus price per carat by cut](/images/diamonds_dimension_vs_price_per_carat.png)


## [Breast Cancer Classification](https://github.com/santimda/breast-cancer-classification)

**Supervised classification · Model comparison · Diagnostic metrics**

A supervised machine-learning study using the Wisconsin Diagnostic Breast Cancer dataset. I compared five classification algorithms and explored feature representation, hyperparameter tuning, ensemble methods, and classification-threshold selection.

The project also includes a Dockerized prediction API and deployment pipeline.

A particular focus was the trade-off between sensitivity and specificity. Model-specific thresholds were selected using training out-of-fold predictions, allowing the final models to be evaluated on an untouched test set. The optimized Voting classifier achieved 97.4% accuracy, 97.6% sensitivity, 97.2% specificity, and 99.9% ROC-AUC on this test split.

**Main result:** Lowering the Voting threshold increased sensitivity from 90.5% to 97.6%, while reducing specificity from 100% to 97.2%. The confusion matrices below show this trade-off directly.

![Confusion matrices comparing the default and optimized Voting classifier thresholds](/images/confusion_matrix_voting_comparison.png)

**Tech:** Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter. [View project on GitHub →](https://github.com/santimda/breast-cancer-classification)

## [Reinforcement Learning for CarRacing](https://github.com/santimda/CarRacing_RL)

A reinforcement-learning project using pixel observations from Gymnasium's `CarRacing-v3` environment. I compared PPO, a standard pixel-based SAC baseline, and a DrQ-SAC variant using image augmentation and task-specific reward shaping.

**Approach:** Train and evaluate continuous-control agents using RGB observations, reproducible seeds, checkpoint selection, and deterministic holdout evaluation on 50 unseen environments.

**Result:** The stabilized PPO policy achieved the strongest holdout return (`855.7 ± 81.3`), while DrQ-SAC learned substantially faster than standard SAC. The project also documents an important limitation: strong returns did not always correspond to reliable lap completion.

**Tools:** Python, PyTorch, Gymnasium, Stable-Baselines3, reinforcement learning, convolutional visual policies, image augmentation, TensorBoard. [View project on GitHub →](https://github.com/santimda/CarRacing_RL)

![PPO policy driving in Gymnasium CarRacing](/images/ppo-stabilized-demo.gif)


## [Vehicle Image Classification](https://huggingface.co/santimda/vehicle-image-classifier)

A computer-vision project using transfer learning to classify vehicle images into three categories: bicycles, motorcycles, and cars. I collected and curated a dataset of 600 images using DuckDuckGo Image Search (DDGS), then fine-tuned a ResNet18 model using fastai and PyTorch.

The model achieved 96% accuracy on the test set and was deployed as an interactive application using Gradio and Hugging Face Spaces.

**Tools:** Python, PyTorch, fastai, ResNet18, transfer learning, DDGS, Gradio, Hugging Face.

![Vehicle image classification application deployed on Hugging Face Spaces](/images/image-classifier.png)

</div>
