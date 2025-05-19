# Analytical Model 

A tree-based Random Forest regression model was constructed to estimate each parcel’s economic value based on land attributes alone. Key model inputs included:

* Generalized Land Use Code (LBCS)
* State Property Class Description
* Parcel Acreage
* Year of Improvement Construction

The model’s output, a predicted log-transformed appraised value, serves as a proxy for land economic intensity—a structural indicator of how the land should perform given its characteristics, irrespective of demographic conditions.

By comparing the actual appraised value to the model’s predicted value, we derive a residual score that flags potential "underperformance."

## [LATEST] Interpreting Underperformance

A TAZ with consistently lower actual land value than predicted may indicate:

* Regulatory Drag – restrictive zoning, deed restrictions, or tax-exempt landholdings
* Infrastructure Drag – limited physical access, utilities, or connectivity
* Perception-Based Drag – market disinterest due to crime, reputation, or legacy disinvestment

Residuals are spatially validated using neighboring parcels to ensure meaningful outlier detection rather than statistical noise.
