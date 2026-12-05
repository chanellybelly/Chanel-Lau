# Stage 5: Hedge Decision Memo

**To:** Chief Financial Officer  
**From:** Chanel Lau  
**Date:** December 4, 2026  
**Subject:** Recommended hedge for Scenario 31 — Turbine-Gearbox  
**Market data as of:** November 20, 2026

## A. Exposure summary

The company expects to receive €9,900,000 from a Spanish renewable-power developer in 365 days. Because the company reports and budgets in U.S. dollars, the value of this receivable will depend on the EUR/USD exchange rate at settlement. A decline in the euro would reduce the U.S. dollar proceeds available to support operating expenses and other business obligations. At the November 20 spot rate of 1.0990 USD/EUR, the receivable is equivalent to $10,880,100 before hedging.

The objective is to protect the value of the receivable and make the company's future cash flows more predictable. For this recommendation, I assume management prioritizes budget certainty over potential gains from exchange rate movements. The analysis compares a forward contract, money-market hedge and purchased currency put, along with an unhedged benchmark and a standalone call option reference.

## B. Hedge outcomes

| Strategy | USD proceeds at unchanged spot | Decision implication |
|---|---:|---|
| Forward | $11,688,930.00 | Highest proceeds and fixed conversion rate |
| Money market | $11,042,297.58 | Fixed proceeds but requires borrowing and investing |
| Put option | $10,626,459.06 | Downside floor with participation in euro appreciation |
| Unhedged | $10,880,100.00 | Full exchange rate exposure |

The forward contract locks in $11,688,930 using the assigned exchange rate of 1.1807 USD/EUR. This is $646,632.42 more than the money-market hedge and $1,062,470.94 more than the put option at an unchanged spot rate. It also avoids an upfront option premium under the model assumptions.

The money-market hedge provides a predictable settlement amount by borrowing approximately €9.61 million today, converting it into dollars and investing the funds until the receivable is collected. Although the strategy eliminates exchange rate uncertainty under the assumed rates, it provides lower proceeds than the assigned forward quote and requires access to financing and investment arrangements. Actual borrowing costs may differ from the government bond yields used in the analysis.

The purchased put option provides a minimum net amount of $10,626,459.06. Its main advantage is that the company can benefit if the euro strengthens beyond the strike price of 1.0990. However, the upfront premium is $242,550, equivalent to $253,640.94 at settlement after financing cost. The premium lowers the proceeds whether the option is exercised or not.

The unhedged position avoids direct hedging costs, but the company remains exposed to unfavorable currency movements. A purchased euro call is not appropriate for protecting this receivable because its payoff increases when the euro strengthens rather than weakens. At unchanged spot its standalone net payoff is −$463,800.57; this is a derivative loss, not the amount received on the invoice.

## C. Sensitivity interpretation

The model evaluates 11 possible settlement rates, ranging from a 5% depreciation to a 5% appreciation in the euro. The following selected points summarize the results.

| EUR change | Future spot | Forward | Money market | Put (net) | Unhedged |
|---|---:|---:|---:|---:|---:|
| −5% | 1.04405 | $11,688,930.00 | $11,042,297.58 | $10,626,459.06 | $10,336,095.00 |
| 0% | 1.09900 | $11,688,930.00 | $11,042,297.58 | $10,626,459.06 | $10,880,100.00 |
| +5% | 1.15395 | $11,688,930.00 | $11,042,297.58 | $11,170,464.06 | $11,424,105.00 |

Both the forward and money-market hedges remain constant regardless of the settlement exchange rate. This is beneficial if the euro depreciates because the company does not have to absorb the decrease in the dollar value of its receivable. At a 5% depreciation, the forward produces $1,352,835 more than the unhedged position.

The put option behaves differently. Its net proceeds remain fixed at the floor when the euro weakens, but increase when the euro appreciates above the strike. It begins to outperform the money-market hedge at approximately 1.14100 USD/EUR, which corresponds to 3.82% appreciation. Even at the highest tested rate, however, the put produces $518,465.94 less than the forward. The forward also exceeds the unhedged outcome by $264,825 at that point.

The put would overtake the forward at a settlement rate above approximately 1.20632 USD/EUR, representing about 9.77% appreciation from the November 20 spot rate. The unhedged position would exceed the forward above 1.1807, or about 7.43% appreciation. Both thresholds are beyond the tested range. The results are conditional scenarios, not forecasts or probabilities, so a larger euro rally remains possible.

## D. Recommendation

I recommend hedging 100% of the €9,900,000 receivable using a 365-day forward contract, provided the bank confirms the assigned rate of 1.1807 USD/EUR is executable for the required amount and maturity. The forward offers the highest proceeds in all 11 tested scenarios while protecting the company against euro depreciation.

An important concern is that the assigned bank forward rate does not agree with the covered interest parity (CIP) estimate. Based on the November 20 spot rate of 1.0990, the USD interest rate of 4.51% and the EUR interest rate of 2.995%, the implied forward rate is approximately 1.115383594 USD/EUR. The assigned quote is higher by 0.065316406 USD/EUR, representing $646,632.42 on the receivable. This is consistent with the difference between the forward and money-market proceeds.

The discrepancy may be due to the assigned quote and the market observations coming from different dates or to differences between government bond yields and the actual borrowing and investment rates available to the company. Bank pricing and transaction terms could also contribute. The gap should not be interpreted as proof of an available arbitrage opportunity. It does not change my preferred strategy under the assigned inputs, but it does make the recommendation conditional rather than an instruction to execute immediately.

Before entering the contract, management should obtain a firm bank quote for the same notional amount and settlement date, confirm fees and collateral terms, and compare it with actual corporate funding rates. If the quote is unavailable, the analysis should be updated. At a forward rate near the current CIP estimate, the modeled forward and money-market proceeds would be approximately equal, making funding requirements and counterparty terms more important to the final decision.

## E. Executive justification

The forward contract is most consistent with a company that prioritizes predictable cash flows and budget certainty. Knowing the dollar value of the receivable in advance would help management plan expenses, allocate working capital and reduce the potential impact of currency fluctuations on financial performance. It also avoids the need to pay a large option premium or arrange a foreign currency loan under the modeled assumptions.

The main trade-off is that the company gives up gains if the euro strengthens above the contracted forward rate. A put would preserve that flexibility, but the premium and the high assigned forward rate make it less attractive within the tested range. The money-market strategy could be a reasonable alternative if the forward quote is not available, provided the company can obtain suitable borrowing and investment terms. The forward may still require credit capacity or collateral, so its liquidity impact should be confirmed rather than assumed to be zero.

Management should also confirm the expected payment date and customer's ability to pay, because a delayed or reduced receipt could leave the company with an uncovered obligation under the forward. Treasury should review counterparty exposure and the contract's settlement terms. Subject to these checks, the forward provides the strongest combination of cash-flow stability, downside protection and modeled dollar proceeds. It allows management to focus on operating the business instead of relying on favorable future exchange rates.

## Supporting analysis

- [Stage 5 validation analysis](../../analysis/2026-12-04-scenario31-validation-analysis.md)
- [Stage 4 market-data memo](../../data/2026-11-20-scenario31-market-data-memo.md)
- [Stage 4 Excel model](../../capabilities/fx-hedging/model.xlsx.xlsx)
