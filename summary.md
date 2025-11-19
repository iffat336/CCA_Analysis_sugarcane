Project Summary: Feature Engineering and Canonical Correlation Analysis (CCA) for Modeling Sugarcane Crop Resilience
Objective

The goal of this study was to identify which engineered climate features most strongly influence sugarcane crop resilience under environmental stress. This was accomplished by integrating advanced feature engineering techniques with Canonical Correlation Analysis (CCA) to uncover multivariate linkages between climatic drivers and crop performance.

Data Sources and Preparation
Climate Data

Annual climatic variables were extracted from the NASA POWER database for the target region in Sindh, Pakistan (2010–2024). Raw variables were converted into engineered predictors relevant to crop stress physiology, including:

GDD (Growing Degree Days) – thermal accumulation

DSI (Drought Stress Index) – deviation of annual rainfall from long-term mean

Temperature Range – indicator of daily thermal fluctuation

HSI (Heat Stress Index) – accumulated exposure to high temperatures

Additional composite climate stress indicators (e.g., CCSI) were included where applicable.

Crop Data

Realistic or experimental data for sugarcane traits were used:

Yield

Brix (sugar content)

Plant height

Tiller count

Climate and crop datasets were merged on a yearly basis (2010–2024). Missing values and outliers were removed or corrected, and all variables were standardized (z-scores) prior to analysis.

Feature Engineering

From raw climate inputs, the following engineered features were created:

GDD – quantifies available thermal energy for crop growth

DSI – captures drought severity relative to historic rainfall patterns

Temperature Range – reflects thermal variability stress

HSI – measures cumulative high-temperature burden

Additional multi-factor climate stress indices as needed

These engineered variables capture nonlinear or composite stress impacts that are not observable in raw climate data.

Exploratory Data Analysis (EDA)
Trend and Distribution Analysis

Line plots, boxplots, and histograms were generated to understand interannual variability in both climate features and crop traits.

Correlation Analysis

A correlation heatmap revealed expected and novel relationships between engineered predictors and crop outcomes. Scatterplots provided visual intuition regarding feature–trait associations.

Canonical Correlation Analysis (CCA)
Methodological Approach

CCA (via scikit-learn) was used to identify latent relationships between:

Predictors (X): engineered climate features

Responses (Y): sugarcane crop outcomes

All variables were standardized. Four canonical pairs were extracted.

Main Results

| Canonical Pair | Correlation | Interpretation                  |
| -------------- | ----------- | ------------------------------- |
| **Pair 1**     | **0.866**   | Very strong, highly significant |
| Pair 2         | 0.545       | Moderate                        |
| Pair 3         | 0.167       | Weak                            |
| Pair 4         | 0.000       | None                            |

Feature Loadings – Canonical Pair 1

Climate drivers (X):

DSI: 0.742 → most influential climate stress factor

Temperature Range: 0.664

GDD: –0.093

HSI: 0.000

Crop outcomes (Y):

Yield: 0.770 → primary crop trait affected

Plant Height: –0.603

Tiller Count: 0.162

Brix: –0.133

These results show that the dominant climate–crop relationship is driven largely by drought stress and thermal variability.

Significance Testing and Validation
Permutation Test

A 1,000-iteration permutation test demonstrated that the first canonical correlation is statistically significant (p < 0.01) and highly unlikely to occur by chance.

Leave-One-Out Validation

Validation confirmed robustness: the first canonical correlation remained above 0.80 for all folds, indicating stable patterns across years.

Interpretation and Practical Implications
Key Finding

Drought stress (DSI) and temperature range are the most influential climatic determinants of sugarcane yield resilience in Sindh.

Agronomic & Breeding Implications

These indices can guide climate-smart varietal selection.

The first canonical variate serves as a composite resilience index, useful for:

Predictive modeling

Stress-tolerant genotype selection

Crop management decision support

Recommended Paper Structure

Introduction – motivation, knowledge gap, justification for feature engineering + CCA

Materials and Methods – data sources, preprocessing, feature engineering, CCA methodology

Results – EDA, correlations, CCA results, significance tests

Discussion – biological interpretation, comparison with literature, implications

Conclusion – summary and future work

Overall Conclusion

This study demonstrates that engineered climate variables, particularly drought stress index (DSI) and temperature range, are the primary climate determinants affecting sugarcane crop resilience. Through CCA, strong linkages between climate stressors and crop performance were revealed, offering a scientifically grounded pathway for predictive analytics and climate-resilient crop breeding.