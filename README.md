# What's Eating My Margin?

**Sales can look healthy while profit slips away.** Heavy portions, rising ingredient prices and staff costs all take a share.

This Power BI dashboard shows a pizza business manager where the money goes, and what to check first.

![Where the revenue goes](03_images/01_whats_eating_my_margin.png)

## Analysis Summary

### The business question

How much of our sales do we keep after paying for ingredients and staff?

### The headline

**About 26 of every 100 in sales is left** after ingredients and staff. Other costs, such as rent and utilities, still have to come out of this.

| Measure (one year, 358 days of sales) | Result |
|---|---|
| Sales | 817,860 |
| Orders | 21,350 |
| Ingredient cost | 223,189 (27.29% of sales) |
| Staff cost | 381,270 |
| Ingredients and staff together | 73.91% of sales |
| **Left after both** | **213,401** |

*Sales and orders come from the dataset. Costs are estimates.*

### Key findings

**Pricing by size**
- Large pizzas bring in the most sales, about 46 of every 100.
- They sell for less per gram than Small (0.046 against 0.056).
- Ingredients take about 29% of Large sales, against 23% for Small.

**Menu**
- Thai, Barbecue and California Chicken are among the strongest sellers and earners.
- Brie Carre sells the fewest and earns the least.
- Big Meat sells well but earns slightly below average.

**Busy and quiet hours**
- Lunch (12:00 to 13:59) is the busiest period. A second peak runs from 17:00 to 18:59.
- Friday is the busiest day. Sunday is the quietest.
- Estimated staff cost per order is about 32 in the 22:00 hour, against 11 at 16:00 and 17:00.

**Ingredient prices**
- A 10% rise adds 22,319 to ingredient cost. What is left falls from 213,401 to 191,082.
- A 30% rise would cut it to about 146,000.

### Recommended actions

1. **Review Large pizza pricing and portions** first.
2. **Protect the top sellers.** Keep them in stock and consistent.
3. **Rethink weak items** such as Brie Carre: reprice, promote or remove.
4. **Check late-evening staffing** against actual orders.
5. **Confirm the estimates.** Weigh real pizzas, and check supplier invoices and rosters.

## What Is in the Dashboard

| Page | Question it answers |
|---|---|
| What's Eating My Margin? | Where does the money from sales go? |
| Portion & Pricing Check | Are portions and size prices working for us? |
| Menu Stars & Dogs | Which pizzas earn the most, and which the least? |
| Where Are My Foodies | When do orders come in, and are we staffed to match? |
| Price Change What-If | What happens if ingredient prices go up or down? |

![Portion and pricing check](03_images/02_portion_pricing.png)

![Menu stars and dogs](03_images/03_menu_stars_and_dogs.png)

![Where are my foodies](03_images/04_where_are_my_foodies.png)

![What if ingredient prices change](03_images/05_what_if_ingredient_prices_change.png)

## Try It Yourself

1. Download [the dashboard file](02_dashboard/Pizza_Margin_Dashboard.pbix).
2. Open it in Power BI Desktop.
3. Move the sliders for **over-portioning**, **ingredient prices** and **wages** to see the effect on profit.

## Please Note

- This is a **fictitious pizza business**. It shows the method, not a real company's results.
- **Ingredient costs, recipe weights and staff rosters are estimates.**
- Use the results to decide what to check, not as proof.

## Technical Details (Optional)

- **Data preparation:** Power Query loads the order, pizza and ingredient files.
- **Calculations:** DAX measures work out sales, ingredient cost, staff cost and margin.
- **Scenarios:** what-if parameters drive the three sliders.
- **Data:** see [data sources](04_docs/data-sources.md).

## Licence

See [LICENSE](LICENSE). Raw data files keep their original licence.

---

**Zurie Ismail** | Power BI & SQL Consultant
