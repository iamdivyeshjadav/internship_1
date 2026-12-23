# Sustainability KPI Performance Review
All data is synthetic (the company is fictional). Run `sustainability_kpi.ipynb` top to bottom (numpy, pandas, matplotlib, python-pptx).

- `data/` raw 400,000 rows (with injected defects), site master, meter register, previous-year baseline
- `outputs/` clean records, row-level cleaning log, analysis table, KPI tables, reconciliation, scorecard PDF, charts, 8-slide deck, metric definitions

**Reconciliation:** raw totals contain unit errors and duplicates, so the test is raw + logged adjustments = KPI total (within 0.5%).

**Question to be ready for (which data issue matters most?):** missing diesel logs are the only issue that changes which sites are in the bottom four, but it is a near tie. Unmapped meter IDs distort site emissions the most (about 44%) and reshuffle ranks. Say both.

**Limits:** emission and tariff assumptions need confirmation; ₹ impact excludes capex; year-on-year change includes the grid-factor change; defects and results reflect how the synthetic data was built.
