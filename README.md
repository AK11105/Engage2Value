# 🛍️ Engage2Value

## 📌 Overview
The goal of this project is to **predict a customer’s purchase value** based on their multi-session behavior across various digital touchpoints.  
By analyzing session-level data such as **traffic sources, device details, browsing activity, and geographic indicators**, the models estimate purchase potential to optimize marketing and engagement strategies.

---

## 📊 Dataset Description
Each row in the dataset corresponds to a **unique user session** and contains:

- **User Behavior & Session Metrics**  
  `totalHits`, `pageViews`, `totals.bounces`, `new_visits`, `totals.visits`, `sessionNumber`, `sessionStart`

- **Device & Technical Attributes**  
  `deviceType`, `os`, `browser`, `screenSize`, `device.browserSize`, `device.language`

- **Traffic & Marketing Source**  
  `userChannel`, `trafficSource`, `trafficSource.medium`, `trafficSource.keyword`, `trafficSource.campaign`, `adwordsClickInfo.*`

- **Geographical Context**  
  `geoNetwork.city`, `locationCountry`, `geoNetwork.continent`, `geoNetwork.region`, `geoCluster`, `locationZone`

- **Identifiers**  
  `userId`, `sessionId`

- **Target Variable**  
  `purchaseValue` → the amount spent in the session.

---

## 🏗️ Approach

1. **Feature Engineering**
   - Encoded categorical variables (`browser`, `deviceType`, `geoNetwork.*`, etc.)
   - Derived new features from session timing and sequence.
   - Applied handling for skewed target distribution (purchase values heavily imbalanced).

2. **Modeling**
   - Trained multiple regression models:
     - **Random Forest**
     - **XGBoost**
     - **LightGBM**
   - Built a **Stacked Model** (meta-learner = Ridge regression) on top of base learners.

3. **Evaluation Metric**
   - `r2_score()` (coefficient of determination).

---

## 🔎 Results

### Internal Validation
| Model                                 | Train R² | Test R² |
| ------------------------------------- | -------- | ------- |
| **Random Forest**                     | 0.9999   | 0.5101  |
| **XGBoost**                           | 0.9918   | 0.4610  |
| **LightGBM**                          | 0.9442   | 0.4413  |
| **Stacking (LGB + XGB + RF → Ridge)** | 0.9833   | 0.5048  |

### Leaderboard Performance
| Model             | LB R² |
| ----------------- | ----- |
| Random Forest     | 0.57  |
| XGBoost           | 0.56  |
| LightGBM          | 0.55  |
| **Stacked Model** | **0.58** |

---

## 📈 Key Insights
- **Stacking adds value**: Ensemble boosted R² to **0.58**, outperforming individual models.  
- **Ridge meta-learner works well**: Regularization balances contributions of RF (slightly overfit) vs. XGB/LGBM (more regularized).  
- **Feature engineering helped**: Test R² improved from **0.47 → 0.50** with preprocessing.  

---

## 🧩 Business Takeaways
- **Desktop + Chrome dominance** → prioritize site speed & design for these users.  
- **Homepage optimization** → most referral sessions land here but rarely convert.  
- **SEO is critical** → organic search drives traffic; invest in internal search & merchandising.  
- **Paid ads strategy** → focus budget on achieving **top ranks (position 1)** with high-quality creatives.  

---

## 🚀 Final Words
Through extensive experimentation, the final solution uses a **stacked ensemble of Random Forest, XGBoost, and LightGBM**, tuned for a highly skewed distribution.  
The approach generalizes well, achieving **0.58 R²** on the leaderboard and surpassing all individual models.  

This solution is **submission-ready** and demonstrates that carefully balanced ensembling and feature engineering can deliver robust performance on noisy, imbalanced e-commerce data.

---

## 📂 Project Structure
```

├── data/                # Training & test datasets
├── notebooks/           # Exploratory analysis & experiments
├── reports/             # Reports and Results
├── outputs/             # Saved models
├── requirements.txt     # Dependencies
└── README.md            # Project overview

````

---

## 📌 Requirements

* Python 3.8+
* scikit-learn
* xgboost
* lightgbm
* pandas
* numpy
* matplotlib / seaborn
* joblib
