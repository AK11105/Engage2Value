# Visualization Insights

## Bar Plots Of Categorical Features

- Chrome is the most used `browswer` (~70% users) followed by Safari, Firefox and Internet Explorer
- All regions in `geocluster` are approximately equally represented
- google is the most dominant `trafficSource` followed by direct traffic and youtube
- Windows and Mac are the most used OS (~30% each) followed by Android, iOS and Linux
- More than half the users are from North America, followed by long tail of almost equal representation for others in `geoNetwork.subcontinent`
- Most of the traffic (`trafficsource.medium`) is organic, followed by (none) which is a representation for direct traffic, followed by referral based traffic
- In North America, most of user representation is from USA, followed by India, closely followed by rest
- Most of the devices from which this data was captured were Desktops, followed by Mobile and a small proportion use tablets (`deviceType`)
- `userChannel` was dominated by Organic Search (~33%), followed by Referral, Social and Direct Channels

*Out of the scarce info available in the dataset for these columns*

The insights are as follows

- Most of the `trafficSource.adcontent` arises from Google Merchandise Store and Google Merchandise Collection
- Most of the traffic source is generated organically as `trafficSource.keyword` is dominated by (not provided) which is done due to privacy restrictions
- The ads were mostly displayed at the top, followed by on the side (`trafficSource.adwordsClickInfo.slot`)
- From `trafficsource.campaign`, most of the traffic was sourced organically, or direct traffic or referral as proven by other columns as here, most of the data is (not set) which is indicative of organic/direct/referral based traffic
- Most ads appeared on google search result, followed by Google Display Network (GDN).
- Almost half of the referral visits were to the home page of the website, followed by yt/about in `trafficSource.referralPath`

## Histograms Of Numerical Features

- `PurchaseValue` follows a highly skewed zero-inflated distribution with majority zeros and remaining, very high values.
- `gclIdpresent` is clearly a binary feature indicating whether a Google Click Identifier (GCLID) was present for the session.
- `sessionNumber`shows big spike near log1p(1) indicating most users are in their first session, Some users return for multiple sessions (2nd, 3rd, etc.), but the frequency drops sharply.
- `trafficSource.adwords.ClickInfo.page` shows spike near log1p(1) indicating Most ad clicks came from page 1 of Google Ads results, Very few clicks came from ads displayed on pages 2, 3, etc.
- Most sessions have only 1 `pageView`. Sessions with more page views are less frequent. A few sessions have a very high number of page views (likely heavy browsing, bots, or very engaged users). [Heavily Right Skewed]
- `totalHits`, Similar shape to pageViews, but totalHits can be higher because it counts all hit types. Most sessions have very few hits (spike at low values).
A few sessions have extremely high hits (could be highly interactive sessions or spam/bot traffic). [Heavily Right Skewed]

## Box Plots

- **`geocluster`**

**Observation:** All regions (Region_1 to Region_5) have similar purchase means (~ 11–14M) and outlier percentages (~ 11–12%).

**Insight:** No strong geographic cluster differentiation in purchase value. This suggests geoCluster is not a strong predictor of purchase differences.

---

- *`trafficSource.adwordsClickInfo.slot`*

**Observation:**

    - Top slot mean: ~97M

    - RHS (Right-hand side) mean: ~73M

RHS has slightly more outliers (14.3% vs 11.1%).

**Insight:** Ads in the Top slot outperform RHS in purchase value, which is consistent with better visibility and CTR.

---

- **`geoNetwork.networkDomain`**

**Observation:**

    - Means across domains are close (~12–13M).
    
    - Outlier percentages ~11–12%.

**Insight:** Network domain doesn’t create large variation in purchase value.

---

- *`os`*

**Observation:**

    - Windows and Macintosh have higher means (~17M).
    
    - Mobile OS (iOS, Android) have lower means (~4–9M).

**Insight:** Desktop users spend more than mobile users — consistent with typical e‑commerce patterns.

---

- **`trafficSource.medium`**

**Observation:**

    - (none) and organic have high means (~13–14M).
    
    - cpm lowest mean (~6M) with highest outlier %.

**Insight:** Organic and direct traffic produce higher-value purchases. CPM (display ads) underperforms in revenue efficiency.

---

- **`trafficSource.adwordsClickInfo.adNetworkType`**

**Observation:**

    - Google Search mean: ~97M
    
    - Content mean: ~25M

**Insight:** Search ads massively outperform content network in purchase value, which is expected because search intent is stronger.

---

- **`deviceType`**

**Observation:**

    - Desktop mean: ~13.5M
    
    - Mobile mean: ~5.7M
    
    - Tablet mean: ~5.6M

**Insight:** Desktop users purchase more on average; mobile/tablet have lower spend.

---

- **`userChannel`**

**Observation:**

    - Direct channel mean highest (~19M).
    
    - Display lowest (~6.3M) with high outlier %.

**Insight:** Direct visitors are most valuable (brand-aware or loyal customers). Display channel less effective for high-value conversions.

---

- **`geoNetwork.continent`**

**Observation:**

    - Africa mean highest (~102M) but likely low sample size (0% outliers → caution).
    
    - Americas, Asia, Europe cluster around 9–14M.

**Insight:** Africa value may be anomaly/sample bias. Otherwise, continent differences are small.

---

- **`device.isMobile`**

**Observation:**

    - False (non-mobile) mean: ~13.5M
    
    - True (mobile) mean: ~5.7M

**Insight:** Non-mobile devices consistently drive higher purchase values — same trend as deviceType.


---
**Overall Patterns**

*Top Predictors of High Purchase Value:*

- Device type (Desktop > Mobile)

- Ad slot (Top > RHS)

- Ad network type (Search > Content)

- Traffic medium (Direct/Organic > Paid CPM/Display)

*Less impactful:* geoCluster, networkDomain, continent (except possible anomalies).


## Correlation HeatMap

---

- **purchaseValue correlations**

* **Highest correlations:**

  * `totalHits` → \~0.25
  * `pageViews` → \~0.25
  * `sessionNumber` → \~0.23
* **Insight:**

  * Higher **engagement metrics (hits, page views)** are weakly correlated with higher purchase value.
  * Correlation is low, suggesting purchase value depends more on categorical factors (device, channel, slot) than raw counts.

---

- **Strong internal correlations (engagement metrics)**

* **`totalHits` ↔ `pageViews`** → \~0.99

  * These are essentially measuring similar user engagement (pageViews is a subset of totalHits).
* **`sessionId` ↔ `date` ↔ `sessionStart`** → \~0.91

  * These are session-identifying fields, not useful predictors.

---

- **gclIdPresent**

* Correlation with purchaseValue → \~-0.01 (negligible).
* Insight: The presence of a GCLID alone doesn’t correlate strongly with purchase value — **ad clicks alone don’t guarantee high purchase value**.

---

- **sessionNumber**

* Correlation with purchaseValue → \~0.23.
* Insight: **Returning sessions tend to have slightly higher purchase value** than first sessions.

---

- **totals.bounces**

* Correlation with purchaseValue → \~-0.01 (negligible).
* Insight: Bounce rate is not a strong differentiator for purchase value in this dataset.

---

**Key Takeaways from Correlation**

* **High correlations (feature redundancy):**

  * `totalHits` and `pageViews` are almost perfectly correlated → can drop one for modeling.
  * `sessionId`, `date`, and `sessionStart` are highly correlated and not predictive of purchase value.
* **Low correlations with purchaseValue** → Indicates categorical features (seen in your box plots) are **more influential** than numerical features alone.

---

## Time Series Analysis
---

- **Monthly Date Distribution (Jul 2016 – Apr 2018)**

* **Peak activity** occurred around **Oct–Nov 2016** and **Apr 2017**.
* There is a **gradual decline** in activity after mid-2017, with **2018 showing consistently low counts**.
* Possible reasons:

  * Reduced customer engagement
  * Seasonal or promotional spikes in 2016–17 that weren’t repeated
  * External factors (market, competition, policy changes)

---

- **Average Purchase Value by Month**

* Purchase values **peak around Apr 2017** (aligns with activity peak).
* **Strong correlation** between activity level and purchase value, but purchase value **drops more sharply in late 2017**.
* 2018 values stabilize at a **lower plateau**.
* Possible interpretations:

  * High-value customers were more active in 2016–17.
  * Fewer big-ticket purchases after mid-2017.
  * Campaigns/promotions driving high-value purchases might have ended.

---

- **Average Purchase Value by Hour of Day**

* **Lowest purchase values** occur between **06:00–11:00**.
* **Sharp increase** starts around **13:00**, peaking between **15:00–20:00**.
* **Evening (15:00–20:00)** has the **highest transaction values**.
* Possible reasons:

  * Customers shop more in afternoon/evening hours.
  * Targeted marketing or offers could perform better in these high-value hours.

---