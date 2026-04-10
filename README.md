# Sports Equipment Production Planning

> Optimize monthly football and soccer ball production to minimize manufacturing and inventory cost while meeting demand and ending-inventory requirements.

---

## Problem Statement

Manufacturers need a production schedule that balances demand fulfillment, plant capacity, and inventory carrying cost across multiple months. Without a formal plan, production may be mistimed, causing avoidable cost or stock shortfalls.

This project builds a linear programming model to schedule football and soccer ball production over six months under production and inventory constraints.

---

## Dataset

| Property | Detail |
|----------|--------|
| Source | Simulated dataset for analytical modeling. |
| Size | Six monthly planning periods for two product families. |
| Key Features | Monthly demand forecasts, monthly production costs, monthly holding costs, initial inventory, ending inventory requirements, capacity limits. |
| Target Variable | Monthly production and inventory plan for footballs and soccer balls. |

---

## Methodology

The notebook formulates a cost-minimizing production-planning model in both PuLP and AMPL. Decision variables track monthly production quantities and end-of-month inventory for each product. Constraints enforce inventory balance, monthly production capacity, total inventory capacity, and required ending stock.

Linear programming is a good fit because the cost structure and operational limits are linear and the objective is to find the least-cost feasible schedule.

---

## Results

The optimal plan achieved a total cost of 1,448,750.0. In practical terms, the model front-loads some football production in month 1 to use beginning inventory effectively, keeps most intermediate inventory at zero, and finishes with the required 3,000 units of each product in stock.

<!-- Metrics source: notebook outputs -->

| Metric | Score | What It Means |
|--------|-------|---------------|
| Minimum Total Cost | 1448750.0 | This is the cheapest feasible six-month production schedule under the modeled constraints. |
| Month 1 Football Inventory | 8000 | The plan carries football inventory early to cover later demand efficiently. |
| Month 6 Ending Football Inventory | 3000 | The schedule meets the required final football stock target. |
| Month 6 Ending Soccer Inventory | 3000 | The schedule meets the required final soccer ball stock target. |

---

## Key Findings

- The optimal plan keeps most months at zero ending inventory, which limits holding cost.
- Football production is shifted earlier in the horizon because early inventory is cheaper than some later production combinations.
- The model meets all final inventory requirements without violating the shared monthly production cap.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core analysis language |
| pandas | Excel data ingestion |
| PuLP | Linear programming model in Python |
| AMPL | Alternative optimization model formulation |

---

## How to Run

```bash
git clone https://github.com/Adarsh1313/sports-equipment-production-planning
cd sports-equipment-production-planning
pip install -r requirements.txt
jupyter notebook sports_equipment_production_planning.ipynb
```

---

## Future Scope

- Add overtime, subcontracting, or backorder options to test richer production policies.
- Convert deterministic demand forecasts into scenario-based planning.
- Package the optimization into a repeatable planning script that exports schedules automatically.
