RAMADAN PRICE TRANSMISSION RESEARCH
FROZEN BASELINE REGRESSION DATASETS
============================================================

Freeze version: V2_BASELINE_01
Freeze timestamp (UTC): 2026-11-30T11:47:54.993093+00:00

RESEARCH QUESTION

Does Ramadan moderate food price transmission from
producers, wholesalers, and traditional markets
to food inflation in Indonesia during 2024-2026?

BASELINE SPECIFICATION

Sample: A
Price aggregation: Monthly mean
Regression period: January 2024 - October 2026
December 2023: Lag buffer only
Minimum monthly price coverage: 50%

MODEL A1
Producer to Wholesale
Observations: 7776
Provinces: 32
Panel entities: 237
Panel unit: Province-commodity-month

MODEL A2
Wholesale to Traditional
Observations: 11447
Provinces: 34
Panel entities: 337
Panel unit: Province-commodity-month

MODEL B
Traditional to Food Inflation
Observations: 1155
Provinces: 34
Panel entities: 34
Panel unit: Province-month

Total observations across models: 20378
This total is not a pooled unique observation count.

EXCLUSION DECISION

Province: Sumatera Barat
Month: January 2024
Model: B
Excluded observations: 1

Root cause:
December 2023 valid price coverage was 12/31 days
(38.71%) for each of the ten commodities.
This was below the minimum coverage of 50%.

Decision:
Retain justified methodological exclusion.

DATA TREATMENT

Original datasets modified: NO
Recovery applied: NO
Imputation applied: NO
Winsorization applied: NO
Coverage threshold adjusted: NO

QUALITY ASSURANCE

Original quality gates: 39/39 PASS
Export validation: All checks PASS
Parquet round-trip: Exact values and dtypes verified
CSV round-trip: Column values verified
Original source integrity: SHA-256 verified

REPRODUCIBILITY

Use the frozen Parquet datasets as the authoritative
inputs for subsequent regression estimation.

CSV files are provided for interoperability.
CSV files do not preserve all native data types.

Do not modify frozen datasets.
Any alternative specification or sample treatment
must be stored in a separate version.

SHA256_Checksums.csv contains integrity hashes for
all frozen package files except the checksum
manifest itself.

Dataset freezing does not constitute validation
of econometric specification or causal identification.

Software:
pandas: 2.2.3
numpy: 2.4.6

STATUS: FROZEN AND VERIFIED