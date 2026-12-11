---
type: spec
capability: economic-research
engagement: individual-research-paper
date: 2026-12-20
status: draft
built_with: "student-authored"
---

# Costco $1.50 Hot Dog in the U.S.

## Research Question

If Costco raises the price of its $1.50 hot dog combo to $2.00, will the additional contribution outweigh potential membership losses through 2030, given that inflation has reduced the combo's real price by approximately 68% since 1985?

- **Scope:** Costco's $1.50 hot dog-and-soda combination in the United States only. The analysis compares maintaining the $1.50 price with raising it to $2.00. Other food-court products and international Costco locations are excluded. Competitors' prices are assumed to remain unchanged.
- **Time frame:** 2026–2030. The analysis uses the combo's price history since 1985 to establish the effects of inflation, but evaluates the pricing decision over the next four years.
- **Unit of analysis:** Costco's U.S. hot dog-combo operation and its contribution to overall membership revenue. The analysis considers changes in combo sales, variable costs, and membership renewals rather than the profitability of individual food courts or customers.

## Data Sources
| Data item | Source | Where exactly | Used for |
|---|---|---|---|
| Historical and current combo price | Costco, Historical Highlights; Costco 2026 Annual Report | Historical timeline: $1.50 price since 1985; 2026 Annual Report, The FY2026 Annual Report cover photograph shows the All Beef Hot Dog and 20 oz. Soda at $1.50. | Establishing the original and current nominal price; Figure 1. |
| CPI-U, 1985–2026 | U.S. Bureau of Labor Statistics | Series CUUR0000SA0, All items, U.S. city average, not seasonally adjusted. 1985 annual average: 107.6. November 2026: 336.040. | Deflating the nominal combo price into 1985 dollars; calculating the approximately 68.0% decline; Figure 1. |
| Price elasticity of demand: −0.38 | Okrent & Kumcu (2016), USDA Economic Research Service, U.S. Households’ Demand for Convenience Foods, ERR-211 | Table 7, p. 23 (the discussion appears on p. 22); long-run own-price elasticity for fast-food meals and snacks. | Lower-response demand scenario; estimating the change in combo sales following a price increase. |
| Price elasticity of demand: −0.81 | Andreyeva, Long, and Brownell (2010), The Impact of Food Prices on Consumption, American Journal of Public Health | Systematic review of 160 studies; food-away-from-home price responsiveness | Higher-response demand scenario; comparing the results with the USDA estimate. This is a broad food category, not a Costco-specific estimate. |
| U.S. membership fee and renewal rate | Costco, 2026 Annual Report (Form 10-K) | Membership section: $65 annual U.S. membership fee; 92.3% U.S./Canada renewal rate. | Estimating membership-fee revenue lost from declining renewals and calculating the membership-renewal threshold. Note that the renewal rate combines the U.S. and Canada. |
| Membership revenue and membership base | Costco, 2026 Annual Report (Form 10-K) | Membership-fee revenue: $5.907 billion in FY2026; paid members: 84.1 million worldwide | Providing context for the importance of membership revenue and the scale of Costco's membership business. These are worldwide figures, not U.S.-only figures. |
| Annual combo sales volume | Costco, 2026 Annual Shareholders Meeting presentation | Food Court slide, p. 41: 245.1 million hot dog-and-soda combos sold globally in FY2025 | Input to the estimated U.S. combo volume, using the U.S. revenue-share calculation in the following row. |
| U.S. share of company revenue | Costco, 2026 Annual Report (Form 10-K) | Note 11, segment information: FY2025 U.S. revenue of $200.046 billion and total company revenue of $275.235 billion. U.S. share: approximately 72.7%. | Estimating U.S. combo volume by applying the U.S. revenue share to global combo sales. This is a proxy, not a directly reported U.S. combo-sales figure. |
|Variable cost per combo| Costco SameDay product listings; U.S. Bureau of Labor Statistics, Occupational Employment and Wage Statistics (OEWS) | Hot dogs: Kirkland Signature Beef Hot Dogs, item 447180, 36-count package; listed at $18.49 on Costco SameDay (approximately $0.51 per hot dog). Buns: Wonder 6-inch Hot Dog Buns, item 1163948, 12-count; listed at $3.39 (approximately $0.28 per bun). Labor: BLS OEWS occupation 35-2021, Food Preparation Workers, May 2025 national estimates, median hourly wage of $16.98 | Estimating the hot dog, bun, and labor components of variable cost per combo; calculating contribution at $1.50 versus $2.00. Use the retail prices as proxies, not Costco's actual input costs. Costco manufactures its own hot dogs, so the retail hot dog price likely overstates its production cost. |

Every value will be verified against the original source and logged in `prompt-log.md`.

## Assumptions
1. **Two pricing scenarios.** Costco either maintains the $1.50 combo price or raises it to $2.00 beginning in 2027. The comparison covers four years, from 2027 through 2030.
2. **Two demand-response scenarios.** The −0.38 elasticity estimate from Okrent & Kumcu (2016) and the −0.81 estimate from Andreyeva et al. (2010) represent lower- and higher-response scenarios. I will use the constant-elasticity method to estimate the change in combo sales following the approximately 33% price increase, because it better accounts for a relatively large price change than a linear approximation. Neither estimate is specific to Costco.
3. **Constant variable costs.** The estimated variable cost per combo is assumed to remain constant in nominal dollars from 2027 through 2030. The estimate will use available ingredient and labor prices, with a low–high range where sufficient data are available. This assumption does not account for future cost inflation and therefore makes maintaining the $1.50 price appear more favorable than it might actually be.
4. **Constant annual combo volume.** Estimated U.S. combo sales will remain at the FY2025 baseline level throughout 2027–2030. Although reported global sales increased between FY2023 and FY2025, I will not assume further growth. Holding volume flat reduces the number of combos receiving the additional $0.50, making the price increase appear less profitable and favoring maintaining $1.50.
5. **Membership-renewal threshold.** The analysis will calculate the maximum number of additional membership nonrenewals that the $2.00 price increase could cause before the additional combo contribution is outweighed by lost membership-fee revenue. It will not attempt to predict how many members will actually leave because of the price increase. The calculation assumes affected members do not renew beginning in 2027 and remain lost through 2030. I will use the $65 annual U.S. membership fee, which understates the potential loss because Executive members pay $130. The 92.3% U.S./Canada renewal rate will be used to estimate expected membership-fee revenue over the four-year period, with each subsequent year's expected fees declining by the renewal rate.
6. **U.S. sales-volume estimate and fiscal-year data.** U.S. combo sales will be estimated by applying Costco's U.S. share of company revenue to its reported global combo sales. This assumes combo sales are distributed geographically in proportion to revenue. The result is a proxy, not actual reported U.S. volume. The calculation uses FY2025 combo sales and revenue share as its volume baseline, FY2026 membership fees and renewal rates, and 2027–2030 as the projection period.
7. **Undiscounted comparison.** The analysis will compare nominal contribution and membership-fee revenue over the four years from 2027 through 2030 without applying a discount rate. Membership-fee losses will account for the assumed renewal rate over the period.
8. **Competitor prices remain unchanged.** Sam's Club and other competitors are assumed to maintain their current prices. Competitor responses are not separately modeled and are acknowledged as a limitation.
9. **Store spending is excluded.** The calculation considers membership-fee revenue but excludes potential changes in customer spending at Costco. This understates the potential cost of losing members and therefore makes the $2.00 price increase appear more favorable.

## Model

| Step | Course concept | Calculation |
|---|---|---|
| A | Real vs. nominal prices | Real combo price = nominal price × (CPI 1985 ÷ CPI current year). Compare the original $1.50 price with its inflation-adjusted value in 2026; Figure 1. |
| B | Price elasticity of demand | Apply the constant-elasticity method using −0.38 and −0.81 to estimate the percentage change in combo sales after a price increase from $1.50 to $2.00. |
| C | Variable costs and contribution | Contribution per combo = price − estimated variable cost. Compare total contribution at $1.50 and $2.00, accounting for the estimated reduction in sales and variable costs saved. |
| D | Economic profit and opportunity cost | Compare the additional contribution from raising the price with the indirect benefit of maintaining the lower price through membership retention. |
| E | Membership-fee revenue and break-even analysis | Calculate the expected four-year membership-fee revenue lost per additional nonrenewing member using the $65 fee and 92.3% renewal rate. Divide the additional contribution from the price increase by this amount to determine the maximum additional nonrenewals the increase could justify. |
| F | Scenario analysis | Repeat the contribution and membership break-even calculations under both elasticity estimates and the estimated U.S. combo-sales volume. Figure 2 will compare the results. |
| G | Decision rule | Raising the price to $2.00 is preferable if its additional contribution exceeds the expected membership-fee revenue lost from additional nonrenewals. Otherwise, maintaining $1.50 is preferable. |

