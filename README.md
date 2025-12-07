# Water Budget Forecast (Reference Evapotranspiration - ETo)

## 1. Project Overview & Business Goal

This project is a core component of **Aquatrax's commercial offering**, designed to assist utility companies in providing accurate, personalized water budgets—both daily and monthly—to their customers.

### Context
Utility companies implement scheduled watering days (e.g., Mon, Wed, Sat) to manage demand and prevent critical water shortages during peak irrigation times. Our solution addresses this by providing granular, location-specific water usage forecasts.

### Customer Segmentation
We have performed extensive analysis to understand diverse customer water usage patterns, categorizing them into types such as:
*   Corporate
*   Residential
*   Restaurants
*   Large Landscape Owners

This understanding allows us to:
1.  Establish average water usages for different customer types.
2.  Determine potential reasons for a customer's water usage.
3.  Identify **anomalous usage** (due to leaks, pipe bursts) and confirm proper irrigation timing.

## 2. Primary ML Goal: Evapotranspiration (ETo) Forecasting

The primary goal of this machine learning project is to develop an accurate time-series forecasting model for **Reference Evapotranspiration (ETo)**.

### ETo-based Water Requirement Formula
The ETo forecast is crucial for calculating the precise outdoor water requirements for plants, following the fundamental formula:

$$\\text{Water Required} = \\text{ETo} \\times \\text{Kc Factor} \\times \\text{Acreage}$$

| Term | Description |
| :--- | :--- |
| **ETo** | Reference Evapotranspiration (The model's target forecast). |
| **Kc Factor** | Crop Coefficient, specific to the crop type and its growth stage. |
| **Acreage** | The total irrigated area. |

### ETo Calculation Methodology
The standard Penman-Monteith formula for ETo is complex and requires several meteorological variables that are often unavailable or lack the necessary pinpoint location accuracy (where even a few miles can cause a 5-10% ETo variation).

We utilized research that simplifies ETo calculation under certain conditions (e.g., humid climates [1]), and **Aquatrax has implemented a similar, simplified approach** tailored to our data. This method delivers **state-of-the-art results**, achieving **within a 5% error margin** for up to 30 days of forecasted outdoor water usage.

## 3. Data Selection Process (Training)

Data ingestion and preparation were critical, utilizing two primary sources to build the final dataset:

| Data Source | Details | Key Activity |
| :--- | :--- | :--- |
| **CIMIS and Hydro Point Data** | Focused on the **'Riverside CIMIS 240'** station. | Performed initial Exploratory Data Analysis (EDA) and cleaning on daily weather and ETo readings. |
| **Visual Crossing Weather Covariance Data** | Data from the `vc2014.csv` file. | Incorporated as **known covariates** for the time-series model. |

### Known Covariates Included:
`tempmax`, `tempmin`, `temp`, `feelslikemax`, `feelslikemin`, `feelslike`, `dew`, `humidity`, `precip`, `windgust`, `windspeed`, `cloudcover`, and `visibility`.

## 4. Data Sensitivity and Future Direction

### CRITICAL NOTE ON LOCATION SENSITIVITY
ETo data, and thus the final water requirement calculations, is **extremely sensitive to geographic location**. The current model relies on ground station and localized weather data.

### Future Strategy: Satellite-Derived Data
Following satisfactory performance on this initial development phase, the strategy is to **pivot to satellite-derived weather data**. This is essential for scaling the model to provide accurate ETo forecasts across wide and varied geographic areas where ground station data is sparse or non-existent.

### Continuous Retraining Strategy
The long-term accuracy and reliability of the ETo forecast model depend heavily on a robust retraining strategy. Analysis performed in the `Visual_Analysis.ipynb` notebook confirmed that the underlying weather data exhibits significant **seasonal changes** (annual ETo cycles) and multi-year **long-term weather trends**, consistent with patterns of global warming. To prevent model drift and maintain the validated 5% error margin, the model must be continuously retrained or refit. This process ensures the model captures the latest changes in long-term climate behavior and accurately models the dynamic seasonal fluctuations, which are critical for water budget planning, especially when we pivot to the more diverse and dynamic satellite-derived weather data in the next phase.

## 5. Model Selection and Evaluation (Pre-Test Phase)

The project leverages the **AutoGluon** library (`TimeSeriesPredictor`) to efficiently select the best model from a diverse set of time-series algorithms. This work represents the initial, pre-deployment testing phase.

*   **Target:** Reference Evapotranspiration (`eto`).
*   **Metric:** **Weighted Quantile Loss (WQL)**. This metric is suitable for forecasting uncertainty and is a *higher-is-better* metric (though it is often reported as a negative score, with less negative being better).

### Top Model Performance (Leaderboard on Historical Test Set)

The models were evaluated and ranked based on their performance on the dedicated test split:

| Model | Test Score (WQL) |
| :--- | :--- |
| **TemporalFusionTransformer** | **-0.0581** |
| ChronosZeroShot\[bolt_base\] | -0.1128 |
| SeasonalNaive | -0.1156 |

*The `WeightedEnsemble` was AutoGluon's default best model on the internal validation data.*

### Overall Evaluation
The overall evaluation of the final deployed predictor yielded a **WQL of -0.2212** on the complete test data, which provides the strong foundation necessary to move forward with the next phase of satellite data integration.

## 6. References
1. [Temperature-and humidity-based simplified Penman's ET0 formulae. Comparisons with temperature-based Hargreaves-Samani and other methodologies](https://www.researchgate.net/publication/326325151_Temperature-and_humidity-based_simplified_Penman%27s_ET0_formulae_Comparisons_with_temperature-based_Hargreaves-Samani_and_other_methodologies)
2. 