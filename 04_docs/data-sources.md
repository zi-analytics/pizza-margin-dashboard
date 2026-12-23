# Data Sources

## Pizza orders

- **Dataset:** Pizza Place Sales, from [Maven Analytics](https://mavenanalytics.io/data-playground/pizza-place-sales)
- **Downloaded from:** Kaggle
- **Licence:** CC0
- **Note:** This is a fictitious pizza business, not real trading data.

| File (in `01_raw_datasets`) | What it holds |
|---|---|
| `orders.csv` | Date and time of each order |
| `order_details.csv` | Pizzas and quantities in each order |
| `pizzas.csv` | Sizes and prices |
| `pizza_types.csv` | Pizza names, categories and ingredients |

## Assumptions

The dataset does not include costs or staffing. The dashboard uses **placeholder estimates** for:

- Ingredient cost rates
- Standard ingredient weights per pizza
- Staff roster and labour cost

Treat cost and margin figures as a what-if test, not proof. Check them against weighed portions, supplier invoices and real rosters before acting.
