# Perfect Competition Analysis

## Planting decision and the stopping point

The model recommends 10 tomato beds, 20 carrot beds, and 30 mesclun beds, producing seasonal profit of $42,761.66. Desktop Solver reached this mix from both required starting points, 0/0/0 and 20/0/0. The plan uses 60 beds and approximately 5,277.22 field labor hours (Optimization!B5:B7 and B11:B13).

Tomatoes earn the highest revenue per bed, $8,800, but the model plants only 10 of the permitted 20 beds. The tenth tomato bed costs approximately $8,248.59 at the margin, leaving $551.41 additional profit. The eleventh costs $9,390.72, exceeding its revenue by $590.72 (Marginal Analysis!H16:H17 and Inputs!B6).

Figure 1 shows this crossing and the earlier marginal-cost dip.

![Tomato marginal cost against price](figures/tomato-mc.png)

Revenue per bed alone does not determine the planting decision. The relevant comparison is the additional revenue from another bed against its additional cost. Tomatoes remain the highest-revenue crop, but their increasing labor requirements make the eleventh bed unprofitable.

## Binding and slack constraints

At the solution, the constraints have the following status:

| Constraint | Result | Status |
|---|---|---|
| Tomato cap: 20 beds | 10 planted | Slack |
| Carrot cap: 20 beds | 20 planted | Binding |
| Mesclun cap: 30 beds | 30 planted | Binding |
| Total land: 64 beds | 60 planted | Slack by 4 beds |
| Field labor: 6,480 hours | 5,277.22 used | Slack by approximately 1,202.78 hours |
| Temporary labor: 4 worker equivalents | Approximately 3.1647 used | Slack |
| Nonnegative quantities | All three quantities are positive | Lower bounds are slack |
| Whole-bed requirement | All three quantities are integers | Satisfied; not a resource to purchase |

The quantity caps appear in Optimization!C5:C7. Land, labor, and temporary-worker usage appear in Optimization!B12:C14. Integer compliance is checked in Validation!B24.

Carrots and mesclun stop because of their caps. At the cap, carrot marginal cost is approximately $1,688.95 against a $2,094 price, while mesclun marginal cost is approximately $2,420.10 against a $2,700 price (Marginal Analysis!H56, K56, H96, and K96). Both final beds add profit.

The value of relaxing a cap must use the cost of the next bed, rather than the marginal cost of the last bed already planted. An independent integer search conducted during this analysis estimated that increasing the carrot cap from 20 to 21 raises maximum profit by approximately $352.49, with a revised plan of 10/21/30. Raising the mesclun cap from 30 to 31 adds approximately $246.47, with a plan of 10/20/31.

These are one-bed scenario estimates, not values read from a desktop Solver sensitivity report. They assume unchanged prices, production relationships, and other limits. The existing workbook schedules stop at the original caps, so the expansion estimates require additional workbook scenarios for direct spreadsheet verification.

At equal acquisition costs, an additional carrot-permitted bed has the greater estimated value. Buying unrestricted land or adding labor capacity alone has no immediate benefit because both resources already have slack. Spending on a slack resource would require some additional benefit beyond increasing its present limit.

## Why marginal cost falls

The tomato marginal-cost curve falls from approximately $7,660.86 at bed 5 to $4,906.28 at bed 6 (Marginal Analysis!H11:H12). This does not mean that diminishing physical returns reverse.

Labor requirements continue to follow the exponential relationship. What changes is the price of labor. The owner’s first 720 field hours are charged at approximately $34.72 per hour; temporary hours cost approximately $17.36 per hour (Inputs!B27:B28 and B31). Crossing into cheaper temporary labor can reduce the additional dollar cost even while additional labor hours increase.

Figure 2 shows that carrots also have a later decline in marginal cost as the labor mix changes.

![Carrot marginal cost against price](figures/carrot-mc.png)

The mesclun schedule exhibits the same mechanism. The owner-first and temporary-labor calculations are visible in Marginal Analysis columns C:E for each crop.

The first price–marginal-cost crossing is therefore not necessarily the global profit maximum. The Farm Profit Lab labels first crossings near 10 carrot beds and 6 mesclun beds, but the workbook’s highest standalone profits occur at 20 and 30 beds. Later profitable beds can outweigh the losses from an intervening range. This explains the two documented acceptance failures: the specification treats first crossings and total-profit maxima as equivalent when the cost curves make them different.

## Would each crop make money alone?

The standalone schedules charge each crop the full $20,000 seasonal fixed cost. Their best results are:

| Crop | Best standalone beds | Seasonal profit |
|---|---:|---:|
| Tomatoes | 10 | $6,172.77 |
| Carrots | 20 | −$16,488.92 |
| Mesclun | 30 | −$11,922.19 |

These results appear in Marginal Analysis!L16, L56, and L96. Planting nothing produces a $20,000 loss under the model because fixed cost remains payable.

Carrots and mesclun therefore reduce the loss relative to planting nothing, even though neither covers the entire fixed cost alone. At their standalone maxima, carrot average variable cost is approximately $1,918.45 and mesclun average variable cost is approximately $2,430.74, both below their respective prices. Their average total costs, approximately $2,918.45 and $3,097.41, exceed price (Marginal Analysis!I56:J56 and I96:J96).

Price versus marginal cost evaluates an additional bed. Price versus average variable cost evaluates whether production contributes toward unavoidable fixed costs. Price versus average total cost evaluates whether the crop covers all costs when charged the full fixed cost. These comparisons answer different questions.

The mixed farm charges fixed cost once, not once per crop. Its owner labor is also shared across crops, so standalone profits should not be added together to estimate mixed-farm profit.

## Comparison with my Stage 1 hypothesis

My Stage 1 hypothesis was 15 tomato beds, 20 carrot beds, and 25 mesclun beds. The model instead selected 10/20/30. My hypothesis placed too much weight on tomatoes’ high revenue per bed and insufficient weight on their rapidly increasing labor costs. It also left five potentially profitable mesclun beds unplanted. The model changed my decision rule from favoring the crop with the highest revenue to comparing the additional revenue and cost of each feasible planting choice.
