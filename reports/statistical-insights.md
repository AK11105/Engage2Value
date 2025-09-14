# Statistical Insights

**All Analysis Done with NO Preprocessing**

- **116203** datapoints & **52** features (label included)
- **Column Data Types :** object (37), int64 (9), float64 (5), bool (1)

- **Missing Data Analysis**
    - trafficSource.isTrueDirect : 73133 ; Unique Values : [True, Nan]
    - trafficSource.keyword : 71861 ; Unique Values : [Nan, 'Not Provided', etc...]
    - trafficSource.referralPath : 73309 ; Unique Values : [Nan, etc...]
    - totals.bounces : 68875 ; Unique Values : [Nan, 1]

  - **Columns with more than 100K+ missing values : (Best Option to Handle These : ELIMINATION)**
    - trafficSource.adContent
    - trafficSource.adwordsClickInfo.slot
    - trafficSource.adwordsClickInfo.isVideoAd
    - trafficSource.adwordsClickInfo.adNetworkType
    - trafficSource.adwordsClickInfo.page
  - **Columns with ambigous data that is not Nan :  (Best Option to Handle These : Convert to NA & IMPUTE if less OR ELIMINATE**
    - device.screenResolution : not available in demo dataset (116023 instances)
    - device.mobileDeviceBranding : not available in demo dataset (116023 instances)
    - device.mobileInputSelector : not available in demo dataset (116023 instances)
    - device.mobileDeviceMarketingName : not available in demo dataset (116023 instances)
    - device.operatingSystemVersion : not available in demo dataset (116023 instances)
    - device.flashVersion : not available in demo dataset (116023 instances)
    - geoNetwork.region : not available in demo dataset, (not set) (60138 & 2806 instances respectively)
    - geoNetwork.networkLocation : not available in demo dataset (116023 instances)
    - browserMajor : not available in demo dataset (116023 instances)
    - device.browserSize : not available in demo dataset (116023 instances)
    - geoNetwork.city : not available in demo dataset, (not set) (60138 & 3603 instances respectively)
    - geoNetwork.metro : not available in demo dataset, (not set) (60138 & 21641 instances respectively)
    - device.mobileDeviceModel : not available in demo dataset (116023 instances)
    - device.language : not available in demo dataset (116023 instances)
    - device.browserVersion : not available in demo dataset (116023 instances)
    - device.screenColors : not available in demo dataset (116023 instances)
    - trafficSource.keyword : (not provided) (39066 instances)
    - browser : (not set) (1 instance)
    - trafficSource.campaign : (not set) (110280 instances)
    - trafficSource : (not set) (4 instances)
    - os : (not set) (565 instances)
    - geoNetwork.subContinent : (not set) (136 instances)
    - trafficSource.medium : (not set) (10 instances)
    - locationCountry : (not set) (136 instances)
    - geoNetwork.continent : (not set) (136 instances)
- **Columns with only 1 unique value : These will have zero Variance and hence won't contribute to ML model**
  - trafficSource.isTrueDirect
  - device.screenResolution
  - screenSize
  - device.mobileDeviceBranding
  - device.mobileInputSelector
  - device.mobileDeviceMarketingName
  - device.operatingSystemVersion
  - device.flashVersion
  - totals.visits
  - geoNetwork.networkLocation
  - trafficSource.adwordsClickInfo.isVideoAd
  - browserMajor
  - device.browserSize
  - socialEngagementType
  - locationZone
  - device.mobileDeviceModel
  - totals.bounces
  - device.language
  - device.browserVersion
  - device.screenColors
  - new_visits

- **Columns that need other preprocessing other than missing value handling**
  - date : format currently is interger YYYYMMDD ==> needs to be parsed into datetime format
  - Remove Identifier Info as they don't inherently have any predictive power and are unique in each case
    - userId
    - sessionId

- **Handling Non Numerical Data : 1 Unique Value : DROP ; <(10-15) Unique Value : ONEHOT/LABEL ; Rest : FREQUENCY/TARGET**
  - trafficSource.isTrueDirect : 1
  - browser : 34
  - device.screenResolution : 1
  - trafficSource.adContent : 53
  - trafficSource.keyword : 566
  - screenSize : 1
  - geoCluster : 5
  - trafficSource.adwordsClickInfo.slot : 3
  - device.mobileDeviceBranding : 1
  - device.mobileInputSelector : 1
  - trafficSource.campaign : 28
  - device.mobileDeviceMarketingName : 1
  - geoNetwork.networkDomain : 3
  - device.operatingSystemVersion : 1
  - device.flashVersion : 1
  - geoNetwork.region : 388
  - trafficSource : 161
  - geoNetwork.networkLocation : 1
  - os : 18
  - geoNetwork.subContinent : 23
  - trafficSource.medium : 7
  - trafficSource.adwordsClickInfo.isVideoAd : 1
  - browserMajor : 1
  - locationCountry : 193
  - device.browserSize : 1
  - trafficSource.adwordsClickInfo.adNetworkType : 2
  - socialEngagementType : 1
  - geoNetwork.city : 695
  - geoNetwork.metro : 104
  - device.mobileDeviceModel : 1
  - trafficSource.referralPath : 941
  - device.language : 1
  - deviceType : 3
  - userChannel : 8
  - device.browserVersion : 1
  - device.screenColors : 1
  - geoNetwork.continent : 6
  - device.isMobile : 2

- **Numerical Features in detail using .describe()**

| Statistic | purchaseValue | userId | gclIdPresent | sessionNumber | totals.visits | sessionId | trafficSource.adwordsClickInfo.page | pageViews | locationZone | totals.bounces | date | totalHits | sessionStart | new_visits |
|-----------|---------------|--------|--------------|----------------|----------------|-----------|--------------------------------------|-----------|---------------|-----------------|------|------------|---------------|-------------|
| count     | 1.160230e+05  | 116023.000000 | 116023.000000 | 116023.000000 | 116023.0 | 1.160230e+05 | 4281.000000 | 116015.000000 | 116023.0 | 47148.0 | 1.160230e+05 | 116023.000000 | 1.160230e+05 | 80518.0 |
| mean      | 2.656393e+07  | 61094.356231 | 0.037019 | 2.691311 | 1.0 | 1.493429e+09 | 1.019622 | 8.412352 | 8.0 | 1.0 | 2.016860e+07 | 10.607371 | 1.493429e+09 | 1.0 |
| std       | 2.051825e+08  | 35240.756859 | 0.188808 | 10.451613 | 0.0 | 1.528798e+07 | 0.174517 | 14.344937 | 0.0 | 0.0 | 6.182322e+03 | 19.629576 | 1.528798e+07 | 0.0 |
| min       | 0.000000e+00  | 0.000000 | 0.000000 | 1.000000 | 1.0 | 1.470035e+09 | 1.000000 | 1.000000 | 8.0 | 1.0 | 2.016080e+07 | 1.000000 | 1.470035e+09 | 1.0 |
| 25%       | 0.000000e+00  | 30603.500000 | 0.000000 | 1.000000 | 1.0 | 1.480066e+09 | 1.000000 | 1.000000 | 8.0 | 1.0 | 2.016112e+07 | 1.000000 | 1.480066e+09 | 1.0 |
| 50%       | 0.000000e+00  | 61014.000000 | 0.000000 | 1.000000 | 1.0 | 1.491646e+09 | 1.000000 | 2.000000 | 8.0 | 1.0 | 2.017041e+07 | 2.000000 | 1.491646e+09 | 1.0 |
| 75%       | 0.000000e+00  | 91616.500000 | 0.000000 | 2.000000 | 1.0 | 1.505079e+09 | 1.000000 | 10.000000 | 8.0 | 1.0 | 2.017091e+07 | 12.000000 | 1.505079e+09 | 1.0 |
| max       | 2.312950e+10  | 122276.000000 | 1.000000 | 447.000000 | 1.0 | 1.525157e+09 | 5.000000 | 469.000000 | 8.0 | 1.0 | 2.018043e+07 | 500.000000 | 1.525157e+09 | 1.0 |


- **Target Variable Analysis : Highly Skewed (90K+ entries are 0)**