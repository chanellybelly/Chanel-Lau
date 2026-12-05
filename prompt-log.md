# Prompt log

## 2026-10-01
- **Asked:** Step-by-step help completing Phase 0 (GitHub portfolio repo setup), including expanding my bio and drafting AGENTS.md from my resume.
- **Produced:** A draft bio for README.md, a draft AGENTS.md, and this first log entry.
- **What was wrong / how it was caught:** The AI could not open the course's AI conventions page, so the Naming section was written from the portfolio repo page instead. I need to compare it with the course page before relying on it.





## October 29, 2026 — FX Hedging Stage 1: Executive Brief

**AI Tool Used:** ChatGPT

**Purpose:** To better understand foreign exchange risk, explore different hedging strategies, and support the preparation of an executive brief.

**How AI Was Used:** ChatGPT was used to provide background information on foreign exchange exposure and explain the differences between forward contracts, money-market hedges, and currency options. It also assisted with organizing and drafting the executive brief in a clear and professional format.

**My Contribution:** I guided the direction and focus of the executive brief, including the comparison of hedging strategies and the importance of managing exchange rate uncertainty. I also requested revisions to improve the tone, readability, and overall presentation for a CFO.

**Reflection:** AI was a helpful resource for understanding financial concepts and presenting information in a structured way. However, it is important to evaluate the information provided and support the final hedging recommendation with financial calculations and market data in the following stages.



## November 6, 2026 — FX Hedging Stage 2: Model Specification

**AI Tool Used:** ChatGPT

**Purpose:** To help review my FX hedging model specification and make sure the inputs, calculations, and assumptions were clearly explained before building the Excel workbook.

**How AI Was Used:** ChatGPT helped explain the requirements for the model specification and provided feedback on the different sections. I reviewed the suggestions and made changes to better reflect my assigned scenario.

**Draft-to-Fix Example:**

- **Original Issue:** My initial specification used general example values instead of the financial information from my assigned Scenario 31. It also did not include a Legend/Key worksheet.
- **Revision Made:** I updated the model to include the EUR 9,900,000 receivable, 365-day settlement period, 1.1807 forward rate, and assigned option premiums. I also added the Legend/Key worksheet to the tab architecture.
- **Result:** These changes made the specification more accurate and specific to my project, while also making the future Excel model easier to follow.

**My Contribution:** I reviewed the assignment requirements and the scenario provided by my professor, updated the specification in GitHub, and checked that the calculations and assumptions were consistent.

**Reflection:** This stage helped me understand why planning a financial model is important before actually building it. ChatGPT was useful for explaining the requirements and reviewing my work, but I was responsible for evaluating the information and making the final changes.





## Stage 3 — FX Hedging Model Build and Audit

**Date:** November 13, 2026  
**AI Tool:** ChatGPT  
**Scenario:** 31 — Turbine-Gearbox

### Prompt 1 — Understanding the Model Requirements

**Purpose:** I used AI to help me understand the Stage 3 requirements and how to apply my Stage 2 specification to an Excel workbook.

**AI Assistance:** AI helped explain the workbook structure, required calculations, named ranges, and validation checks. I used this guidance along with my Stage 2 specification to understand how the different hedging strategies should be organized.

**Decision:** Used the guidance as a reference when reviewing the workbook requirements.

### Prompt 2 — Excel Model Development

**Purpose:** I used AI to assist with building the Excel workbook based on my Stage 2 specification.

**AI Assistance:** AI generated an initial Excel workbook using the formulas and assumptions outlined in my specification. I reviewed the workbook to better understand how the forward contract, money-market hedge, and currency put option calculations worked.

**Decision:** Used the workbook as a starting point and reviewed its calculations and organization.

### Prompt 3 — Reviewing Calculations and Troubleshooting

**Purpose:** I wanted to check whether the workbook calculations were consistent with my original specification.

**AI Assistance:** AI helped explain the results of the three hedging strategies and identify potential issues. During the review, I noticed areas requiring attention, including currency formatting, text visibility, and differences between the quoted and implied forward rates.

**Decision:** Used the feedback to evaluate the workbook and identify areas for improvement.

### Prompt 4 — Build Audit Analysis

**Purpose:** I used AI as a reference to help organize my audit findings and understand how to document the results.

**AI Assistance:** AI helped explain the importance of checking formulas, assumptions, sensitivity analysis, and formatting. I reviewed the identified issues and documented the observations in my Stage 3 audit report.

**Decision:** Used the explanations and audit structure to support my analysis.

### Reflection

For Stage 3, I used AI as a resource to help me understand the financial concepts, review calculations, and troubleshoot potential issues. It was especially helpful when working with the money-market hedge, option premium calculations, and sensitivity analysis. I also learned the importance of reviewing AI-generated outputs instead of assuming everything is correct. This stage helped me better understand how the different hedging strategies work and how to evaluate an Excel model for accuracy and consistency.




## Stage 4 — Market Data and Population

**Date:** November 20, 2026

**AI Tool:** ChatGPT

### Purpose
I used ChatGPT and AI as supporting resources to research
relevant market data, identify reliable financial sources,
and strengthen my understanding of foreign exchange
hedging and covered interest parity.

### Research and Learning
- Identify reliable sources for exchange rates and
  international interest rates.
- Understand the reasoning behind selecting appropriate
  interest rate proxies.
- Clarify the covered interest parity formula and its
  application to the assigned scenario.
- Gain a better understanding of sensitivity analysis
  and financial model validation.

### Application and Verification
I applied the market data to my existing Excel workbook
and reviewed the updated hedge calculations. AI served
as an additional reference when reviewing the results
and understanding the difference between the assigned
bank forward rate and the CIP-implied forward rate.

I also compared the workbook results with the FX Hedging
Lab and reviewed the sensitivity checks.

### Reflection
Stage 4 strengthened my understanding of how market
conditions affect foreign exchange hedging strategies.
Using AI as a supporting resource helped me better
understand the financial concepts, identify relevant
research sources, and recognize the importance of
validating and documenting market assumptions.






## Stage 5 – Validation and Decision Memo

**Date:** December 4, 2026

**AI Tool Used:** ChatGPT

### Prompt 1: Independent LLM Analysis

Using only the two attached documents, independently compute all FX hedging outcomes for the assigned scenario and recommend a hedging strategy to the CFO. Show your calculations and explain the reasoning behind your recommendation.

### Purpose

The purpose of this prompt was to test whether my Stage 2 specification and Stage 4 market data memo contained enough information to reproduce the hedging calculations without relying on my Excel workbook.

### Validation and Findings

I used the independent AI response as a reference to evaluate the results from my Stage 4 workbook. The main hedging outcomes were consistent, and the forward hedge provided the highest USD proceeds across all 11 sensitivity scenarios.

I also used ChatGPT to help identify potential limitations in my original specification and better understand the difference between the assigned forward rate and the interest parity-implied forward rate.

### Decision Memo

Based on the financial results and sensitivity analysis, I selected the forward hedge as the recommended strategy because it provided the highest proceeds while eliminating exchange rate uncertainty. I used AI to support my analysis and assist with organizing and communicating my findings in the decision memo.

### Reflection

This stage helped me better understand the importance of validating financial models and evaluating the advantages and disadvantages of different hedging strategies. I also realized that my original specification could have been more detailed regarding the call option and unhedged position.

AI served as a supporting tool for interpreting results, identifying areas for improvement, and developing the written analysis. Ultimately, the recommendation was based on the financial results, sensitivity analysis, and assumptions documented throughout the project.
