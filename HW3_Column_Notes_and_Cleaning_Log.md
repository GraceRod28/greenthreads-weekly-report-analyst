# HW#3 Column Notes and Cleaning Log

Knowledge file for the Performance Marketer's Weekly Report Analyst. Copied from the HW#3 Google Sheet (Grace Rodriguez, November 2026), with ROAS definitions and reference numbers from the HW#2 brief. Read this before answering any question about the data files.

## Files

| File | What one row is | Period | Rows |
| --- | --- | --- | --- |
| GT_MarketingA_Channel_Performance.csv | One channel on one day in Austin | March 2–31, 2026 | 120 (4 channels × 30 days) |
| GT_MarketingB_Customers.csv | One customer | Snapshot pulled July 14, 2026; first purchases July 2024 – June 2026 | 280 customers, 12 markets |

## Column notes: GT_MarketingB_Customers.csv

HW#1 opportunity this file supports: Opportunity #3, drafting the weekly performance report, because this file holds the loyalty numbers that report tracks (repeat purchase rate against the 30% target, and customer lifetime value by acquisition channel).

| Column | What it records | How you know |
| --- | --- | --- |
| Customer_ID | Unique ID for each customer (format GT-2xxxx). | All 280 IDs are unique and run without gaps from GT-20002 to GT-20281 (Check summary, Unique Customer_IDs = 280). |
| Home_Market | The store market the customer belongs to. | 12 distinct values, e.g. Portland-Pearl, Austin-South Congress, Bend. The Marketing A file calls the Austin market just "Austin." |
| Acquisition_Channel | How the customer was first brought in. | 7 values: Instagram (84), Google Ads (50), Facebook (45), Organic (34), Email (28), Referral (22), Walk-in (17). |
| First_Purchase_Date | Date of the customer's first order. | Ranges 2024-07-07 to 2026-06-01. Never later than Last_Purchase_Date. |
| Last_Purchase_Date | Date of the customer's most recent order. | Ranges 2024-07-07 to 2026-07-14. Equals First_Purchase_Date for every 1-order customer, which is what you would expect. |
| Total_Orders | Number of orders the customer has placed. | Whole numbers 1–8. 204 of 280 customers bought only once. |
| Total_Spend_USD | Total dollars the customer has spent across all orders. | $40.20 to $1,156.12. The file does not say whether this is before or after returns. |
| Avg_Order_Value | Average dollars per order (Total_Spend_USD ÷ Total_Orders). | Check_AOV_Matches column: the division matches this value on all 280 rows. |
| Days_Since_Last_Purchase | Days between Last_Purchase_Date and the data snapshot date, 2026-07-14. | Check_Days_Matches column: 2026-07-14 minus Last_Purchase_Date equals this value on all 280 rows. 36 customers show 0. It is not days since today. |
| Email_Subscribed | Whether the customer is on the email list (Y/N). | Only Y (198) or N (82) appear; no other values. |
| Returns_Count | Number of returns the customer has made. | Values 0–2. For 31 one-order customers it is 2, more than their orders, so it likely counts returned items rather than returned orders. Not confirmed. |

## Cleaning log: GT_MarketingB_Customers.csv

Row numbers are as Google Sheets shows them, header = row 1. Nothing was deleted or changed; problems were flagged.

| What we found | What we changed | Rows affected |
| --- | --- | --- |
| 280 customer rows (rows 2–281) plus a header row, matching the file table in the Sources PDF. | Nothing. | All |
| Checked for exact duplicate rows and repeated Customer_IDs. None found. | Nothing; left as is. | All rows (2–281) |
| Checked for blank cells in every column. None found. | Nothing; left as is. | All rows (2–281) |
| Checked that Avg_Order_Value = Total_Spend_USD ÷ Total_Orders. Matches on every row. | Nothing in the data. Added check column L to the Data tab; Original tab unchanged. | All rows (2–281) |
| Checked that Days_Since_Last_Purchase = 2026-07-14 minus Last_Purchase_Date. Matches on every row, so the file is a snapshot from 2026-07-14, not current. | Nothing in the data. Added check column M. Noted the snapshot date in Column notes. | All rows (2–281) |
| Checked that First_Purchase_Date is never after Last_Purchase_Date, and that 1-order customers have the same first and last date. All pass. | Nothing; left as is. | All rows (2–281) |
| 31 customers have 1 order but 2 returns, so Returns_Count is larger than Total_Orders. Returns_Count probably counts items, not orders. | Left as is and flagged with column N. Do not calculate a "returns per order" rate until the definition is confirmed. | 5, 7, 11, 18, 25, 28, 38, 43, 47, 67, 109, 113, 120, 128, 130, 155, 173, 182, 186, 199, 214, 218, 229, 230, 235, 237, 245, 249, 254, 263, 276 |
| 21 of 28 Austin-South Congress customers made their first purchase before 2026-03-02, the first day of the Austin launch campaign in the Marketing A file. One was acquired as a Walk-in in 2025 (row 273). | Left as is and flagged. Need to confirm when the Austin store opened or whether these were online orders. Could make Austin look older and more established than it is. | 22, 39, 40, 53, 73, 78, 88, 108, 110, 142, 144, 151, 186, 190, 199, 222, 239, 249, 250, 253, 273 |
| Austin check: 28 Austin customers, $4,318.18 total spend. Only 7 customers ($1,302.39) first bought on or after 2026-03-02. Confirmed in the Data tab with COUNTIFS/SUMIFS (Check summary, rows 8, 9 and 15). | Nothing; recorded the check. | Austin-South Congress rows (28) |
| Checked one number the HW#1 opportunity depends on: repeat purchase rate. 76 of 280 customers (27.1%) ordered more than once, below the HW#1 30% target. Email-acquired: 15 of 28 (53.6%). Matches HW#2. Confirmed with COUNTIF/COUNTIFS (Check summary, rows 10–14). The Email rate rests on 28 customers, so one customer moves it by about 3.6 points. | Nothing; recorded the check and the small-sample caveat. | All rows (2–281); Email rows (28) |
| Estimated days between orders for 76 repeat customers: (Last_Purchase_Date − First_Purchase_Date) ÷ (Total_Orders − 1). The file has no individual order dates, so this is an average per customer. Median 49 days; 25 at 30 days or less; 17 above 90 days. | Added check column O and summary cells Q19:Q22 on the Data tab; data unchanged. | Repeat customers (76) |
| The Austin market is named "Austin-South Congress" here but "Austin" in the Marketing A file. | Nothing changed in this file. Map the two names to each other before joining the files. | Austin-South Congress rows (28) |

## Definitions for the channel file

- **ROAS** = sum of Revenue_USD ÷ sum of Spend_USD for the same channel and period. Never average the daily ROAS column.
- **Repeat purchase rate** = customers with Total_Orders > 1 ÷ all customers in the group.
- **Customer value** = sum of Total_Spend_USD ÷ customers in the group ("recorded spend").

## Verified reference numbers (check your calculations against these)

- Austin, March 2–31, 2026, all channels: spend $80,000, revenue $400,800, ROAS 5.01.
- Austin ROAS by channel, March 2026: Instagram 6.20, Google Ads 5.10, Email 4.00, Facebook 3.00.
- Instagram ROAS by daily spend band (Austin): 7.99 under $500; 7.22 from $500 to under $1,000; 5.34 at $1,500 or more. High-spend days were all March 2–11, so spend and launch timing overlap.
- Repeat purchase rate, all customers: 76 of 280 = 27.1%.
- By acquisition channel: Referral 12 of 22 (54.5%), Email 15 of 28 (53.6%), Organic 16 of 34 (47.1%), Walk-in 4 of 17 (23.5%), Google Ads 10 of 50 (20.0%), Instagram 14 of 84 (16.7%), Facebook 5 of 45 (11.1%).
- Days between orders (76 repeat customers, estimated): median 49 days; 25 averaged 30 days or less; 17 averaged more than 90 days.

## HW#2 contradiction and gap

- **Contradiction:** the Denver draft media plan calls house-list email "no incremental media cost," but Austin recorded $8,000 in Email spend. Do not call email free until Finance and Marketing define email cost.
- **Gap:** the original case files contain no Denver results, so Austin and other-market numbers are history, never a Denver result or forecast. When a file with Denver results is added or attached, report Denver figures from that file, labeled with its dates.

## Not in these files

Denver results (until a Denver file is added) or forecasts; customer acquisition cost per customer (no link between ad spend and Customer_IDs); profit or margin; email open rates; individual order dates; product-level sales; anything after July 14, 2026.
