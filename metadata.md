# Metadata & Data Quality

**Last generated:** 2025-10-23 03:43 UTC

## Sources & Provenance
- Source files are referenced within `notebooks/Solution.ipynb` (Google Colab).  
- Raw data is intentionally **excluded** from this submission per instructions.

## Schema (inferred from notebook references)
-  for visuals
- ARR_DELAY
- AVG_FARE_OW_PER_PAX
- AVG_FARE_OW_PER_PAX_REV
- Airport_Codes
- Bag revenue per pax
- Breakeven for Recommended Routes
- CANCELLED
- DEP_DELAY
- DESTINATION
- DEST_SIZE
- DISTANCE
- DQ_Summary
- Delay cost per roundtrip
- Derived
- FARE_OW_PER_PAX
- FARE_RT_PER_PAX
- FL_DATE
- Flights
- Generated_Metadata
- Human label 
- IATA_CODE
- ISO_COUNTRY
- ITIN_FARE
- KPI
- LANDING_FEE
- LEG_AIRPORT_COST
- LEG_BAG_REV
- LEG_COST
- LEG_DELAY_COST
- LEG_PROFIT
- LEG_REVENUE
- LEG_TICKET_REV
- LEG_VAR_MILE_COST
- OCCUPANCY_RATE
- ORIGIN
- PASSENGERS
- PAX_EST
- Profit per roundtrip
- Protects 

> Note: The complete data dictionary (field name, type, description, and units) is embedded or derivable from the notebook code and outputs. If re-running with the original input files, the schema can be printed programmatically (e.g., `df.dtypes`, `df.describe()`).

## Join Keys & Relationships
- Keys and joins are implemented within the notebook. Please see relevant merge/join cells for exact logic.

## Data Quality Checks (as executed in analysis)
- **Completeness:** Null/NA inspection and row filtering performed within notebook steps (see cleaning section).  
- **Validity:** Basic domain and type checks applied during transformations (e.g., parsing dates, numeric coercion).  
- **Uniqueness:** Duplicate handling where join keys required uniqueness.  
- **Consistency:** Cross-field sanity checks (e.g., totals, ranges) where applicable.  
- **Outliers:** Visual or statistical identification handled in the EDA cells; extreme values flagged or winsorized as noted.  
- **Timeliness:** Data as-of date discussed in the executive summary if relevant to KPIs.

## Assumptions
- Any assumptions or imputations are documented in markdown around the corresponding analysis cells.
- Where decisions were ambiguous, conservative defaults were chosen and noted.

## Reproducibility Notes
- Paths are relative and configurable.  
- The notebook preserves outputs; re-running requires raw data in `data/external/` with expected filenames.
