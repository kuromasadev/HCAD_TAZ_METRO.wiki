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

## Metrics to Tract across Samplings

**Validation of stability**: Assessing how consistent the distributions or statistics are across batches, ultimately holding the confidence of the statement:

_"This is the typical snapshot of METRO Service for Harris County"_

**Averaging to reduce variance**: Reducing the effect of outliers or random variation in any single sample. This takes into consideration the large amount of parcels set as easements, non taxable and non-transit trip generating land.



