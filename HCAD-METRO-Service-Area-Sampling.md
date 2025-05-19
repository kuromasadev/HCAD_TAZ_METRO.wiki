# Approach to Proportionality within METRO Service Area 

Because HCAD contains a large database of 1.4 million parcels, many of these are within the METRO Service Area and to determine a proportional "snapshot" of service offering we need to take a sampling approach. 

### Sample Size Determination

The formula applied to determine the smallest sample size n: 

![image](https://github.com/user-attachments/assets/84dc3405-9ece-4d98-b8fd-e6e057d53272)

Where:

𝑍 = Z-score for the confidence level 

𝑝 = estimated proportion

𝐸 = margin of error 

And then adjusting for the finite population of parcel records

![image](https://github.com/user-attachments/assets/c8bd581c-4397-4eca-94af-32b3c3970aa8)

Where:

𝑁 = 1,400,000

𝑛 = initial sample size

𝑛𝑎𝑑𝑗 = corrected sample size

### Preliminary Determination 

1 batch of 1,000 records is likely to meet 95% confidence and ±5% MOE for general population distribution estimates. For more robust distribution analysis or modeling, 3 to 5 independent 1,000-record samples (i.e., 3,000–5,000 total) is likely to improve generalization and reduce overfitting when applying machine learning or deeper subgroup analysis. 

Confidence Level | ±5% MOE Sample Size | Covered by 1,000-record Sample?
-- | -- | --
95% | ~384 | Yes
98% | ~543 | Yes
99% | ~666 | Yes

## Metrics to track across Samplings

**Validation of stability**: Assessing how consistent the distributions or statistics are across batches, ultimately holding the confidence of the statement:

_"This is the typical snapshot of METRO Service for Harris County"_

**Averaging to reduce variance**: Reducing the effect of outliers or random variation in any single sample. This takes into consideration the large amount of parcels set as easements, non taxable and non-transit trip generating land.

## Collection Validation

### Randomized Samples

Independent Randomized Samples, initially set at 5, collected 500 at a time, filtering out records without geometry and skipping repeating. Each record is given a hex code, and the sample set is given an ID to prepare summaries.

Example: 

Collected 394 valid records (attempt 1)
Collected 807 valid records (attempt 2)
Collected 1210 valid records (attempt 3)

Collected 403 valid records (attempt 1)
Collected 802 valid records (attempt 2)
Collected 1220 valid records (attempt 3)

Collected 403 valid records (attempt 1)
Collected 806 valid records (attempt 2)
Collected 1217 valid records (attempt 3)

Collected 422 valid records (attempt 1)
Collected 829 valid records (attempt 2)
Collected 1242 valid records (attempt 3)

Collected 408 valid records (attempt 1)
Collected 804 valid records (attempt 2)
Collected 1198 valid records (attempt 3)

### Differences between Appraisal District Data 

Notable Observations from test 5-set samples

### GIS and Real Property Datasets 

Currency Conversion Summary, due to mismatch:

appr_val: 12174 rows processed | 610 nulls filled | original type was float64

tot_appr_val: 12174 rows processed | 8 nulls filled | original type was object

mkt_val: 12174 rows processed | 610 nulls filled | original type was float64

tot_mkt_val: 12174 rows processed | 8 nulls filled | original type was object

### Column Mismatches 

Column Mismatches Found:

HCAD_NUM vs acct_clean: 8 records do not match (0.07% of total)

state_class_y vs state_class_x: 1162 records do not match (9.54% of total)

appr_val vs tot_appr_val: 14 records do not match (0.11% of total)

mkt_val vs tot_mkt_val: 14 records do not match (0.11% of total)





