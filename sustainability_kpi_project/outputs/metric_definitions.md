# Metric definitions
- Energy (kWh): grid + solar + wind kWh + diesel L×10.0 + petrol L×9.1
- Energy intensity: energy kWh / floor area m² (annual; monthly tables are per month)
- Scope 1: diesel L×2.68 + petrol L×2.31, in tCO2e (assumed factors; confirm before external reporting)
- Scope 2 (market-based, headline): grid kWh×CEA factor (0.675 FY26, 0.710 FY25; CO2 only); wind PPA treated as zero, which needs contract/certificate evidence
- s2_location: also applies the grid factor to wind PPA kWh
- Renewable share: (solar + wind) / electricity
- Index: site value / median of its category; 10% cohorts = 2 of 15 sites
- Previous year: synthetic site-month baseline, not raw records
- Missing diesel: median of same meter, month and slot (flag column `imputed`)
