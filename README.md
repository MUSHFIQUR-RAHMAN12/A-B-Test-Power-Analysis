A/B Test Power Analysis and Hypothesis Testing

Lab 7 for Marketing Analytics (DS 4115), Fall 2026, United International University.

Author: Mushfiqur Rahman (ID: 0152330090)

Overview

This project evaluates a simulated website redesign. It compares the current page (Control) with the new page (Treatment) on conversion rate and revenue per visitor, using Python and a spreadsheet.

Files
File	Description
Lab7_AB_Testing_Power_Stats.ipynb	Data generation, power analysis, hypothesis tests and recommendation
Lab7_AB_Verification.xlsx	Formula-based check of the results (AB_Verification tab)
website_ab_test_results.csv	Visitor-level synthetic data (7,000 rows)
ab_test_summary_for_sheets.csv	Per-variant summary used in the spreadsheet
How to run
bash
pip install pandas numpy scipy statsmodels jupyter
jupyter notebook Lab7_AB_Testing_Power_Stats.ipynb

You can also upload the notebook to Google Colab. Run all cells from top to bottom. The random seed is 42, and running the notebook recreates both CSV files.

Method
Sample size from Cohen's h and NormalIndPower (α = 0.05, power = 0.80)
Chi-Square test and two-proportion z-test for conversion
Welch's t-test for revenue per visitor
95% confidence intervals for both differences
Results

The required sample size is 3,366 visitors per variant. The test used 3,500.

Metric	Control	Treatment	Difference (95% CI)	p-value
Conversion rate	8.26%	10.57%	+2.31 points (0.95 to 3.68)	0.0009 (z-test)
Revenue per visitor	$4.18	$5.55	+$1.38 ($0.59 to $2.16)	0.0006 (Welch)
Recommendation

Ship the redesign, and monitor refunds, average order value, checkout errors and page load time after launch.

Limitations

The data is synthetic, so these results do not describe a real website. Average order value among buyers did not differ significantly (p = 0.29).
