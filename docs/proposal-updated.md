Topic: Real Estate Prediction System
Research question: As a real estate agency, how can we best determine the market valuation of a newly listed resale HDB flat in Singapore? 

By leveraging predictive analytics, our agency can transition from subjective valuations to ones based on real data. Our approach is grounded in the Hedonic Pricing Model, a theoretical framework which posits that a property's value is the sum of its constituent attributes — structural, locational, and neighbourhood characteristics (Sirmans et al., 2005). This framework directly justifies our choice of features: floor area, remaining lease, storey height, proximity to MRT, and town location are not arbitrary selections but scientifically established universal price drivers identified across multiple housing markets. The solution integrates historical HDB transaction data with these market drivers, providing agents with a data-backed estimated price to support listing decisions that maximise seller returns while minimising pricing friction with buyers.

Sirmans, G., Macpherson, D., & Zietz, E. (2005). The Composition of Hedonic Pricing Models. *Journal of Real Estate Literature*, 13(1), 1–44.

BUSINESS UNDERSTANDING
For resale HDB flats, a widely mentioned reference point is the "neighbour's price" — the actual transacted price of a nearby comparable unit. While this serves as a useful baseline, it does not account for property-specific attributes such as storey height, remaining lease, or proximity to amenities, all of which introduce meaningful price variance. The Hedonic Pricing Model provides a formal rationale for decomposing resale price into these measurable components. By building a predictive model trained on the full HDB resale dataset from data.gov.sg, we can quantify the contribution of each factor, enabling agents to move beyond anecdotal comparisons toward evidence-based valuations.

DATA UNDERSTANDING
The HDB resale flat dataset from data.gov.sg contains rich transactional information including town, flat type, storey range, floor area, flat model, lease commencement date, remaining lease, and resale price. The target variable "resale_price" is continuous and directly measurable, making this a well-defined supervised regression task. We will employ an EDA to assess data quality (missing values, outliers, skewness), examine distributions, and visualise key relationships — for example, how floor area and remaining lease correlate with price. Notably, the dataset spans multiple market cycles from 2017 to the present, including the 2020–2024 price surge, which introduces temporal dynamics that must be carefully accounted for in modelling and validation. To further strengthen predictive power, we will enrich the core dataset with external features:

- **Geospatial**: Calculate distance to the Central Business District (CBD) and distance to the nearest Top 10 Primary School (relevant due to the 1km MOE priority admission rule), using block and street name coordinates.
- **Economic**: Join with the HDB Resale Price Index (RPI) to contextualise price levels across years and account for macro market cycles. We will also explore how prevailing interest rates correlate with resale price trends.
- **Connectivity**: Calculate straight-line distance to the nearest MRT/LRT station for each flat. Station exit coordinates are sourced from the LTA MRT Station Exit GeoJSON dataset (`LTAMRTStationExitGEOJSON.geojson`). Flat coordinates are obtained by geocoding each unique address (block + street name) via the OneMap API. Distance is then computed using the `geopy` library (`geodesic` distance in km) from each flat to the closest station exit cluster.

DATA PREPARATION
In this step, we will transform the raw data into model-ready features. Key transformations include:

- Converting "remaining lease" from the text format "X years Y months" to a single numeric value (total months).
- Extracting transaction year and month from the "month" field to capture temporal trends.
- Deriving flat age at time of transaction (transaction year minus lease commencement date).
- Encoding storey range as a numeric midpoint.
- **Geocoding flat addresses**: Each unique address (block + street name) is geocoded via the OneMap API to obtain latitude/longitude coordinates. Results are cached to minimise API calls across the 228,000-row dataset.
- **Distance to nearest MRT/LRT station**: MRT and LRT station exit coordinates are extracted from `LTAMRTStationExitGEOJSON.geojson` (LTA open data). Exit coordinates are averaged per station to produce one centroid per station. Geodesic distance from each flat to the nearest station centroid is computed using the `geopy` library.
- Joining with the HDB RPI to add a macroeconomic context feature.

Regarding dimensionality reduction: we have reconsidered the use of PCA. While PCA can reduce noise and address multicollinearity (e.g., between floor area and flat type), it comes at a significant cost to interpretability — a core business requirement. If PCA is applied, we lose the ability to make actionable statements such as "each additional year of remaining lease adds approximately $X to the resale price." Given that interpretability is central to supporting agent decision-making, we will instead manage multicollinearity through careful feature selection and Variance Inflation Factor (VIF) analysis, retaining the original features wherever possible.

MODEL BUILDING
We will use two main methods to predict HDB resale prices: Multiple Linear Regression (MLR) and Random Forest. MLR will serve as our baseline model, grounded in the Hedonic Pricing framework — its coefficients directly quantify the marginal contribution of each attribute (e.g., the price premium per additional square metre of floor area or per additional year of remaining lease), making outputs directly interpretable for agents. The second method, Random Forest, is a more advanced ensemble technique better suited to capturing non-linear relationships and interactions — for example, how the effect of storey height may differ across towns, or how the valuation of "Million-Dollar" flats deviates from the general trend. Comparing the two models isolates the accuracy gain from introducing non-linearity, informing whether the added model complexity is justified in practice.

Both models will include "transaction year" as an explicit feature to account for temporal market shifts across the dataset's time span (2017–present), consistent with the approach advocated by Sirmans et al. (2005) across multiple market cycles. Both models will also include `dist_to_mrt_km` as a key locational hedonic attribute.

TESTING AND EVALUATION
To ensure our HDB valuation model generalises reliably to unseen data, we will implement a two-pronged validation strategy:

1. **Time-Series Split (primary)**: Because real estate data is a time series — and standard K-fold cross-validation assumes data points are independent — a naive random split risks data leakage (using future transactions to predict past ones). We will therefore use a time-based split as our primary validation approach: training on transactions up to a cutoff year and testing on the subsequent period. This ensures the model only learns from historical data to predict future outcomes, which mirrors how it would be used in production.

2. **K-Fold Cross-Validation (k=10, supplementary)**: We will also report standard 10-fold cross-validation metrics for direct comparability. We acknowledge that this approach assumes temporal independence and treat these results as supplementary rather than the primary performance estimate.

Performance will be evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE, to penalise large valuation errors), and R² score. The difference in performance between MLR and Random Forest will be explicitly discussed to determine whether the added complexity of the ensemble model is justified for this business use case.