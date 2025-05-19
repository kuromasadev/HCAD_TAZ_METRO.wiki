# Correlation between baseline HCAD attributes 

Without adding any demographic overlays, modeling studies the correlation between assessed value, year improved, acreage and market area and any categorical feature coming out of the appraisal district dataset. 

Without reclassifying or regrouping the state class codes into more ESRI-compatible land uses, two main categories are highlighted due to their causal nature to transit services: Housing and Commercial. 

![Land_Housing_Value](https://github.com/user-attachments/assets/88859971-58f9-4321-8252-86780029d462)

![Land_Commercial_Value](https://github.com/user-attachments/assets/4743a5e2-9b26-4c67-8170-b42f103e40c9)

## M1 - M2 Linear Regression Models 

### Run 01

- Dependent Variable: tot_appr_val
- Only ~5.1% of the variation in appraised value is explained by property class alone.
- The model is statistically significant overall.
- R² was low → Property class alone is not a strong predictor of value
- Jarque-Bera test and skew = 7.3 → distribution is heavily non-normal

### Run 02

- Model now explains 28.1% of the variance in assessed values.
- Each year older decreases log value by ~1% (statistically significant, p = 0.019)
- Each additional acre increases log value by ~24% (strongest continuous predictor)

##### M1-M2 Correlation Matrix 
![Land_Model_var_matrix](https://github.com/user-attachments/assets/0ef5c23b-6f69-4605-b325-432ade4da80f)

##### Log Summaries 

![Land_Model_AvF_comp](https://github.com/user-attachments/assets/0ac8b5b8-ce87-43ab-909e-0f12d77b16d6)

![Land_Model_RvF_comp](https://github.com/user-attachments/assets/55d9099f-04bc-496d-8f54-16a7d5973420)

## M3 Random Forest Model 

 
