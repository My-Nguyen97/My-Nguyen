---
type: spec
capability: marginal-analysis
engagement: perfect-competition
date: 2026-11-30
status: draft
built_with: "Not yet built"
---

# Marginal Analysis — Model Specification

## Purpose

The purpose of this model is to determine the most profitable combination of tomato, carrot, and mesclun beds for a 1.5-acre market garden operating under perfect competition. The model will use Excel Solver to maximize seasonal profit while accounting for land availability, labor limitations, production costs, and diminishing returns.

## Inputs — the named contract

| Name | Value | Unit | Source |
|---|---|---|---|
| TOM_CAP | 20 | Beds | Case crop table |
| TOM_PRICE | 8800 | USD per bed | Case crop table |
| TOM_HRS | 2.5 | Hours/week/bed | Case crop table |
| TOM_FERT | 880 | USD per bed | Case crop table |
| TOM_DIM | 10% | Rate | Case crop table |
| CAR_CAP | 20 | Beds | Case crop table |
| CAR_PRICE | 2094 | USD per bed | Case crop table |
| CAR_HRS | TOM_HRS / 3 | Hours/week/bed | Case crop table |
| CAR_FERT | 440 | USD per bed | Case crop table |
| CAR_DIM | 2.5% | Rate | Case crop table |
| MES_CAP | 30 | Beds | Case crop table |
| MES_PRICE | 2700 | USD per bed | Case crop table |
| MES_HRS | TOM_HRS / 2 | Hours/week/bed | Case crop table |
| MES_FERT | 880 | USD per bed | Case crop table |
| MES_DIM | 1.25% | Rate | Case crop table |
| WEEKS | 36 | Weeks | Case farm table |
| MAX_BEDS | 64 | Beds | Case farm table |
| FIXED_COST | 20000 | USD/season | Case farm table |
| OWNER_PAY | 50000 | USD/season | Case farm table |
| WEEKLY_HRS | 40 | Hours/week | Case farm table |
| OWNER_FIELD_PCT | 50% | Percentage | Case farm table |
| OWNER_PAID_HRS | WEEKLY_HRS × WEEKS | Hours | Derived from farm table |
| OWNER_FIELD_HRS | OWNER_PAID_HRS × OWNER_FIELD_PCT | Hours | Derived from farm table |
| OWNER_RATE | OWNER_PAY / OWNER_PAID_HRS | USD/hour | Derived from farm table |
| TEMP_PAY | 25000 | USD/season/worker | Case farm table |
| TEMP_HRS | WEEKLY_HRS × WEEKS | Hours/worker | Derived from farm table |
| TEMP_RATE | TEMP_PAY / TEMP_HRS | USD/hour | Derived from farm table |
| MAX_TEMP | 4 | Workers | Case farm table |
| MAX_LABOR | OWNER_FIELD_HRS + MAX_TEMP × TEMP_HRS | Hours | Derived from farm table |

### Decision variables

| Name | Initial value | Unit |
|---|---|---|
| TOM_Q | 15 | Beds |
| CAR_Q | 20 | Beds |
| MES_Q | 25 | Beds |

The initial values represent my original Stage 1 hypothesis. They are starting values rather than a confirmed feasible or optimal solution.

## Structure

The workbook will contain five worksheets:

1. **Inputs:** Contains all case assumptions, named ranges, units, sources, and derived values.
2. **Cost Structure:** Calculates crop revenue, fertilizer expenses, labor requirements, allocated labor expenses, and seasonal profit.
3. **Marginal Analysis:** Contains standalone production schedules for each crop from zero beds to its individual bed cap, including marginal cost, average variable cost, average total cost, and revenue per bed.
4. **Optimization:** Contains the three planting decision variables, profit objective, Solver constraints, and resource utilization calculations.
5. **Validation:** Contains formula-based acceptance tests, expected results, tolerances, and pass/fail indicators.

## Calculation logic

### Crop labor requirements

LABOR_HRS(q) = q × HRS_PER_BED × WEEKS × (1 + DIM_PCT)^q

TOM_LABOR = TOM_Q × TOM_HRS × WEEKS × (1 + TOM_DIM)^TOM_Q

CAR_LABOR = CAR_Q × CAR_HRS × WEEKS × (1 + CAR_DIM)^CAR_Q

MES_LABOR = MES_Q × MES_HRS × WEEKS × (1 + MES_DIM)^MES_Q

TOTAL_LABOR = TOM_LABOR + CAR_LABOR + MES_LABOR

### Labor allocation and costs

OWNER_USED = MIN(TOTAL_LABOR, OWNER_FIELD_HRS)

TEMP_USED = MAX(0, TOTAL_LABOR - OWNER_FIELD_HRS)

OWNER_LABOR_COST = OWNER_USED × OWNER_RATE

TEMP_LABOR_COST = TEMP_USED × TEMP_RATE

TOTAL_LABOR_COST = OWNER_LABOR_COST + TEMP_LABOR_COST

TEMP_WORKERS_EQUIVALENT = TEMP_USED / TEMP_HRS

TEMP_WORKERS_REQUIRED = ROUNDUP(TEMP_WORKERS_EQUIVALENT, 0)

BLENDED_RATE = IF(TOTAL_LABOR = 0, 0, TOTAL_LABOR_COST / TOTAL_LABOR)

Each crop's allocated labor cost equals its total labor hours multiplied by the blended labor rate.

### Revenue

TOM_REVENUE = TOM_Q × TOM_PRICE

CAR_REVENUE = CAR_Q × CAR_PRICE

MES_REVENUE = MES_Q × MES_PRICE

TOTAL_REVENUE = TOM_REVENUE + CAR_REVENUE + MES_REVENUE

### Fertilizer costs

TOM_FERT_COST = TOM_Q × TOM_FERT

CAR_FERT_COST = CAR_Q × CAR_FERT

MES_FERT_COST = MES_Q × MES_FERT

TOTAL_FERT_COST = TOM_FERT_COST + CAR_FERT_COST + MES_FERT_COST

### Total costs and profit

TOTAL_VARIABLE_COST = TOTAL_LABOR_COST + TOTAL_FERT_COST

TOTAL_COST = TOTAL_VARIABLE_COST + FIXED_COST

PROFIT = TOTAL_REVENUE - TOTAL_COST

### Resource utilization

TOTAL_BEDS = TOM_Q + CAR_Q + MES_Q

UNUSED_BEDS = MAX_BEDS - TOTAL_BEDS

UNUSED_LABOR = MAX_LABOR - TOTAL_LABOR

BED_UTILIZATION = TOTAL_BEDS / MAX_BEDS

LABOR_UTILIZATION = TOTAL_LABOR / MAX_LABOR

### Standalone marginal cost schedules

For each crop, calculate production costs independently at every integer quantity from zero to its bed cap. Apply the owner-first labor allocation and temporary labor costing separately to each standalone schedule.

VARIABLE_COST(q) = LABOR_COST(q) + q × FERT_PER_BED

TOTAL_COST(q) = VARIABLE_COST(q) + FIXED_COST

MC(q) = TOTAL_COST(q) - TOTAL_COST(q - 1)

AVC(q) = VARIABLE_COST(q) / q

ATC(q) = TOTAL_COST(q) / q

MR(q) = PRICE_PER_BED

Identify the standalone profit-maximizing quantity by comparing total profit across the schedule. Report the corresponding marginal-cost and revenue crossing.

At zero production, average cost and marginal cost values that are undefined will be displayed as blank rather than producing division errors.

The workbook will include charts comparing marginal cost, average variable cost, and revenue per bed for each crop.

### Solver configuration

Objective: Maximize PROFIT.

Changing variables: TOM_Q, CAR_Q, and MES_Q.

Method: GRG Nonlinear with integer constraints.

Constraints:

- TOM_Q ≥ 0
- TOM_Q ≤ TOM_CAP
- CAR_Q ≥ 0
- CAR_Q ≤ CAR_CAP
- MES_Q ≥ 0
- MES_Q ≤ MES_CAP
- TOTAL_BEDS ≤ MAX_BEDS
- TOTAL_LABOR ≤ MAX_LABOR
- TEMP_WORKERS_EQUIVALENT ≤ MAX_TEMP
- All crop quantities must be integers.

Solver must be tested from both 0/0/0 and 20/0/0 starting values. Differences between the resulting solutions must be recorded in the audit findings.

## Conventions

The farmer is a price taker, meaning revenue per bed remains constant regardless of the number of beds planted.

The owner's available field hours are consumed first. Temporary labor is used only after the owner's 720 field hours have been exhausted.

Labor costs will follow the hours-consumed convention rather than charging for entire worker seasons. The number of temporary workers required will be reported separately from the hours-based labor expense.

Labor expenses will be allocated to individual crops using the blended hourly labor rate calculated at the farm level.

Derived input values must be calculated using their original formulas rather than rounded values. Currency and labor hours may be rounded for display purposes, but calculations must retain full precision.

The model will permit unused beds and unused labor. It will not assume that maximizing production automatically maximizes profit.

The exponential labor formula must be used throughout the model. Marginal cost is not required to increase monotonically because the applicable labor rate can change as production increases.

The seasonal fixed cost of $20,000 will be included once in the farm-level profit calculation.

## Validation rules

| Validation | Expected result | Tolerance |
|---|---|---|
| One tomato bed labor | 99 hours | ±0.01 hours |
| Maximum available labor | 6480 hours | ±0.01 hours |
| Optimal tomato beds | 10 | 0 beds |
| Optimal carrot beds | 20 | 0 beds |
| Optimal mesclun beds | 30 | 0 beds |
| Optimal total beds | 60 | 0 beds |
| Seasonal profit | $42762 | ±$5 |
| Standalone tomato crossing | 10 beds | ±1 bed |
| Standalone carrot crossing | 10 beds | ±1 bed |
| Standalone mesclun crossing | 6 beds | ±1 bed |
| Tomato MC at bed 5 | $7661 | ±$5 |
| Tomato MC at bed 6 | $4906 | ±$5 |
| Tomato MC at bed 10 | $8249 | ±$5 |
| Tomato MC at bed 11 | $9391 | ±$5 |
| Total beds | Maximum 64 | No violation |
| Total field labor | Maximum 6480 | No violation |
| Temporary workers | Maximum 4 | No violation |
| Formula errors | Zero | Exact |

Numerical validation checks must use the following logic:

ABS(MODEL_RESULT - EXPECTED_RESULT) ≤ TOLERANCE

Maximum resource constraints must use direct comparisons against their named limits.

All acceptance criteria must be calculated within the workbook rather than manually marked as passing. Passing checks will be displayed in green, and failing checks will be displayed in red.

Every calculated cell must contain a formula. The workbook must not contain #REF!, #DIV/0!, #NAME?, or other formula errors.

The validation process must include a deliberate change to an input to confirm that the appropriate validation check fails. The original input must then be restored.

At least one intermediate marginal-cost calculation must be independently compared against the Farm Profit Lab.

## Outputs

The finished workbook must report:

- Optimal planting quantities for tomatoes, carrots, and mesclun.
- Total seasonal revenue.
- Revenue and fertilizer costs for each crop.
- Owner and temporary labor hours and costs.
- Blended hourly labor rate.
- Total variable costs and fixed costs.
- Maximum seasonal profit.
- Temporary workers required.
- Total planted beds and unused beds.
- Total labor consumed and remaining labor capacity.
- Standalone marginal cost, average variable cost, and average total cost schedules.
- Charts showing marginal cost and revenue per bed.
- Standalone profit-maximizing production quantities.
- Solver constraint checks.
- Validation results with pass/fail indicators.

## Audit findings

Desktop Excel Solver was run using GRG Nonlinear with integer constraints enabled and Integer Optimality set to 0%. Starting from both 0/0/0 and 20/0/0 produced 10 tomato beds, 20 carrot beds, and 30 mesclun beds, with seasonal profit of $42,761.66. The initial run returned a fractional tomato quantity; after checking settings and rerunning, the integer solution was obtained.

The final plan uses 60 of 64 beds and approximately 5,277.22 of 6,480 available labor hours. The profit is within the published $5 tolerance of $42,762.

The Farm Profit Lab showed approximately $3,894 additional profit from the sixth tomato bed. Subtracting this from $8,800 revenue gives approximately $4,906 marginal cost, matching the workbook’s $4,906.275 within display rounding.

Changing TOM_HRS from 2.5 to 3 caused the one-bed tomato labor validation to fail. Restoring 2.5 returned it to PASS. Named ranges TOM_HRS, TOM_Q, and PROFIT were spot-checked in Name Manager. The tomato labor formula includes the exponential diminishing-returns term, and the Optimization profit cell links to the Cost Structure calculation.

The workbook displays 18 of 20 acceptance checks passing, zero formula errors in the monitored ranges, and a passing independent sixth-bed tomato marginal-cost check.

Two acceptance discrepancies remain unresolved. The Farm Profit Lab labels the first price–marginal-cost crossings at 10 carrot beds and 6 mesclun beds. The workbook instead tests the standalone total-profit maxima, which are 20 and 30 beds. These measures differ because marginal cost falls after the transition to cheaper temporary labor. The specification conflates crossings with profit maxima. Both failed checks remain visible; targets were not changed to force a pass.

The tomato marginal-cost dip occurs between beds 5 and 6 as labor moves from the higher owner hourly rate toward the lower temporary rate.
