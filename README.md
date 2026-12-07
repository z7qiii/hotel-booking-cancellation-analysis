# Hotel Booking Cancellation Analysis

Exploratory data analysis and predictive modelling of **119,390 real hotel bookings** to find out what drives cancellations, and whether they can be predicted at the time of booking.

Group project for *WQF7004 Data Analytics in Artificial Intelligence* (Universiti Malaya, 2026).

## Problem

About **1 in 4 bookings is cancelled** (27.5% after cleaning). Cancelled rooms often go unsold and distort demand forecasts. This project identifies the factors that separate cancelled bookings from honoured ones and turns them into business recommendations.

## Dataset

*Hotel Booking Demand*: booking records from one City Hotel and one Resort Hotel in Portugal, July 2015 – August 2017 (32 features).

> Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

The raw file is included at [data/hotel_bookings.csv](data/hotel_bookings.csv).

## Approach

| Part | Content |
|---|---|
| 1. Dataset understanding | Feature dictionary and data-quality audit (missing values, ~32k duplicates, invalid rows, hidden `Undefined` categories, leakage columns) |
| 2. Preprocessing | Imputation, de-duplication, consistency fixes, IQR outlier capping, ordinal / one-hot / label / frequency encoding, standardization |
| 3. EDA | Univariate, bivariate, categorical, temporal (seasonality) and segmentation analysis |
| 4. Predictive modelling | Logistic Regression vs Random Forest on leakage-free features, with feature importance |
| 5. Insights | Key findings, anomalies, risk profiles, business recommendations and limitations |

## Key Findings

- **Lead time is the strongest driver.** Cancelled bookings have a median lead time of 80 days compared with 38 days for honoured ones.
- **Commitment signals predict arrival.** Bookings with a parking request had a 0% cancellation rate. With 4 or more special requests, the rate falls to about 11%.
- **Channel and loyalty matter.** Online travel-agent bookings cancel 35.4% of the time, against about 12–15% for Direct and Corporate bookings. Repeat guests cancel only 7.7%.
- **Seasonality.** Cancellations peak in summer (May–August, about 30–32%). The Resort Hotel is far more seasonal than the City Hotel.
- **Anomaly.** "Non Refund" bookings cancel 94.7% of the time. They are a small group (1.2% of bookings), 95% from Portugal and mostly group or offline-agent bookings. This points to a block-booking practice rather than normal guest behaviour.

![Cancellation rate by category](figures/cancellation_by_category.png)

![Seasonality](figures/seasonality.png)

## Model Results

Results on a held-out, stratified 20% test set. Columns that leak the outcome (`reservation_status`, `assigned_room_type`, `booking_changes`) were excluded.

| Model | Accuracy | ROC-AUC | Recall (Cancelled) |
|---|---|---|---|
| Logistic Regression | 78.3% | 0.824 | 0.43 |
| **Random Forest** | **85.0%** | **0.913** | **0.67** |

The Random Forest's feature importances match the EDA findings: lead time, special requests, parking requests, market segment and deposit type all rank among the top predictors.

![Model evaluation](figures/model_evaluation.png)

![Feature importance](figures/feature_importance.png)

## How to Run

```bash
git clone https://github.com/z7qiii/hotel-booking-cancellation-analysis.git
cd hotel-booking-cancellation-analysis
pip install -r requirements.txt
jupyter notebook hotel_booking_cancellation_analysis.ipynb
```

Run the notebook top to bottom. Part 2 writes two intermediate files to `data/`, which Parts 3 and 4 then load.

## Repository Structure

```
├── hotel_booking_cancellation_analysis.ipynb   # full analysis (with outputs)
├── data/
│   └── hotel_bookings.csv                      # raw dataset
├── figures/                                    # key charts used in this README
├── requirements.txt
└── README.md
```

## Authors

| Member | Main contributions |
|---|---|
| **Zayed Yasir Mayoof** | Dataset understanding; categorical, temporal & segmentation EDA; predictive modelling; insights & recommendations |
| **Taha Mohammed Al-Hariri** | Dataset understanding; data preprocessing; numerical-feature EDA; insights & recommendations |
