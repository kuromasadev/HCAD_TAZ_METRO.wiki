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

* Infrastructure Drag – limited physical access, utilities, or connectivity
* Regulatory Drag – restrictive zoning, deed restrictions, or tax-exempt landholdings
* Perception-Based Drag – market disinterest due to crime, reputation, or legacy disinvestment

Residuals are spatially validated using neighboring parcels to ensure meaningful outlier detection rather than statistical noise.

### Infrastructure Drag 
Characterized by poor connectivity, low access scores, limited utilities, floodplain, etc.

`TAZs with high underperformance + poor access = infrastructure drag.`

Indicators :
* Distance to nearest arterial/transit corridor
* Accessibility scores (Sidewalk present)
* Presence of street grids (vs. cul-de-sacs, superblocks)
* Utility access overlays (water, sewer, natural gas - requiring specialized easements)
* FEMA floodplain or bayou overlays
* Bridges 
* Railroad At-Grade Crossings

### Regulatory Drag
Caused by ad-hoc zoning, deed restrictions, historical overlays, or land banks that suppress value.

`TAZs with underperformance + favorable location + no infrastructure issues = likely regulatory drag.`

Indicators:
* Zoning capacity vs. actual built FAR or density
* Land use mismatches (e.g., industrial zoning in high-opportunity areas)
* Tax-exempt or government-held parcels (e.g., HISD, COH, Harris County)
* Parcel status flags: land banked, litigation, historic overlay

### Perception-Based Drag
Caused by crime, stigma, historical disinvestment—detached from physical/zoning limits.

`TAZ where market isn't responding to having everything look right`

Proxy Indicators: 
* Crime data (by tract/block group)
* Historic appraisal growth trends (flat despite market growth)
* School ratings / enrollment declines
* Commercial vacancy or tenant turnover
* Real estate listing data (HAR)

