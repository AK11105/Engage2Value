# FINAL RESULT ANALYSIS

**Internal Validation**

| Model                                 | Train R² | Test R² |
| ------------------------------------- | -------- | ------- |
| **Random Forest**                     | 0.9999   | 0.5101  |
| **XGBoost**                           | 0.9918   | 0.4610  |
| **LightGBM**                          | 0.9442   | 0.4413  |
| **Stacking (LGB + XGB + RF → Ridge)** | 0.9833   | 0.5048  |

---

**Leaderboard Scores**

| Model             | LB R²      |
| ----------------- | ---------- |
| **Random Forest** | 0.57       |
| **XGBoost**       | 0.56       |
| **LightGBM**      | 0.55       |
| **Stacked Model** | **0.58**   |

---

**Model Insights**

*Stacking Performance – Incremental Gain*

- The stacked model achieves **0.58 R²** on the external leaderboard, slightly outperforming the best single model (Random Forest at **0.57 R²**).
- This improvement indicates that stacking successfully leverages **complementary strengths** of the base models that are not fully captured individually.

*Why Ridge as the Meta-Learner Helps*

- Ridge regression provides a **stable weighting mechanism** for combining predictions from models with different bias–variance profiles (RF tends to overfit slightly, while LGBM/XGB are more regularized).
- Moderate regularization (`alpha=1`) helps prevent over-reliance on any one base model, leading to **better balance and generalization**.


*Feature Engineering had a moderate impact as the Test R2 improved from 0.47 to 0.50*

*Pipeline Try 1 outperformed Pipeline Try 2 for every model*

---

**Key Takeaways**

- Since desktop and Chrome dominate user access, invest in optimizing design, speed, and user experience for desktop.
- With most referral visits landing on the homepage and very few converting, redesign entry points and ensure the homepage and other high-traffic landing pages are optimized for conversion
- High use of organic search means internal site search, SEO, and merchandising must be a core focus.
- For paid advertising, achieving top-page (especially position 1) results is critical. Lower ad ranks contribute negligible value. Budget should be focused on winning and maintaining top ranks with compelling creative and high-quality keywords.

---

**Final Words**

After extensive experimentation with various regression models on a highly skewed target, I found that stacking Random Forest, XGBoost, and LightGBM—each tuned specifically for this distribution—yielded the best performance. My final stacked model achieved a leaderboard R² of 0.58, outperforming all individual models and comfortably crossing the qualifying threshold. Through careful preprocessing, objective selection (Tweedie), and lightweight ensembling, I was able to build a robust pipeline that generalizes well despite extreme data imbalance. This wraps up the modeling phase with a strong, submission-ready solution.


