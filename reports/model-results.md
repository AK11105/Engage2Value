# MODEL RESULT ANALYSIS


## RANDOM FOREST


**Model Setup**

| Configuration       | Before Tuning    | After Tuning |
| ------------------- | ---------------- | ------------ |
| `n_estimators`      | 100              | 250          |
| `max_depth`         | None             | 30           |
| `min_samples_split` | default (2)      | 2            |
| `min_samples_leaf`  | default (1)      | 1            |
| `max_features`      | default ("auto") | `'sqrt'`     |
| `bootstrap`         | True             | **False**    |
| `max_samples`       | None             | None         |

---

**Model Scores**

| Metric       | Before Tuning | After Tuning |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.921         | **0.9999**   |
| **Test R²**  | 0.334         | **0.510**    |

---

**Impact of Feature Engineering**

| Metric       | Before FE | After FE |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.9998         | **0.9999**   |
| **Test R²**  | 0.481         | **0.510**    |

---

**Impact of Pipeline Choice**

| Metric       | Pipeline Try 2 | Pipeline Try 1 |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.9998         | **0.9999**   |
| **Test R²**  | 0.428         | **0.510**    |

---

**Interpretation**

Test R² jumped from 0.33 -> 0.51, a +54% improvement in explained variance on unseen data.

Feature Engineering also helps to some extent as the Test R² improved from 0.48 to 0.51

Choice of Pipeline also lead to deviation in results as the pipeline with uniform handling of categorical variables (Pipeline Try 1 - TargetEncoder for all) performed better than a heuristic based handling of categorical variables (Pipeline Try 2 - OneHot + Target)

Indicates better generalization and more meaningful learning from the data.

---

**Hyperparameter tuning significantly improves generalization in ensemble models like Random Forest.**

Reason:

- **Depth Control Reduced Overfitting**

    - **Before tuning**: `max_depth=None` let trees grow until pure leaves -> model memorized noise.
    - **After tuning**: `max_depth=30` restricted tree growth -> forced the model to capture **stronger, more general splits** instead of spurious patterns.
  
    This helps avoid fitting outliers in training data that don’t generalize.

- **Feature Subsampling Broke Tree Correlation**

    - **Before tuning**: `max_features="auto"` (equivalent to all features in regression trees) meant every tree looked at nearly the same set of strong predictors -> trees became **highly correlated**.
    - **After tuning**: `max_features='sqrt'` randomly limited features per split -> introduced diversity in trees.
  
    This reduces variance in predictions, helping Test R².

- **Bootstrap Disabled (More Consistent Trees)**

    - **Bootstrap=True** uses random sampling with replacement → each tree sees slightly different data, which helps variance reduction but can miss rare but important patterns.
    - **After tuning**: `bootstrap=False` -> each tree trained on **entire dataset**, reducing sampling noise.

    This works well when data volume is not huge and we want maximum signal in each tree.

- **Higher `n_estimators` Stabilized Predictions**

    - **Before tuning**: `n_estimators=100` may not have fully averaged out randomness.
    - **After tuning**: `n_estimators=250` gave more trees -> smoother average predictions → reduced variance.


- **Tuning Reduced Bias–Variance Mismatch**

    - Before tuning : **low bias, high variance** (classic overfit).
    - After tuning : **slightly higher bias, much lower variance**, which is exactly what improves performance on unseen data.

---

Without tuning, models tend to memorize training data.

## EXTREME GRADIENT BOOSTING

**Model Setup**

| Parameter                | Before Tuning    | After Tuning               |
| ------------------------ | ---------------- | -------------------------- |
| `objective`              | `reg:tweedie`    | `reg:tweedie`              |
| `tweedie_variance_power` | default (1.5)    | 1.1                        |
| `n_estimators`           | default (100)    | 200                        |
| `max_depth`              | default (6)      | 8                          |
| `eval_metric`            | default (`rmse`) | `logloss` (for robustness) |
| `learning_rate`          | default (0.3)    | 0.2                        |
| `reg_alpha`              | 0                | 0.1                        |
| `reg_lambda`             | 1                | 1                          |
| `subsample`              | 1.0              | 0.8                        |
| `min_child_weight`       | 1                | 10                         |
| `colsample_bytree`       | 1.0              | 0.9                        |

---


**Model Scores**

| Metric       | Before Tuning | After Tuning |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.821         | **0.992**    |
| **Test R²**  | 0.375         | **0.461**    |

---

**Impact of Feature Engineering**

| Metric       | Before FE | After FE |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.990         | **0.992**    |
| **Test R²**  | 0.412        | **0.461**    |

---

**Impact of Pipeline Choice**

| Metric       | Pipeline Try 2 | Pipeline Try 1 |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.992         | **0.992**    |
| **Test R²**  | 0.405       | **0.461**    |

---

**Interpretation**

Test R² increased from 0.375 → 0.461: A solid boost in performance (+23% relative gain in explained variance).

Train R² improved massively, indicating the model is learning more complex patterns, but still generalizing decently.

Feature Engineering had a decent impact as the Test R² improved from 0.41 to 0.46

Choice of Pipeline also lead to deviation in results as the pipeline with uniform handling of categorical variables (Pipeline Try 1 - TargetEncoder for all) performed better than a heuristic based handling of categorical variables (Pipeline Try 2 - OneHot + Target)

---
**Fine tuning the parameters helped boost the score**

Reasons:

- **Tweedie Variance Power Adjustment Improved Loss Fit**

    - **Before tuning**: Default `tweedie_variance_power=1.5` may not match the actual distribution of your target (likely skewed but not exactly 1.5).
    - **After tuning**: Setting `1.1` shifts the variance closer to **Poisson-like behavior** (but still allowing continuous positive values), making the objective better aligned with your data distribution.
      
    This reduces bias from a mismatch in loss function.


- **Deeper Trees Captured More Interactions**

    - **Before tuning**: `max_depth=6` limits splits per tree -> model may miss deeper non-linear interactions.
    - **After tuning**: `max_depth=8` allows capturing richer patterns without becoming too deep (avoiding overfit seen in RF with extreme depths).
      
    This is especially useful with your engineered features (`engagement_score`, `deviceType_browser`), which likely interact.


- **Learning Rate + More Trees = Smoother Learning**

    - **Before tuning**: `learning_rate=0.3` (default) is aggressive, risks overshooting optimal weights.
    - **After tuning**: Lowering to `0.2` but doubling `n_estimators` to 200 lets the model take **smaller, more precise steps**, reducing variance.


- **Regularization Controlled Overfitting**

    - **Before tuning**: No L1 (`reg_alpha=0`) meant all features could contribute, increasing noise risk.
    - **After tuning**: `reg_alpha=0.1` prunes less useful features (sparse solution), while `reg_lambda=1` keeps L2 regularization stable.
    
    This discourages over-complex trees and improves generalization.



- **Data + Feature Sampling Added Diversity**

    - **Before tuning**: `subsample=1.0` and `colsample_bytree=1.0` meant all trees see all data and features -> trees become highly correlated.
    - **After tuning**: `subsample=0.8` and `colsample_bytree=0.9` inject randomness -> reduces variance in final predictions.
    


- **Higher `min_child_weight` Prevented Overfitting on Rare Patterns**

    - **Before tuning**: `min_child_weight=1` allows splits on very small sample groups -> fits noise.
    - **After tuning**: `min_child_weight=10` prevents splits unless nodes have more weight -> trees focus on **statistically significant splits** only.

---

## LIGHT GRADIENT BOOSTING


**Model Setup**

| Parameter                | Before Tuning | After Tuning |
| ------------------------ | ------------- | ------------ |
| `objective`              | `tweedie`     | `tweedie`    |
| `tweedie_variance_power` | default (1.5) | 1.1          |
| `learning_rate`          | default (0.1) | 0.1          |
| `n_estimators`           | default (100) | 200          |
| `subsample`              | default (1.0) | 0.8          |
| `num_leaves`             | default (31)  | 63           |
| `min_child_samples`      | default (20)  | 10           |

---


**Model Scores**

| Metric       | Before Tuning | After Tuning |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.632         | **0.944**    |
| **Test R²**  | 0.312         | **0.441**    |

---

**Impact Of Feature Engineering**

| Metric       | Before Tuning | After Tuning |
| ------------ | ------------- | ------------ |
| **Train R²** | 0.937         | **0.944**    |
| **Test R²**  | 0.421         | **0.441**    |

---

**Impact Of Pipeline Choice**

| Metric       | Pipeline Try 2 | Pipeline try 1 |
| ------------ | ------------- | ------------ |
| **Train R²** | **0.947**         | 0.944    |
| **Test R²**  | 0.424         | **0.441**    |

---
**Interpretation**

Test R² improved from 0.31 -> 0.44, a significant gain of ~42% in explained variance.

Train R² rose to 0.94, indicating that the model is fitting complex patterns far more effectively.

---
**Fine Tuning had a decent impact in improving R2 score**

Reasons:

- **Tweedie Variance Power Matched Target Distribution**

    - **Before tuning**: Default `tweedie_variance_power=1.5` may have been too skewed toward Gamma-like behavior.
    - **After tuning**: Setting to `1.1` moves closer to Poisson-like structure, better reflecting your target’s distribution (right-skewed but not heavy-tailed).
      
    This alignment improved bias in predictions.
  

- **More Leaves Increased Model Expressiveness**

    - **Before tuning**: `num_leaves=31` limited model complexity.
    - **After tuning**: `num_leaves=63` allowed more **splits per tree**, helping LightGBM model subtle feature interactions (like `deviceType_browser × engagement_score`).
      
     Since we also lowered `min_child_samples`, these leaves are filled with enough data to avoid extreme overfitting.



- **Lower `min_child_samples` Allowed Capturing Rare but Important Patterns**

    - **Before tuning**: `min_child_samples=20` prevented small leaves, possibly missing narrow but important segments.
    - **After tuning**: `min_child_samples=10` allowed more granular splits -> beneficial for **categorical combinations** (like specific device-browser groups or geo-medium pairs).



- **Subsampling Introduced Tree Diversity**

    - **Before tuning**: `subsample=1.0` meant every tree saw the same data, increasing tree correlation.
    - **After tuning**: `subsample=0.8` injected randomness -> boosted generalization by reducing variance.


- **Doubling Trees Stabilized Predictions**

    - **Before tuning**: `n_estimators=100` might not fully converge.
    - **After tuning**: `n_estimators=200` gave enough iterations to refine splits, especially with slightly more leaves.
    
    The paired `learning_rate=0.1` (unchanged but leveraged better by more trees) balanced bias and variance.
---


Feature Engineering had a minute impact as the Test R² improved from 0.42 to 0.44

Choice of Pipeline also lead to deviation in results as the pipeline with uniform handling of categorical variables (Pipeline Try 1 - TargetEncoder for all) performed better than a heuristic based handling of categorical variables (Pipeline Try 2 - OneHot + Target)

The large gap between train (0.94) and test (0.44) suggests mild overfitting. More finer tuning or feature engineering/selection neede