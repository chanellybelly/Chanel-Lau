# **FX Hedging Analysis and CFO Recommendation**

**Scenario 31 — Turbine-Gearbox**\
**Market Data Date: November 20, 2026**

## **1. Executive Summary**

A U.S. wind-turbine gearbox manufacturer expects to receive EUR 9,900,000 from a Spanish renewable-power developer in 365 days. Because the company will eventually convert its euros into U.S. dollars, it is exposed to foreign exchange risk. If the euro depreciates against the U.S. dollar, the company will receive fewer U.S. dollars, potentially affecting its profitability and cash flows.

Using only the FX Hedging Model Specification and Stage 4 Market Data Memo, I independently calculated and evaluated the forward hedge, money-market hedge, currency put option, and currency call option. An unhedged position is also included as a benchmark for comparison.

Recommended hedging strategy

# **Forward Contract**

# **$11,688,930.00**

Fixed USD proceeds at settlement

Additional proceeds over money-market hedge

**$646,632.42**

Additional proceeds over put option at unchanged spot

**$1,062,470.94**

Sensitivity scenarios in which forward performs best

**11 of 11**

The forward contract is the recommended strategy because it provides the highest net USD proceeds across all 11 exchange rate scenarios while eliminating exchange rate uncertainty, subject to confirmation that the assigned forward quote is executable.

## **2. Scenario Inputs**

The updated market data from the Stage 4 memo is used instead of the illustrative placeholder values in the original model specification. All exchange rates are expressed in USD per EUR.

| Named Range | Description                 | Value      |
| ----------- | --------------------------- | ---------- |
| FC_AMT      | Foreign currency receivable | €9,900,000 |
| S0_in       | Current spot rate           | 1.0990     |
| F0_in       | Assigned forward rate       | 1.1807     |
| R_USD       | Annual USD interest rate    | 4.51%      |
| R_FC        | Annual EUR interest rate    | 2.995%     |
| K_PUT       | Put strike price            | 1.0990     |
| K_CALL      | Call strike price           | 1.0990     |
| PREM_PUT    | Put premium per EUR         | $0.0245    |
| PREM_CALL   | Call premium per EUR        | $0.0448    |
| T_DAYS      | Settlement period           | 365 days   |

Source: Stage 4 Market Data Memo, Section 2.&#x20;

2026-11-20-scenario31-market-data-memo.md



Both interest rates are calculated using the ACT/360 convention, as required by the model specification.

**Time adjustment:**

\\[ T=\frac{365}{360}=1.013888889 \\]

**USD interest accumulation factor:**

\\[ 1+0.0451\left(\frac{365}{360}\right) =1.045726389 \\]

**EUR interest accumulation factor:**

\\[ 1+0.02995\left(\frac{365}{360}\right) =1.030365972 \\]

All intermediate calculations retain full precision, with final monetary results rounded to two decimal places.

## **3. Forward Hedge**

A forward contract allows the company to agree today to sell its EUR 9,900,000 receivable at a predetermined exchange rate in 365 days. This eliminates uncertainty regarding the amount of U.S. dollars the company will receive.

**Formula:**

\\[ USD\_{FWD}=FC\_{AMT}\times F_0 \\]

**Calculation:**

\\[ =9,900,000\times1.1807 \\]

\\[ \boxed{\\$11,688,930.00} \\]

| Description                          | Amount             |
| ------------------------------------ | ------------------ |
| EUR receivable                       | €9,900,000.00      |
| Contracted forward rate              | 1.1807             |
| Additional transaction costs assumed | $0.00              |
| **Net USD proceeds**                 | **$11,688,930.00** |

The forward hedge guarantees the same USD proceeds regardless of whether the euro appreciates or depreciates, assuming the contract is honored and the receivable is collected as expected.

The primary disadvantage is that the company cannot benefit from a future exchange rate exceeding the contracted forward rate.

## **4. Money-Market Hedge**

The money-market hedge involves borrowing euros today, converting the borrowed funds into U.S. dollars, and investing the U.S. dollars until settlement. When the customer pays the receivable, the company uses the euros to repay the loan.

### **Step 1: Calculate the EUR borrowing amount**

The company must borrow an amount that will grow to EUR 9,900,000 after 365 days.

\\[ Borrow\_{FC}=\frac{FC\_{AMT}}{1+R\_{FC}\times T} \\]

\\[ =\frac{9,900,000}{1+0.02995(365/360)} \\]

\\[ =\boxed{€9,608,236.56} \\]

### **Step 2: Convert the borrowed euros into USD**

\\[ USD\_{NOW}=Borrow\_{FC}\times S_0 \\]

\\[ =9,608,236.555647\times1.0990 \\]

\\[ =\boxed{\\$10,559,451.97} \\]

### **Step 3: Invest the USD proceeds for 365 days**

\\[ USD\_{MM}=USD\_{NOW}(1+R\_{USD}\times T) \\]

\\[ =10,559,451.974656 \left(1+0.0451\frac{365}{360}\right) \\]

\\[ =\boxed{\\$11,042,297.58} \\]

### **Step 4: Verify the EUR loan repayment**

\\[ 9,608,236.555647 \left(1+0.02995\frac{365}{360}\right) \\]

\\[ =€9,900,000.00 \\]

The customer's payment fully covers the principal and accrued interest on the euro loan.

| Description                        | Amount             |
| ---------------------------------- | ------------------ |
| Initial EUR borrowing              | €9,608,236.56      |
| EUR interest expense               | €291,763.44        |
| Total EUR loan repayment           | €9,900,000.00      |
| Initial USD investment             | $10,559,451.97     |
| USD interest earned                | $482,845.61        |
| **Net USD proceeds at settlement** | **$11,042,297.58** |

The money-market hedge eliminates exchange rate uncertainty but generates $646,632.42 less than the forward hedge. It also requires the company to borrow foreign currency and invest the converted proceeds.

## **5. Currency Put Option Hedge**

A currency put option gives the company the right, but not the obligation, to sell euros at a strike price of 1.0990 USD/EUR. If the euro depreciates below the strike price, the company can exercise the option. If the euro appreciates above the strike price, the company can allow the option to expire and convert the receivable at the more favorable spot rate.

### **Step 1: Calculate the upfront option premium**

\\[ Premium\_{PUT}=FC\_{AMT}\times PREM\_{PUT} \\]

\\[ =9,900,000\times0.0245 \\]

\\[ =\boxed{\\$242,550.00} \\]

### **Step 2: Calculate the future value of the premium**

The specification requires the upfront premium to be carried forward to settlement using the USD interest rate.&#x20;

spec (1).md



\\[ USD\_{PREMIUM,FV}=242,550 \left(1+0.0451\frac{365}{360}\right) \\]

\\[ =\boxed{\\$253,640.94} \\]

The financing or opportunity cost associated with the premium is:

\\[ 253,640.94-242,550=\\$11,090.94 \\]

### **Step 3: Calculate the minimum gross proceeds**

\\[ USD\_{PUT,GROSS}=FC\_{AMT}\times\max(S_T,K\_{PUT}) \\]

When the future spot rate is equal to or below the strike price:

\\[ =9,900,000\times1.0990 \\]

\\[ =\\$10,880,100.00 \\]

### **Step 4: Calculate minimum net proceeds**

\\[ USD\_{PUT}=USD\_{PUT,GROSS}-USD\_{PREMIUM,FV} \\]

\\[ =10,880,100-253,640.935625 \\]

\\[ =\boxed{\\$10,626,459.06} \\]

| Description                  | Amount             |
| ---------------------------- | ------------------ |
| Upfront put premium          | $242,550.00        |
| Premium financing cost       | $11,090.94         |
| Future value of premium      | $253,640.94        |
| Minimum gross proceeds       | $10,880,100.00     |
| **Minimum net USD proceeds** | **$10,626,459.06** |

The general formula for the put option hedge is:

\\[ \boxed{ USD\_{PUT}=9,900,000\max(S_T,1.0990) -253,640.935625 } \\]

The put option provides downside protection while maintaining the opportunity to benefit from euro appreciation. However, the option premium reduces the company's net proceeds regardless of whether the option is exercised.

## **6. Currency Call Option — Additional Reference**

The assigned scenario also provides a currency call option with a strike price of 1.0990 and a premium of $0.0448 per EUR.

Because the company expects to receive euros rather than purchase euros to satisfy a payable, a purchased call option is not an appropriate standalone hedge against euro depreciation. Nevertheless, its standalone net payoff can be calculated as specified in the model.&#x20;

spec (1).md



### **Step 1: Calculate the upfront call premium**

\\[ 9,900,000\times0.0448 =\boxed{\\$443,520.00} \\]

### **Step 2: Calculate the future value of the premium**

\\[ 443,520\left(1+0.0451\frac{365}{360}\right) \\]

\\[ =\boxed{\\$463,800.57} \\]

### **Step 3: Calculate the call option payoff**

\\[ USD\_{CALL,PAYOFF} =9,900,000\max(S_T-1.0990,0) \\]

### **Step 4: Calculate the net call payoff**

\\[ \boxed{ USD\_{CALL,NET}=9,900,000\max(S_T-1.0990,0) -463,800.568 } \\]

If the exchange rate remains unchanged or decreases, the call option expires without a positive gross payoff.

\\[ USD\_{CALL,NET}=0-463,800.568 \\]

\\[ =\boxed{-\\$463,800.57} \\]

The company would lose the future value of the premium while remaining exposed to a decline in the USD value of its euro receivable.

## **7. Unhedged Position**

For comparison, the company could choose not to hedge and convert the euros into U.S. dollars at the prevailing exchange rate in 365 days.

\\[ USD\_{UNHEDGED}=FC\_{AMT}\times S_T \\]

If the exchange rate remains unchanged:

\\[ =9,900,000\times1.0990 \\]

\\[ =\boxed{\\$10,880,100.00} \\]

If the euro depreciates by 5%:

\\[ =9,900,000\times1.04405 \\]

\\[ =\boxed{\\$10,336,095.00} \\]

If the euro appreciates by 5%:

\\[ =9,900,000\times1.15395 \\]

\\[ =\boxed{\\$11,424,105.00} \\]

The unhedged position avoids hedging premiums but exposes the company to the full effect of exchange rate fluctuations.

## **8. Covered Interest Rate Parity Analysis**

The model specification requires a comparison between the assigned bank forward quote and the theoretical forward rate implied by the spot exchange rate and the two interest rates.

**Formula:**

\\[ F\_{CIP}=S_0 \frac{1+R\_{USD}\times T} {1+R\_{FC}\times T} \\]

**Calculation:**

\\[ =1.0990 \frac{1+0.0451(365/360)} {1+0.02995(365/360)} \\]

\\[ =1.0990 \frac{1.045726389}{1.030365972} \\]

\\[ =\boxed{1.115383594} \\]

### **Forward rate discrepancy**

\\[ F_0-F\_{CIP} \\]

\\[ =1.1807-1.115383594 \\]

\\[ =\boxed{0.065316406} \\]

### **USD proceeds discrepancy**

\\[ USD\_{FWD}-USD\_{MM} \\]

\\[ =11,688,930-11,042,297.58 \\]

\\[ =\boxed{\\$646,632.42} \\]

**Interest rate parity validation**

Review required

Assigned bank forward rate

**1.1807**

CIP-implied forward rate

**1.1154**

Quoted rate above implied rate

**5.86%**

Difference in USD proceeds

**$646,632.42**

The assigned forward rate is substantially higher than the theoretical forward rate. According to the Stage 4 memo, possible explanations include differences in market observation dates, interest rate proxies, and bank pricing. Furthermore, government bond yields are used as proxies rather than actual corporate borrowing and investment rates.&#x20;

2026-11-20-scenario31-market-data-memo.md



This discrepancy does not necessarily indicate a calculation error or an executable arbitrage opportunity. However, the CFO should verify the assigned forward quote before entering into the contract.

Consistent with the model specification, the assigned forward rate of 1.1807 is retained rather than replaced with the theoretical rate.

## **9. Sensitivity Analysis**

The sensitivity analysis evaluates 11 possible future exchange rates, ranging from a 5% depreciation to a 5% appreciation relative to the current spot rate, in increments of 1%.

\\[ S_T=1.0990(1+\text{Percentage Change}) \\]

This follows the sensitivity plan established in the original model specification.&#x20;

spec (1).md



### **USD proceeds under each scenario**

All monetary amounts in the following table are in USD.

| FX change | Future spot | Unhedged      | Forward       | Money market  | Put option (net) |
| --------- | ----------- | ------------- | ------------- | ------------- | ---------------- |
| -5%       | 1.04405     | 10,336,095.00 | 11,688,930.00 | 11,042,297.58 | 10,626,459.06    |
| -4%       | 1.05504     | 10,444,896.00 | 11,688,930.00 | 11,042,297.58 | 10,626,459.06    |
| -3%       | 1.06603     | 10,553,697.00 | 11,688,930.00 | 11,042,297.58 | 10,626,459.06    |
| -2%       | 1.07702     | 10,662,498.00 | 11,688,930.00 | 11,042,297.58 | 10,626,459.06    |
| -1%       | 1.08801     | 10,771,299.00 | 11,688,930.00 | 11,042,297.58 | 10,626,459.06    |
| 0%        | 1.09900     | 10,880,100.00 | 11,688,930.00 | 11,042,297.58 | 10,626,459.06    |
| +1%       | 1.10999     | 10,988,901.00 | 11,688,930.00 | 11,042,297.58 | 10,735,260.06    |
| +2%       | 1.12098     | 11,097,702.00 | 11,688,930.00 | 11,042,297.58 | 10,844,061.06    |
| +3%       | 1.13197     | 11,206,503.00 | 11,688,930.00 | 11,042,297.58 | 10,952,862.06    |
| +4%       | 1.14296     | 11,315,304.00 | 11,688,930.00 | 11,042,297.58 | 11,061,663.06    |
| +5%       | 1.15395     | 11,424,105.00 | 11,688,930.00 | 11,042,297.58 | 11,170,464.06    |

### **FX hedging sensitivity comparison**

USD proceeds at settlement, in millions

Forward hedge

Money-market hedge

Put option

Unhedged

The forward and money-market hedge proceeds remain constant across all 11 scenarios. The put option proceeds remain constant when the future spot rate is equal to or below the strike price but increase when the euro appreciates.

The forward hedge generates the highest proceeds in every tested scenario, including the most favorable exchange rate scenario of 5% euro appreciation.

### **Call option sensitivity analysis**

The following amounts represent the standalone call option payoff, not the total receivable proceeds.

| FX change | Future spot | Gross call payoff | Net call payoff |
| --------- | ----------- | ----------------- | --------------- |
| -5%       | 1.04405     | $0.00             | -$463,800.57    |
| -4%       | 1.05504     | $0.00             | -$463,800.57    |
| -3%       | 1.06603     | $0.00             | -$463,800.57    |
| -2%       | 1.07702     | $0.00             | -$463,800.57    |
| -1%       | 1.08801     | $0.00             | -$463,800.57    |
| 0%        | 1.09900     | $0.00             | -$463,800.57    |
| +1%       | 1.10999     | $108,801.00       | -$354,999.57    |
| +2%       | 1.12098     | $217,602.00       | -$246,198.57    |
| +3%       | 1.13197     | $326,403.00       | -$137,397.57    |
| +4%       | 1.14296     | $435,204.00       | -$28,596.57     |
| +5%       | 1.15395     | $544,005.00       | $80,204.43      |

The call option generates a positive standalone net payoff in only one of the 11 tested scenarios. More importantly, it does not protect the company against depreciation of its euro receivable.

### **Interactive exchange rate comparison**

The following calculator allows the CFO to examine outcomes beyond the required ±5% sensitivity range.

Change in EUR/USD exchange rate

## **0.0%**

-15%

-5%

0%

+5%

+15%

Future spot exchange rate

**1.09900 USD/EUR**

Forward hedge

$11,688,930.00

Money-market hedge

$11,042,297.58

Put option

$10,626,459.06

Unhedged

$10,880,100.00

Standalone call net payoff

-$463,800.57

Highest total receivable proceeds

**Forward hedge**

Reset exchange rate

## **10. Break-Even Analysis**

Break-even exchange rates help determine how much the euro would need to appreciate before an alternative strategy becomes more profitable.

### **A. Put option versus forward hedge**

For the put option to generate the same net proceeds as the forward hedge, assuming the future spot rate is above the strike price:

\\[ 9,900,000S_T-253,640.935625 =11,688,930 \\]

Solving for the future exchange rate:

\\[ S_T=\frac{11,688,930+253,640.935625} {9,900,000} \\]

\\[ =\boxed{1.206320297} \\]

Required euro appreciation:

\\[ \left(\frac{1.206320297}{1.0990}-1\right) \times100 \\]

\\[ =\boxed{9.77\\%} \\]

The euro would need to appreciate by more than approximately 9.77% for the put option to outperform the forward hedge. This exceeds the upper limit of the specified sensitivity analysis.

### **B. Put option versus money-market hedge**

\\[ 9,900,000S_T-253,640.935625 =11,042,297.582102 \\]

\\[ S_T=\frac{11,042,297.582102+253,640.935625} {9,900,000} \\]

\\[ =\boxed{1.141003891} \\]

Required euro appreciation:

\\[ =\boxed{3.82\\%} \\]

This explains why the put option outperforms the money-market hedge in the +4% and +5% sensitivity scenarios.

### **C. Unhedged position versus forward hedge**

\\[ 9,900,000S_T=11,688,930 \\]

\\[ S_T=\boxed{1.1807} \\]

Required euro appreciation:

\\[ \left(\frac{1.1807}{1.0990}-1\right)\times100 \\]

\\[ =\boxed{7.43\\%} \\]

The unhedged position would outperform the forward hedge only if the euro appreciates by more than 7.43%.

### **D. Call option break-even**

\\[ 9,900,000(S_T-1.0990)=463,800.568 \\]

\\[ S_T=1.0990+\frac{463,800.568}{9,900,000} \\]

\\[ =\boxed{1.145848542} \\]

Required euro appreciation:

\\[ =\boxed{4.26\\%} \\]

### **Break-even summary**

| Comparison                             | Break-even rate | Required appreciation |
| -------------------------------------- | --------------- | --------------------- |
| Put vs. forward                        | 1.20632         | 9.77%                 |
| Put vs. money market                   | 1.14100         | 3.82%                 |
| Unhedged vs. forward                   | 1.18070         | 7.43%                 |
| Unhedged vs. money market              | 1.11538         | 1.49%                 |
| Standalone call net payoff equals zero | 1.14585         | 4.26%                 |

### **Appreciation required to reach break-even**

Within the tested appreciation range of 0% to 5%

## **11. Comparison of Hedging Strategies**

### **Net proceeds at an unchanged spot rate**

Forward hedge

$11,688,930.00

Money-market hedge

$11,042,297.58

Unhedged position

$10,880,100.00

Put option

$10,626,459.06

Assumes settlement spot rate of 1.0990 USD/EUR.

| Criteria                             | Forward        | Money market   | Put option     | Unhedged       |
| ------------------------------------ | -------------- | -------------- | -------------- | -------------- |
| Minimum proceeds within tested range | $11,688,930.00 | $11,042,297.58 | $10,626,459.06 | $10,336,095.00 |
| Maximum proceeds within tested range | $11,688,930.00 | $11,042,297.58 | $11,170,464.06 | $11,424,105.00 |
| Downside protection                  | Yes            | Yes            | Yes            | No             |
| Benefits from appreciation           | No             | No             | Yes            | Yes            |
| Upfront option premium               | None           | None           | $242,550       | None           |
| Foreign currency borrowing required  | No             | Yes            | No             | No             |
| Highest proceeds in tested scenarios | 11/11          | 0/11           | 0/11           | 0/11           |

Even at the highest tested exchange rate of 1.15395, the forward hedge provides:

\\[ 11,688,930-11,170,464.06 =\boxed{\\$518,465.94} \\]

more than the put option, and:

\\[ 11,688,930-11,424,105 =\boxed{\\$264,825.00} \\]

more than the unhedged position.

## **12. Independent Calculation Validation**

After independently calculating the outcomes, I compared the results with the figures reported in the Stage 4 Market Data Memo.

| Calculation                | Independently calculated | Stage 4 memo   | Status |
| -------------------------- | ------------------------ | -------------- | ------ |
| Forward proceeds           | $11,688,930.00           | $11,688,930.00 | PASS   |
| Money-market proceeds      | $11,042,297.58           | $11,042,297.58 | PASS   |
| Minimum gross put proceeds | $10,880,100.00           | $10,880,100.00 | PASS   |
| Financed put premium       | $253,640.94              | $253,640.94    | PASS   |
| Minimum net put proceeds   | $10,626,459.06           | $10,626,459.06 | PASS   |
| CIP-implied forward rate   | 1.1154                   | 1.1154         | PASS   |
| Money market minus forward | -$646,632.42             | -$646,632.42   | PASS   |

The independently calculated results agree with all seven reported figures in the Stage 4 Market Data Memo.&#x20;

2026-11-20-scenario31-market-data-memo.md



The sensitivity validation also produces the following results:

All ten required model inputs are available.

PASS

All 11 sensitivity scenarios are included.

PASS

Sensitivity endpoints are -5% and +5%.

PASS

Forward proceeds remain constant.

PASS

Money-market proceeds remain constant.

PASS

Put proceeds remain constant at or below the strike.

PASS

Put proceeds increase above the strike.

PASS

Option premiums include settlement-date financing costs.

PASS

Forward proceeds match the Scenario 31 reference amount.

PASS

Assigned forward rate differs substantially from the CIP-implied rate.

REVIEW

## **13. Recommendation to the CFO**

**I recommend hedging 100% of the EUR 9,900,000 receivable using a 365-day forward contract at the assigned exchange rate of 1.1807 USD/EUR, subject to verification of the bank's quote.**

The forward contract would allow the company to lock in USD proceeds of $11,688,930.00, eliminating the uncertainty associated with future exchange rate movements. This strategy generates $646,632.42 more than the money-market hedge and $1,062,470.94 more than the put option if the exchange rate remains unchanged.

Although the put option provides greater flexibility by allowing the company to benefit from euro appreciation, the euro would need to appreciate by approximately 9.77% before the put option becomes more profitable than the forward contract. This level of appreciation exceeds the specified sensitivity range of ±5%. Additionally, the put option requires an upfront premium of $242,550.00, which reduces the company's net proceeds.

The money-market hedge also provides certainty regarding future USD proceeds. However, it requires additional borrowing and investment arrangements while producing a lower financial return than the assigned forward contract.

Remaining unhedged would expose the company to unnecessary exchange rate risk, while purchasing a call option would not provide appropriate downside protection for a euro-denominated receivable.

Before executing the forward contract, the CFO should confirm that the assigned forward rate of 1.1807 is available and executable. The significant difference between the assigned forward rate and the covered interest parity rate of 1.1154 raises concerns regarding the comparability of the market inputs. If the forward quote cannot be confirmed, management should obtain updated quotes and reevaluate the forward and money-market alternatives.

Overall, assuming the assigned forward rate is valid, the forward hedge provides the strongest combination of financial return, cash flow certainty, and downside protection.

## **14. Limitations and Assumptions**

This analysis is subject to the following limitations:

- Government bond yields are used as proxies for actual corporate borrowing and investment rates.
- The forward rate and option premiums are retained from the assigned scenario and have not been independently verified against executable market quotes.
- The analysis assumes no additional transaction fees, borrowing spreads, or other hedging costs.
- The customer is assumed to pay the entire EUR 9,900,000 receivable on the expected settlement date.
- The sensitivity analysis does not assign probabilities to future exchange rates. Therefore, the results represent conditional outcomes rather than probability-weighted expected returns.
- The unhedged benchmark and break-even analysis were added to support the CFO's decision, using only the supplied inputs.
- The Excel workbook itself was not provided, so the workbook's actual named ranges, cell formulas, and potential Excel errors could not be independently inspected.

No external market data, websites, or additional documents were used in this analysis. The recommendation is based exclusively on the two supplied documents and the independently calculated results. It is a scenario-based financial analysis; I'm not a financial advisor.

## **15. Source Documents**

1. *FX Hedging Model Specification* — `spec (1).md`
2. *Stage 4: Market Data Memo, Scenario 31 — Turbine-Gearbox, November 20, 2026* — `2026-11-20-scenario31-market-data-memo.md`