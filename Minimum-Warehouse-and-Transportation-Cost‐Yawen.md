# Authors
A project by [Yawen Huang](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Yawen-Huang). The project files can be found [here.](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/tree/main/Minimum%20Warehouse%20and%20Transportation%20Cost-Yawen)
# Abstract
This project develops an optimization framework to minimize outbound logistics costs for a global microchip manufacturer using a real-world dataset of 4358 historical shipment orders. The company’s distribution network consists of 15 warehouses, 11 origin ports, and a single destination port, with additional operational constraints on warehouse capacities, eligible product-warehouse assignments, warehouse–port connectivity, customer-specific warehouse eligibility, and freight rates across multiple carriers. The goal of this project is to construct a mixed integer linear programming (MILP) model that determines the optimal assignment of each order to a warehouse, origin port, and transportation carrier while satisfying all operational constraints and minimizing total logistics cost. 


We first preprocess and integrate six supplemental data tables, including freight rate structures, warehouse cost and capacity limits, product-per-plant availability, carrier weight bands, and feasible plant–port routes. Orders that have only one feasible warehouse are directly assigned by computing their minimum-cost shipment options. For orders with multiple feasible routing options, we construct a MILP model with binary decision variables representing the selection of a specific warehouse–port–carrier combination. The model incorporates both warehouse handling cost and carrier transportation cost, and includes constraints ensuring that: (1) every order is assigned exactly one routing decision; (2) warehouse daily capacity limits are not exceeded; and (3) selected carriers satisfy weight-band requirements for each shipment. 


The model is solved using Gurobi with a time-limited optimization procedure. The resulting assignment identifies the optimal logistics configuration for each product group, balancing freight cost, warehouse utilization, and carrier feasibility. The final solution is exported into a structured Excel file summarizing the assigned warehouse, port, carrier, service level, plant cost, and transportation cost for each order. We conducted a sensitivity analysis by varying warehouse capacities $\pm 20\%$ and carrier freight rates $\pm 10\%$ to assess the optimal logistics plan, in conjunction with duality theory.This approach demonstrates how linear and mixed-integer programming techniques can be applied to real industrial logistics datasets to derive cost-efficient and capacity-feasible shipment strategies while maintaining operational realism.
## Files
PPT for Presentation

Data set

Python Code

# Bibliography
[1]https://www.sciencedirect.com/science/article/pii/S0360835220303442?via%3Dihub#f0010
[2]https://brunel.figshare.com/articles/dataset/Supply_Chain_Logistics_Problem_Dataset/7558679
[3]https://www.mathworks.com/products/connections/product_detail/gurobi-optimizer.html