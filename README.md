# ECO423: Financial Economics & Risk Management

Welcome to the **ECO423** course repository. This repository contains the project reports and computational models developed for the course assignments. 

---

## 👥 Authors (Group Members)

* **Aditya Singh** (Roll No: 240069)
* **Ketan** (Roll No: 240539)
* **Manish Kajla** (Roll No: 240622)
* **Utkarsh Singh** (Roll No: 241118)
* **Vaibhav Kalyan** (Roll No: 241125)

---

## 📂 Repository Contents

This repository is organized into two main projects, each consisting of a comprehensive PDF report and an accompanying Excel calculation/data model file.

```
.
├── India__Investment_Outlook.pdf       # Country Investment Outlook Report (India)
├── India.xlsx                          # Macroeconomic data models & projections
├── ECO423_Assignment_3.pdf            # Risk Measurement Report (Qantas Case Study)
├── Assignment_3_Calculations.xlsx     # Risk models, GARCH(1,1), & Monte Carlo sheets
└── README.md                           # Repository documentation (this file)
```

---

## 📈 Project 1: Country Investment Outlook — India
*Date: June 13, 2025*

This project analyzes India's position as a prominent destination for global capital, assessing its macroeconomic outlook, key sectoral trends, and investment risks.

### Key Highlights
* **Macroeconomic Outlook:** Detailed analysis of GDP growth (projected at $6.5\% - 7.2\%$ CAGR over 5 years), targeted CPI inflation ($4\% - 6\%$), and fiscal policy targets (FY26 fiscal deficit target of $4.5\%$).
* **Structural Advantages:** Focuses on the demographic dividend (65% population under 35), digitization initiatives (UPI, JAM, ONDC), infrastructure policies, and capital access.
* **Sectoral Analysis:** Real estate trends ranking (Tier II/III city growth, corridor values), financial services (bullish), healthcare (very bullish), manufacturing (PLI-led), and energy/renewables.
* **Sustainability & ESG:** Clean energy targets (500 GW non-fossil capacity by 2030) and the road to net-zero by 2070.

### Associated Files
* 📄 **Report:** [India__Investment_Outlook.pdf](India__Investment_Outlook.pdf)
* 📊 **Excel Workbook:** [India.xlsx](India.xlsx) (Contains data models and numerical projections supporting the investment thesis)

---

## ✈️ Project 2: Measuring the Risks for Domestic Airlines — Qantas Case Study
*Date: July 10, 2025*

This project presents a financial risk management framework to measure and hedge operational risks for domestic airlines, focusing on a case study of **Qantas Airways**. It models the joint risk exposures to **jet fuel prices (USD)** and **exchange rate volatility (AUD/USD)**.

### Key Highlights
* **Earnings Before Tax (EBT) Estimation:** Computes the baseline monthly EBT under adjusted flight volumes and variable costs for April 2021.
* **Descriptive Returns Statistics:** Analysis of monthly and annualized log-returns, highlighting volatility clustering and fat tails.
* **Downside Probability:** Calculates the theoretical probability ($2.12\%$) vs. empirical probability ($2.75\%$) of monthly jet kerosene returns falling below $-23\%$, highlighting downside risk underestimation when assuming normality.
* **Correlation Analysis:** Evaluates the $-0.31$ negative correlation between jet fuel prices and the AUD/USD exchange rate, identifying a partial natural hedge.
* **Minimum Variance Hedging:** Computes optimal hedge ratios for jet fuel exposure (recommending a short hedge of approximately 10,940 units) and currency exposure.
* **Monte Carlo Simulation:** Simulates 10,000 paths for a 12-month earnings forecast using bivariate normal returns and Cholesky decomposition, estimating Earnings-at-Risk (EaR) at $95\%$ confidence (AUD 460.7k).
* **GARCH(1,1) Modeling:** Implements Python models to analyze time-varying conditional volatility and persistence.

### Associated Files
* 📄 **Report:** [ECO423_Assignment_3.pdf](ECO423_Assignment_3.pdf)
* 📊 **Excel Workbook:** [Assignment_3_Calculations.xlsx](Assignment_3_Calculations.xlsx) (Contains full calculation sheets, Monte Carlo paths, and the correlation analysis models)
