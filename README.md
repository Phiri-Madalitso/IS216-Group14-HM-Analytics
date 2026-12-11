# H&M Customer Analytics

IS-216 Data Science Applications, University of Agder, fall 2026. Group 14.

We used one year of H&M transaction data (23 September 2019 to 22 September 2020) to segment customers, predict which loyalty club members are likely to stop buying, and build a dashboard for the CEO.

## Files

| File | Report section |
|---|---|
| `knime/IS216_HM_Customer_Analysis.knwf` | Data preparation and Part 1C. Box 6 prepares the orders for Part 2A. |
| `knime/IS216_1b_Segmentation.knwf` | Part 1B, customer segmentation |
| `knime/IS216_2a_Prediction_Without_Membership.knwf` | Part 2A, prediction model |
| `powerbi/IS216_Group14_Dashboard.pbit` | Part 3, dashboard template without data |
| `powerbi/IS216_Group14_Dashboard.pdf` | Part 3, all six dashboard pages |
| `report/` | The report |

## How to run

The H&M data are not included. Kaggle's competition rules do not allow us to share them.

1. Download the dataset from [Kaggle](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) and accept the rules.
2. Import the workflows in KNIME Analytics Platform 5.12 and point the CSV Reader nodes to your copy of the data.
3. Run the workflows in this order:
   - `IS216_HM_Customer_Analysis` creates `HM_final_table.csv` and `HM_orders_for_model.csv`
   - `IS216_1b_Segmentation` creates `customer_segments.csv`
   - `IS216_2a_Prediction_Without_Membership` reads the two files above
4. Open the `.pbit` in Power BI Desktop and select `HM_final_table.csv` and `customer_segments.csv` when asked.

The workflows with data are shared with the course staff on Google Drive (link in the report).

## Group 14

Marion Natcha Rasmussen, Madalitso P. Skjelnes, Efe Kaan Eksi, Noa Vincent Nordén, Dennis Tea, Hildid Said Mahamud Musse
