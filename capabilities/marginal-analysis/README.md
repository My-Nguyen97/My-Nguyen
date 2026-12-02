# Marginal Analysis

Excel model for a 1.5-acre market garden producing tomatoes, carrots, and mesclun under perfect competition.

## Files

- [Excel workbook](model.xlsx)
- [Specification and audit findings](spec.md)

## Results

Desktop Excel Solver returned 10 tomato beds, 20 carrot beds, and 30 mesclun beds from both required starting points, with seasonal profit of $42,761.66.

The plan uses 60 of 64 beds and approximately 5,277.22 of 6,480 available labor hours.

## Validation and limitations

The workbook includes five worksheets, named ranges, formulas, marginal-cost charts, and acceptance checks. Desktop checks included Solver runs, an input-change test, named-range and formula spot-checks, and a Farm Profit Lab comparison.

Two acceptance checks remain failed: the specification conflates first price–marginal-cost crossings with standalone total-profit maxima. Carrot and mesclun first crossings occur near 10 and 6 beds, while the workbook’s standalone profit maxima are 20 and 30 beds. See the audit findings for details.

## Use

Open the workbook in desktop Excel. Solver instructions and run records are on the Optimization sheet. Review the Validation sheet for checks and documented discrepancies.
Exercised in: [Perfect Competition Analysis](../../analysis/2026-12-01-perfect-competition-analysis.md)

Decision memo: [Planting Recommendation](../../docs/decisions/2026-12-01-perfect-competition-memo.md)
