__# Battery Defect Root Cause Analysis__
(Formation Process – Temperature & Impedance Driven Defects)

프로젝트의 한국어 페이지 : https://www.notion.so/2-2dfdaa9f0aca80de9e8de09606cb71ce?source=copy_link

__## 1. Problem Definition__

The current defect rate in the lithium-ion battery manufacturing process is approximately 3.2%.
A sudden increase in defect rate has been observed under specific process conditions.
This project aims to identify the root causes of defect occurrence using formation process data and quality inspection results.
The final goal is to propose a preventive monitoring strategy to reduce defect rate and process cost.

__## 2. Hypothesized Cause of the Problem__

Through exploratory analysis, the primary cause of defects was hypothesized to be temperature imbalance inside formation equipment.

Key observations:
Trays processed at the corner areas of the formation rack (especially the right-side corner) show a significantly higher defect rate.
Trays located in the center of the rack show a consistently lower defect rate.
![IMPFIT Trend](figures/formation_process_defect_rate_per_location.png)
Temperature measurements reveal that:
Corner areas often operate at temperatures below 265 °C
Central areas maintain higher and more stable temperatures (270–290 °C)
These findings suggest that low-temperature conditions during formation may accelerate cell degradation, leading to higher defect probability.
![IMPFIT Trend](figures/rag_temperature_heatmap.png)

__## 3. Data Overview__

Total cells analyzed: 38,595
Total trays: 1,780
Process granularity:
Lot → Tray → Cell

Key variables:
Temperature (multiple formation stages)
OCV (OCV1, OCV2)
Impedance (PG1_IMPFIT)
Equipment position (row / column / layer)
Final quality judgment (Good / Defective)

__## 4. Methods__

To validate the hypothesis and quantify defect drivers, both statistical analysis and machine learning models were applied.

__### 4.1 Statistical Analysis__

ANOVA
Verified statistically significant defect-rate differences across equipment positions (row, column, layer)
Chi-square test
Confirmed dependency between tray position and defect occurrence
Mann–Whitney U test
Used instead of t-test due to non-normal defect-rate distributions
Spearman rank correlation
Validated monotonic trends across impedance bins:
IMPFIT ↑ → defect rate ↑
IMPFIT ↑ → temperature ↓

__### 4.2 Machine Learning Models__

Logistic Regression : Evaluated how OCV1, OCV2, and PG1_IMPFIT influence defect probability
Decision Tree & Random Forest : Identified dominant defect-driving variables
![IMPFIT Trend](figures/feature_importance_bad_good_location.png)

PG1_IMPFIT accounted for over 50% of model explanatory power

__## 5. Key Findings__

OCV1 reduces defect risk (protective factor)
OCV2 and PG1_IMPFIT significantly increase defect risk
Defective cells show:
Higher impedance distributions
Lower average formation temperatures
A critical IMPFIT threshold (~2334–2340) was identified:
Defect rate increases sharply beyond this range
![IMPFIT Trend](figures/fittedimp_and_defect_rate.png)

High-impedance, low-temperature cells are particularly vulnerable to defects
![IMPFIT Trend](figures/impedance_temperature_defect_rate.png)


__## 6. Monitoring & Improvement Proposal__

__### 6.1 Formation Temperature Monitoring__
Real-time monitoring of tray-level average temperature during late formation stages
Automatic alerts when temperature deviates from optimal range
Feedback control to adjust cooling parameters inside formation racks
![IMPFIT Trend](figures/monitoring_1.png)
6.2 Impedance-Based Early Defect Detection
Automated analysis of PG1_IMPFIT during grading
Cells exceeding the impedance threshold are flagged as early defect candidates
Enables early isolation before downstream processing
![IMPFIT Trend](figures/monitoring_2.png)

__## 7. Expected Impact__

Up to 173 hours of process time saved
(~66% reduction compared to full formation process duration)
Estimated 2.1% total process cost reduction
Shift from post-inspection defect detection to preventive process control

__## 8. Repository Structure__
├── notebook/
│   └── battery_defect_analysis.ipynb
├── figures/
│   ├── heatmaps
│   ├── boxplots
│   └── trend_plots
├── README.md

__## 9. Technologies Used__

Python (pandas, numpy, scipy, statsmodels)
scikit-learn
matplotlib / seaborn
Jupyter Notebook

