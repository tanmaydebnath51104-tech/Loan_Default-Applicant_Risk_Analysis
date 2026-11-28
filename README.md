Loan Default & Applicant Risk Analysis

Power BI | Credit Risk Analytics | Lending Portfolio 2013 to 2018

A three-page Power BI dashboard and analyst report on a loan portfolio of 255,347 loans worth 32.58bn. The analysis looks at loan amounts, default rates, applicant demographics and financial risk metrics to find where credit risk is concentrated and whether lending policy reflects it.

Author: Tanmay Debnath

Table of Contents
Project Overview
Dataset
Data Model
Dashboard Pages
Key Findings
Metric Definition Notes
Recommendations
Roadmap and KPIs
Tools & Skills
Repository Contents
How to Use
Future Work
Project Overview
Item	Detail
Portfolio	255,347 loans, 32.58bn total loan amount
Period	1 Jan 2013 to 31 Dec 2018
Overall default rate	about 11.6%
Dashboard pages	3
Tool	Microsoft Power BI Desktop
Dataset

Raw file: Loan_Default_Applicant_Risk_Raw_Data.csv (19 columns, no missing values, LoanID unique)

Group	Fields
Loan	LoanID, LoanAmount, InterestRate, LoanTerm, LoanPurpose (Home, Business, Education, Auto, Other), Loan Date (DD/MM/YYYY)
Applicant	Age, Income, Education, EmploymentType, MaritalStatus, HasMortgage, HasDependents, HasCoSigner
Credit	CreditScore, NumCreditLines, MonthsEmployed, DTIRatio
Outcome	Default (1 = defaulted, 0 = repaid)

Note on the data file: The dashboard figures in this project were built on the full dataset of 255,347 rows. The CSV in this repository is a reduced, stratified 68% sample (173,636 rows, about 18.6 MB) created to stay under file-size limits. It keeps the same default rate (11.6%), but totals computed from it (for example total loan amount) will be lower than the dashboard figures.

Data Model

Calculated columns in Power BI (Loan_default table):

Column	Definition
Year	Year of the loan date
Age Groups	Teen (19 and under), Adults (20 to 39), Middle Age Adults (40 to 59), Senior Citizens (60 and over)
Credit Score Bins	Very Low (up to 400), Low (401 to 450), Medium (451 to 650), High (above 650)
Income Bracket	Low (under 30,000), Medium (30,000 to 59,999), High (60,000 and above)

Main DAX measures: Loan Amount by Purpose, Average Income by Employment type, Default rate by Employment type, Average Loan by Age Group, Default Rate by Year, Median loan by credit score bin, Total Loan by credit bin, Loans by Education type, YOY Loan Amount Change, YOY Default Loans Change, YTD Loan Amount.

Dashboard Pages
Page	Visuals
Loan Default & Overview	Loan amount by purpose, average income by employment type, default rate by employment type, average loan by age group, default rate by year
Applicant Demographics & Financial Profile	Median loan by credit score category, average high-credit loan by age group and marital status, adult loans by credit bin, middle-age loans by mortgage/dependents, number of loans by education
Financial Risk Metrics	Year-over-year change in defaults and loan amount, YTD loan amount by credit bin and marital status, decomposition trees by income bracket and employment type
Key Findings
The portfolio is evenly spread. Loan amounts differ by under 1.5% across purpose, age group and education level. Home loans lead at 6,545M (about 20% of the book) and Other is lowest at 6,498M.
Employment type is the clearest risk signal. Unemployed borrowers default most and full-time borrowers least, even though average income differs by only about 0.75% (82,890 for full-time vs 82,272 for unemployed).
Defaults are stable but cyclical. The yearly default rate stays within 11.50% to 11.75%, peaking in 2016 (11.748%) and lowest in 2014 and 2017.
Loan size does not follow credit quality. The Low credit category has the highest median loan (128,397) and High credit the lowest (127,149), although the differences are small.
Income is concentrated. High-income borrowers hold 21.73bn of 32.58bn (66.7%), Medium 7.21bn (22.1%) and Low 3.63bn (11.1%).
Defaults swing more than lending. Year-over-year changes in defaulted loans (from -2.8 to +2.7) are larger than changes in loan amount (from -1.5 to +1.7) in every year shown.
Unemployed borrowers receive the most loan value in both the Medium and Low income brackets while also showing the highest default rate, which is a flag for underwriting.
Metric Definition Notes
Item	Detail
Default rate by employment type	The dashboard measure divides each group's defaults by all loans, so the values (2.36% to 3.39%) show each group's contribution to the overall 11.6% default rate, not the group's own default rate. Dividing by each group's own loans gives about 9.5% (full-time), 11.5% (self-employed), 12.0% (part-time) and 13.6% (unemployed). The ranking is the same, but the gap between unemployed and full-time is about 4 points, not 1.03
Default rate by year	Correct: defaults divided by loans in that year (about 11.6%)
YoY default change	Tracks the change in the number of defaulted loans, not the change in the default rate, and should be labelled clearly
Unequal credit bins	Bin widths differ (Very Low spans about 100 score points, Medium about 200), so bin totals partly reflect bin width
Chart scales	Several charts use truncated axes and smoothed area lines that exaggerate small differences
Units	Currency is not labelled on the dashboards
Typo	"Chnage" in the YoY default chart title on page 3
Recommendations
Tighten underwriting for unemployed applicants: add income verification, lower limits or a co-signer.
Introduce credit-tier loan caps: cap and price loans by credit tier.
Rebalance the credit mix: set an exposure limit on Low and Very Low credit bins.
Reduce income concentration: stress-test the high-income book and grow Medium-income products.
Build an early-warning system: alert when year-over-year default change exceeds +2.0.
Develop a predictive default model: score risk using employment, credit, income, age and marital status.
Roadmap and KPIs
Timeframe	Actions
0 to 30 days	Fix dashboard labels and metric definitions; add currency and default-rate definitions; set baseline KPIs by employment and credit tier
30 to 90 days	Pilot stricter checks for unemployed applicants; test credit-tier loan caps; launch a monthly early-warning view
90 to 180 days	Build and validate the default model; review mix against exposure limits; re-assess pricing using model scores

KPIs to track: default rate by employment type, median loan by credit tier, year-over-year default change, and share of loan value in Low and Very Low credit bins.

Tools & Skills
Microsoft Power BI Desktop: DAX measures, calculated columns, decomposition trees, time intelligence (YTD, YoY)
Data segmentation: age, credit score and income bands
Risk analytics: default rate, concentration and exposure analysis
Business reporting: Word report and PowerPoint deck
Repository Contents
Loan-Default-Risk-Analysis/
├── README.md
├── Loan_Default_Applicant_Risk_Raw_Data.csv                  # Reduced 68% stratified sample (173,636 rows)
├── Loan_Default___Applicant_Risk_Analysis_PBI.pbit           # Power BI template (no data included)
├── Loan_Default___Applicant_Risk_Analysis_All_Visualizations.pdf   # Dashboard pages exported to PDF
├── Loan_Default___Applicant_Risk_Analysis_Presentation.pptx  # Presentation deck (18 slides)
└── Loan_Default_Applicant_Risk_Analysis_Report.docx          # Full analyst report
How to Use
Clone or download this repository.
Open the .pbit template in Power BI Desktop and point it to the CSV when prompted. A template contains the model and visuals but no data.
Remember that the CSV is a sample, so totals will be lower than the figures in the report. Load the full dataset to reproduce them exactly.
Read the Word report for the full analysis and recommendations.
Future Work
Correct the default rate by employment measure to use each group's own loans as the denominator
Default rate by credit tier, income bracket, age group, loan purpose and co-signer status
Cross-segment analysis (for example employment type by credit tier)
Predictive default model using logistic regression or gradient boosting
Interest rate and debt-to-income analysis against default
