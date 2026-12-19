# jb-hifi-fcff-valuation
Objective
Estimate JB Hi-Fi's intrinsic value per share using Free Cash Flow to the Firm (FCFF) for FY2027-FY2029 and compare it with the market price on the valuation date.
Method
1. Forecast: extended an earlier three-statement forecast to FY2027-FY2029.
2. Cost of capital: calculated 35 monthly returns (Aug 2023 - Jun 2026) for JBH and the S&P/ASX 200 from Yahoo Finance prices; built cost of equity and WACC (base case 9.77%).
3. FCFF: EBIT x (1 - tax) + depreciation - capex - change in working capital.
4. Terminal value: Gordon Growth at 3% perpetual growth.
5. Valuation: enterprise value, less projected net debt, divided by weighted-average shares.
6. Sensitivity: beta, perpetual growth and EBIT margin scenarios.
Results
Scenario	Value per share	vs market price (A$79)
Base case (3% growth, prescribed beta 0.8)	A$124.08	    +57.06%
Perpetual growth                            2%	A$112.39	+42%
Perpetual growth                            4%	A$139.81	+77%
Regression beta 1.3 (WACC about 12.8%)	    A$92.21	      +17%

Conclusion: the model points to possible undervaluation, but the result depends heavily on assumptions.
Limitations I identified
•	Terminal value is about 82.1% of enterprise value, so the answer is very sensitive to growth and the discount rate.
•	Forecast cash is a balancing figure from the balance sheet, not a separately modelled cash flow. Projected average net cash (A$2,215m) is far above FY2026 actual net cash (A$206.5m), which pushes the equity weight above 100% and the WACC up.
•	Forecast capex is held at zero because PPE is held constant in the supplied forecast.
•	So A$124.08 is a model-dependent estimate, not a price target.
Tools
Microsoft Excel (formula-driven model across Input and Assumptions, Prices and Returns, Beta and Cost of Capital, FCFF, Sensitivity and Scenarios sheets), Yahoo Finance data.

