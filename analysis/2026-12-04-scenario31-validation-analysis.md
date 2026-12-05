# Stage 5: Validation Analysis

**Scenario:** 31 — Turbine-Gearbox  
**Date:** December 4, 2026  
**Market data date:** November 20, 2026

## 1. Fresh LLM execution

The Stage 2 specification and Stage 4 market-data memo were supplied to a fresh ChatGPT conversation without the Excel workbook. The prompt was: “Using only the two attached documents, independently compute all FX hedging outcomes for the assigned scenario and recommend a hedging strategy to the CFO. Show your calculations and explain the reasoning behind your recommendation.” The supplied response is preserved in the [raw LLM output](2026-12-04-scenario31-llm-output.md). The model recommended the forward hedge, conditional on confirming the assigned quote. The memo supplied to the LLM already reported several baseline outcomes, so this is a test of document usability rather than a fully blind numerical replication.

## 2. Comparison with the workbook

The ten named ranges in `Inputs!C6:C15` match the market-data memo. I compared the LLM results with the saved Stage 4 workbook values and inspected the corresponding formulas. The three points below are the lower endpoint, unchanged spot and upper endpoint. Amounts are USD; call results are standalone net payoffs, not total receivable proceeds.

| FX change / future spot | Strategy | LLM result | Excel saved result | Difference | Workbook location / diagnosis |
|---|---|---:|---:|---:|---|
| -5% / 1.04405 | Forward | 11,688,930.00 | 11,688,930.00 | 0.00 | Sensitivity!C6 |
| -5% / 1.04405 | Money market | 11,042,297.58 | 11,042,297.58 | 0.00 | Sensitivity!D6 |
| -5% / 1.04405 | Put | 10,626,459.06 | 10,626,459.06 | 0.00 | Sensitivity!E6 |
| -5% / 1.04405 | Call (standalone net) | -463,800.57 | N/A | N/A | Not stored; formula extension |
| -5% / 1.04405 | Unhedged | 10,336,095.00 | N/A | N/A | Not stored; benchmark derived |
| +0% / 1.09900 | Forward | 11,688,930.00 | 11,688,930.00 | 0.00 | Sensitivity!C11 |
| +0% / 1.09900 | Money market | 11,042,297.58 | 11,042,297.58 | 0.00 | Sensitivity!D11 |
| +0% / 1.09900 | Put | 10,626,459.06 | 10,626,459.06 | 0.00 | Sensitivity!E11 |
| +0% / 1.09900 | Call (standalone net) | -463,800.57 | -463,800.57 | 0.00 | Option Hedge!B19 |
| +0% / 1.09900 | Unhedged | 10,880,100.00 | N/A | N/A | Not stored; benchmark derived |
| +5% / 1.15395 | Forward | 11,688,930.00 | 11,688,930.00 | 0.00 | Sensitivity!C16 |
| +5% / 1.15395 | Money market | 11,042,297.58 | 11,042,297.58 | 0.00 | Sensitivity!D16 |
| +5% / 1.15395 | Put | 11,170,464.06 | 11,170,464.06 | 0.00 | Sensitivity!E16 |
| +5% / 1.15395 | Call (standalone net) | 80,204.43 | N/A | N/A | Not stored; formula extension |
| +5% / 1.15395 | Unhedged | 11,424,105.00 | N/A | N/A | Not stored; benchmark derived |

The forward, money-market and put results also match at all 11 sensitivity points to the cent. The base-case standalone call agrees. For the other two call scenarios, extending the formula in `Option Hedge!B17:B19` gives −$463,800.57 and $80,204.43, respectively, matching the LLM. The unhedged benchmark is not in the workbook; multiplying `FC_AMT` by each future spot gives $10,336,095.00, $10,880,100.00 and $11,424,105.00, matching the LLM. These five missing workbook outputs are coverage gaps, not observed numerical errors. No Excel results are invented for missing cells.

All six input checks, the forward reference check and all five sensitivity checks have saved PASS values. The inspected calculation formulas follow the named-range specification. The parity check correctly reports REVIEW MARKET ASSUMPTIONS. The saved workbook was inspected but not re-executed in Excel. Some Cover, Inputs and Notes & Assumptions descriptions still refer to Stage 3 placeholders or outdated sources, despite correct updated numerical values. These are workbook documentation errors.

## 3. Hand verification (calculator arithmetic)

Use simple ACT/360 interest, with `T_DAYS/360 = 365/360 = 1.013888889`. The USD factor is 1.045726388889 and the EUR factor is 1.030365972222. Keep full precision until the final displayed answer.

| Outcome / step | Named-range calculation and substitution | Recomputed result | Workbook reference |
|---|---|---:|---|
| Forward | `FC_AMT × F0_in` = 9,900,000 × 1.1807 | $11,688,930.00 | Forward Hedge!B8 |
| MM: borrow EUR | `FC_AMT / (1 + R_FC × T_DAYS/360)` = 9,900,000 / (1 + 0.02995 × 365/360) | €9,608,236.56 | Money Market Hedge!B9 |
| MM: convert | `Borrow_FC × S0_in` = 9,608,236.555646691 × 1.0990 | $10,559,451.97 | Money Market Hedge!B10 |
| MM: invest USD | `USD_NOW × (1 + R_USD × T_DAYS/360)` = 10,559,451.974655714 × (1 + 0.0451 × 365/360) | $11,042,297.58 | Money Market Hedge!B12 |
| Put: gross at unchanged spot | `FC_AMT × MAX(S_T,K_PUT)` = 9,900,000 × MAX(1.0990,1.0990) | $10,880,100.00 | Option Hedge!B10 |
| Put: upfront premium | `FC_AMT × PREM_PUT` = 9,900,000 × 0.0245 | $242,550.00 | Derived input cost |
| Put: financed premium | 242,550 × (1 + 0.0451 × 365/360) | $253,640.94 | Option Hedge!B11 |
| Put: net | 10,880,100 − 253,640.935625 | $10,626,459.06 | Option Hedge!B12 |
| Call: financed premium | 9,900,000 × 0.0448 × (1 + 0.0451 × 365/360) | $463,800.57 | Option Hedge!B18 |
| Call: net at unchanged spot | 9,900,000 × MAX(1.0990 − 1.0990,0) − 463,800.568 | −$463,800.57 | Option Hedge!B19 |

All directly comparable recomputed amounts match saved workbook values to the cent. The calculations above are independently reproducible; the student should personally repeat them with a calculator before submitting.

## 4. Covered interest parity reconciliation

`F_implied = S0_in × (1 + R_USD × T_DAYS/360) / (1 + R_FC × T_DAYS/360)`

= 1.0990 × (1 + 0.0451 × 365/360) / (1 + 0.02995 × 365/360) = 1.1153835942 USD/EUR.

Quoted minus implied = 1.1807 − 1.1153835942 = 0.0653164058 USD/EUR. Multiplying by €9,900,000 gives $646,632.42. The workbook reports the reverse USD difference (money market minus forward), −$646,632.42. Both signs are consistent with their definitions. The gap is not a formula error. The assigned quote may not be contemporaneous with the market inputs, and government yields are imperfect proxies for executable corporate borrowing and investment rates. Verify the quote before trading.

## 5. Specification retrospective

The fresh LLM response showed that the specification was clear enough to reproduce the three main hedging strategies. It correctly used USD per EUR, the 365/360 year fraction, the updated strikes and the financed option premiums. No material arithmetic differences were found in the comparable outcomes. However, the market-data memo already included several expected results, so matching those numbers alone is not strong evidence that the LLM calculated them independently. The separate calculator checks provide a stronger basis for validating the outputs.

One weakness was that the original specification focused mainly on the forward, money-market and put hedges. Although it explained the call as a reference calculation, it did not require call sensitivity or an unhedged benchmark. The LLM added these to make the comparison more useful. Those additions were reasonable, but the workbook did not contain all of the corresponding results. A second version would explicitly require the unhedged proceeds and standalone call net payoff at each of the 11 sensitivity points. It would distinguish standalone derivative profit or loss from total cash received on the invoice so that they are not ranked as if they were the same measure.

Another improvement would be to require Stage 4 updates to the workbook's explanatory labels and source notes whenever the inputs change. The current workbook still contains references to the old spot and interest-rate placeholders and earlier source plans. Version 2 would require a source, date, quote status and rate-basis explanation for each market input, a clear parity-gap sign convention, and rounding only after full-precision calculations. Finally, I would separate the input-only market-data table from the expected results used for validation. This would make the next fresh-LLM test more independent while keeping a separate audit record of the expected answers.

## Sources

- [Stage 2 specification](../capabilities/fx-hedging/spec.md)
- [Stage 4 market-data memo](../data/2026-11-20-scenario31-market-data-memo.md)
- [Stage 4 workbook](../capabilities/fx-hedging/model.xlsx.xlsx)
- [Raw LLM response](2026-12-04-scenario31-llm-output.md)
