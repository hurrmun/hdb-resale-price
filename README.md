# HDB Resale Price Prediction

**Research Question:** As a real estate agency, how can we best determine the market valuation of a newly listed resale HDB flat in Singapore?

## Project Description

This project builds a data-driven valuation system for Singapore HDB resale flats using the **Hedonic Pricing Model**, a framework that decomposes a property's market value into its constituent structural, locational, and neighbourhood attributes. The goal is to enable real estate agents to move beyond the anecdotal "neighbour's price" benchmark and produce evidence-based price estimates that account for flat-specific factors such as storey height, remaining lease, floor area, and proximity to amenities.

The core dataset is the HDB Resale Flat Prices dataset from [data.gov.sg](https://data.gov.sg) (2017–present, ~228,000 transactions). It is enriched with three external sources:

- **Geospatial features** — straight-line distance to the nearest MRT/LRT station exit (LTA GeoJSON) and nearest primary school, computed via a BallTree haversine index after geocoding each unique HDB address through the OneMap API.
- **Locational features** — straight-line distance to the CBD (Raffles Place).
- **Temporal features** — transaction year and month extracted from the `month` field; flat age at time of sale derived from lease commencement date.

Two models are trained and compared:

| Model | Purpose |
|---|---|
| **Multiple Linear Regression (MLR)** | Interpretable baseline; coefficients quantify the marginal price contribution of each attribute (e.g. price premium per additional sqm or year of remaining lease) |
| **Random Forest** | Non-linear ensemble that captures interaction effects (e.g. how storey height premiums vary across towns) |

Model performance is evaluated using **MAE**, **RMSE**, and **R²**. The primary validation strategy is a **time-series split** (train on 2017–2023, test on 2024+) to prevent data leakage; 10-fold cross-validation is reported as a supplementary metric.

## Data Sources

| Dataset | Source |
|---|---|
| HDB Resale Flat Prices (Jan 2017–present) | data.gov.sg |
| LTA MRT Station Exit GeoJSON | LTA DataMall |
| General Information of Schools | data.gov.sg |
| Singapore Zipcode Mapper | sg_zipcode_mapper.csv |
| HDB Address Geocoding (block + street → lat/lon) | OneMap Search API (onemap.gov.sg) |

## Repository Structure

```
group-project/
├── TCX3212_HDB_Project.ipynb   # Main analysis notebook
├── get_hdb_location.ipynb      # Geocoding pipeline (address → lat/lon → distances)
└── data/                       # Raw and processed datasets
```

## Reference

Sirmans, G., Macpherson, D., & Zietz, E. (2005). The Composition of Hedonic Pricing Models. *Journal of Real Estate Literature*, 13(1), 1–44.
