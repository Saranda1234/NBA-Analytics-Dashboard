# NBA Analytics Dashboard

## Project Overview
Advanced sports analytics dashboard built using Apache Superset,
combining statistical analysis, machine learning models, and
data visualization to analyze NBA player performance across eras
(Late 90s, 2000s, Early 2010s, Modern).

## Dashboard Preview
<img width="954" height="478" alt="image" src="https://github.com/user-attachments/assets/63afc832-de47-4b50-94e2-6f444409ba96" />
<img width="954" height="278" alt="image" src="https://github.com/user-attachments/assets/33908bfc-c92c-415a-b8c6-c28f52685e57" />
<img width="950" height="275" alt="image" src="https://github.com/user-attachments/assets/e596bc99-6400-4f36-bb42-25323574385e" />
<img width="958" height="253" alt="image" src="https://github.com/user-attachments/assets/a94e490b-b7fb-4386-a26f-6dc28d4e9286" />





## Key Metrics
| Metric | Value |
|--------|-------|
| Avg Points/Game | 8.76 |
| Top Scorer PPG | 36.1 |
| Best Model AUC | 0.9901 |
| Forecast 2024 | 9.86 |
| Player Archetypes | 5 |

## Charts & Analysis

### 1. Top 10 NBA Scorers
<img width="452" height="193" alt="image" src="https://github.com/user-attachments/assets/ba162bc9-f12a-4efb-a0e1-7d3df8e49429" />

Bar chart ranking the top 10 NBA scorers by average points,
including Donovan Mitchell, Damian Lillard, Joel Embiid, and Luka Doncic.

### 2. Players by Era
<img width="457" height="200" alt="image" src="https://github.com/user-attachments/assets/304fe095-2da6-416d-94ba-44e60b8e5988" />

Pie chart segmenting players across four eras:
Late 90s, 2000s, Early 2010s, and Modern.

### 3. Scoring by Era
<img width="380" height="280" alt="image" src="https://github.com/user-attachments/assets/e6eff47c-bd81-4ed4-bea6-7f0f2d13c5d1" />

Bar chart comparing average scoring across eras —
Modern, Late 90s, Early 2010s, and 2000s.

### 4. Time Series — NBA Scoring Forecast
<img width="536" height="290" alt="image" src="https://github.com/user-attachments/assets/b2d47beb-b443-426b-935c-0c8c47c43933" />

Line chart forecasting NBA scoring trends from 1996 to 2025,
showing a consistent upward trajectory in average points per game.

### 5. PCA Player Map
<img width="380" height="264" alt="image" src="https://github.com/user-attachments/assets/7746e0ad-6d4e-4e59-a576-6a3395682dc2" />

Scatter plot using Principal Component Analysis (PCA) to cluster
players by era based on performance metrics across PC1 and PC2 dimensions.

### 6. Random Forest — Feature Importance
<img width="307" height="268" alt="image" src="https://github.com/user-attachments/assets/2d4d6934-01fd-4c9b-85bc-b86b387f973d" />

Bar chart showing the most important features in the Random Forest model:
net_rating, ast_pct, and usg_pct — identifying key performance drivers.

### 7. Model Evaluation — AUC ROC
<img width="233" height="269" alt="image" src="https://github.com/user-attachments/assets/950b955a-3d9e-4bb3-bdfe-84be14a7906a" />

Bar chart comparing model performance across:
- Decision Tree
- Logistic Regression
- Random Forest

Random Forest achieved the best AUC score of **0.9901**.

### 8. Bias vs Variance — Tree Depth
<img width="302" height="247" alt="image" src="https://github.com/user-attachments/assets/763f43b4-ac97-42bd-b87f-03e32a077820" />

Line chart evaluating train vs test F1 scores across tree depths (1–15),
used to identify the optimal model complexity and prevent overfitting.

### 9. Hypothesis Testing Results
<img width="303" height="254" alt="image" src="https://github.com/user-attachments/assets/7ad8a427-7235-40cd-873f-a2dc7a1b77d2" />

Statistical hypothesis tests comparing:
- Modern vs 90s Scoring: Mean Group1 = 9.34, Mean Group2 = 8.43
- Tall vs Short Rebounding: Mean Group1 = 5.22, Mean Group2 = 2.17

### 10. Player Archetype Distribution
<img width="301" height="250" alt="image" src="https://github.com/user-attachments/assets/8db30bdd-f6c0-4b58-b952-70a6408f8c97" />

Bar chart showing the count of players across 5 archetypes:
Big Man, Star Guard/Wing, Bench Player, Defensive Big, and Role Player.

## Key Insights
- **Random Forest** achieved an AUC of 0.9901 — near-perfect classification
- **Modern era** players score higher on average (9.34) vs 90s players (8.43)
- **Tall players** rebound significantly more (5.22) vs shorter players (2.17)
- **Net rating, assist percentage, and usage rate** are the strongest
  predictors of player performance
- NBA scoring shows a **consistent upward trend** forecasted to continue through 2025

## Skills Demonstrated
| Category | Skills |
|----------|--------|
| Machine Learning | Linear & Logistic Regression, Decision Trees, Random Forest, K-Means Clustering |
| Dimensionality Reduction | PCA (Principal Component Analysis) |
| Statistics | Hypothesis Testing, Confidence Intervals |
| Forecasting | Time Series Forecasting |
| Model Evaluation | AUC ROC, Bias vs Variance Analysis, Model Evaluation Metrics |
| Data Engineering | Data Cleaning & Preprocessing |

## Tools Used
| Tool | Purpose |
|------|---------|
| Apache Superset | Dashboard & visualization |
| SQL | Data querying & aggregation |
| Python (Jupyter Notebook) | Machine learning & statistical analysis |
| Scikit-learn | Random Forest, Logistic Regression, Decision Tree |
| Docker | Local deployment |
| Excel | Data preparation & cleaning |

## Machine Learning Models Used
- **Random Forest** — Best performer (AUC: 0.9901)
- **Logistic Regression** — Baseline classification
- **Decision Tree** — Bias-variance tradeoff analysis
- **PCA** — Dimensionality reduction & player clustering
- **K-Means Clustering** — Player archetype segmentation
- **Time Series** — NBA scoring forecast through 2025

## Files in This Repo
- `nba-analytics-dashboard.pdf` — Full dashboard export
- `notebooks/` — Jupyter Notebook for Python ML analysis
- `screenshots/` — Individual chart screenshots

## Author
**Ndayambaje Alexis**
Data Analytics Intern — MTN Rwanda
📧 alexsaranda2@gmail.com
🔗 [GitHub Profile](https://github.com/Saranda1234)
