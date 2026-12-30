# Olist Delivery Performance Analysis

**Where should Olist focus first to improve delivery reliability?**

This exploratory analysis uses 99,441 orders placed between 2016 and 2018 on Olist, a Brazilian e-commerce marketplace. It looks at how often orders arrived late, how delivery delays relate to customer reviews, and which routes account for the most late orders.

[Download the interactive dashboard](dashboard/olist_board_dashboard.html) and open the HTML file in a browser to explore the three views. The [board brief](reports/board_brief.md) summarises the recommended decision.

## What the analysis found

| Finding | Result |
| --- | ---: |
| Deliveries that arrived after the promised date | 6.8% (6,534 of 96,470 deliveries with both dates available) |
| Late deliveries that received 1 or 2 stars, among reviewed orders | 62.4% |
| Deliveries that met the promised date and received 1 or 2 stars, among reviewed orders | 9.3% |

Poor reviews became more common as delays grew. Among reviewed orders that arrived eight or more days late, **79.3%** received 1 or 2 stars. The historical comparison shows an association between delays and ratings. A pilot would help measure how ratings respond to changes in delivery operations.

![Poor review rates rise from 9.3% for on-time arrivals to 79.3% for orders eight or more days late](figures/review-by-delay.svg)

## Where to focus

Five routes accounted for **3,498 of 6,521 late single-seller deliveries (53.6%)** with known seller and customer states. A route describes the seller's state and the customer's state.

| Seller state → customer state | Deliveries | Late deliveries | Late rate |
| --- | ---: | ---: | ---: |
| São Paulo → São Paulo | 30,313 | 1,425 | 4.7% |
| São Paulo → Rio de Janeiro | 8,048 | 1,147 | 14.3% |
| São Paulo → Minas Gerais | 7,326 | 391 | 5.3% |
| São Paulo → Bahia | 2,278 | 297 | 13.0% |
| São Paulo → Rio Grande do Sul | 3,540 | 238 | 6.7% |

São Paulo to São Paulo had the most late deliveries. São Paulo to Rio de Janeiro combined a large number of late deliveries with the highest late rate among these five routes. On the Rio de Janeiro route, the median time from carrier handoff to delivery was **30.1 days for late orders** and **8.1 days for orders that arrived by the promised date**, among orders with valid handoff timestamps. That gap identifies a stage to investigate. Operational records are needed to determine what caused the delays.

![Late delivery counts and rates on the five routes with the most late orders](figures/top-late-routes.svg)

## Recommended decision

Approve a focused operational review of the **São Paulo to Rio de Janeiro** route. Start with the period after carrier handoff and compare carrier tracking records with the delivery dates Olist promised at checkout. Use that review to choose a change to pilot. Track the late delivery rate and the share of reviewed orders receiving 1 or 2 stars against a comparable group where feasible.

## How we measured it

An order counted as late if it arrived after the promised calendar date. The late rate covers delivered orders with both dates available. Each order was counted once, and the review comparison uses the latest available review. The route rankings include only orders with one identified seller and known states for both the seller and customer. The dataset comes from the [Olist Brazilian E-Commerce Public Dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

## Project files

| Project file | Purpose |
| --- | --- |
| [Delivery analysis notebook](notebooks/olist_delivery_eda.ipynb) | Data cleaning, validation, and exploratory analysis with results |
| [Interactive dashboard](dashboard/olist_board_dashboard.html) | Standalone HTML with review rates, route rankings, and carrier handoff times |
| [figures/](figures/) | Static charts generated from the same summaries for GitHub and the board brief |
| [Board brief](reports/board_brief.md) | Findings and the decision requested |

## Local setup

1. Download the dataset from Kaggle and extract the nine CSV files directly into an `archive/` folder at the repository root.
2. Create a Python environment and install the analysis dependencies. Run these commands from the repository root in PowerShell:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
3. Open `notebooks/olist_delivery_eda.ipynb` in VS Code or JupyterLab, select the `.venv` Python kernel, and run all cells. The final cell generates three local CSVs in `tableau/data/` for use in Tableau. The downloadable HTML dashboard already includes its data.
