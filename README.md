# Multi-product transportation optimization

How should three steel suppliers serve seven destinations when bands, coils, and plate compete for space on the same routes?

A linear program built with Python and PuLP delivers **6,900 units** at a **minimum total shipping cost of 199,500 cost units**. CBC returned an optimal solution.

**[Explore the solved notebook](notebooks/multi_product_transportation_optimization.ipynb)** · [View the shipping plan](results/shipping_plan.csv) · [Download the input workbook](data/ampl_multi.xlsx)

![Heatmap of units shipped from each origin to each destination, with a shared capacity of 625 units per route](results/route_loads.png)

## What the solution shows

STL needs 1,800 units across the three products. Two incoming routes can carry only 1,250, so every feasible plan must use all three origins to serve STL. The solution shown above sends **625 from GARY, 550 from CLEV, and 625 from PITT**. Across the network, **6 of 21 routes** reach their shared capacity.

## Model

Each of the 63 continuous decision variables gives the quantity of one product shipped on one route. The objective minimizes the sum of shipped quantities multiplied by their respective unit costs.

| Constraint | What the model enforces | Count |
| --- | --- | ---: |
| Supply | Ship no more of a product than its origin has available | 9 |
| Demand | Deliver the exact quantity of each product requested at each destination | 21 |
| Route capacity | Sum shipments of all products on a route and keep the total within its capacity | 21 |

## Run it locally

From the repository root, run the following commands in a Python environment.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab notebooks/multi_product_transportation_optimization.ipynb
```

Choose **Run All Cells**. The final cell displays the positive shipments and writes them to `results/shipping_plan.csv`. To check the result, sum the `quantity` and `transport_cost` columns and compare them with the totals above.

## Repository layout

| Path | Contents |
| --- | --- |
| `data/ampl_multi.xlsx` | Four input sheets: supply, demand, unit shipping costs, and shared route capacities |
| `notebooks/multi_product_transportation_optimization.ipynb` | Executed notebook with equations, commented Python, and results |
| `results/shipping_plan.csv` | Origin, destination, product, quantity, unit cost, and total cost per shipment |
| `results/route_loads.png` | Route totals aggregated across products for the included solution |
| `requirements.txt` | Python package versions used for the model |
