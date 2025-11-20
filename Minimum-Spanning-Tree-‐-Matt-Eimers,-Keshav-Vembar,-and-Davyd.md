# Authors
A project by [Matt Eimers](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Matt-Eimers) and [Keshav Vembar](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Keshav-Vembar) and Davyd.  Our project files can be found at the following link [here.](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/tree/main/Minimum%20Spanning%20Tree%20-%20Matt%2C%20Keshav%20and%20Davyd)

# Abstract
**Matt's Section**
This project investigates at the minimum spanning tree (MST) problem and its role as a building block for more advanced optimization algorithms with a particular focus on its connection to the Traveling Salesman Problem (TSP). A minimum spanning tree of weighted connected graphs is a subgraph that connects all vertices with no cycles and with the smallest possible total edge weight. MSTs occur in applications such as network design, clustering, and infrastructure planning. They provide a clean setting in which to see ideas from which optimization and integer linear programming work.

We begin with the MST problem as a integer linear program. Writing MST as a integer linear program makes the underlying structure of the problem explicit. The objective of it to minimize total edge cost while the constraints make it so that the chosen edges form a spanning non cycling subgraph. We then explain what each part of the formulation means and explain why it correctly models MSTs. Then briefly discuss how this connects to a more graphical example for the class.

Next we then work through a small example with five to six nodes. Using this graph we manually construct a candidate spanning tree and explain why it is the minimal weight. Next we then verify this claim by running code that checks all spanning trees through python to confirm that the chosen tree has the smallest possible total weight. This example is meant to help the audience see how the formulation corresponds to the computations and to illustrate how algorithmic ideas translate into actual implementations.

Finally we connect MSTs to a approximation algorithms for TSP by implementing and demonstrating Christofides algorithm. Christofides algorithm first builds an MST then augments it using a minimum weight perfect matching on the odd degree vertices and finally shortcuts repeated visits to produce a Hamiltonian tour. We wont go into too much detail regarding the process in which it is solved but just running the algorithm to solve a TSP with at least 100 cities. We also outline why Christofides algorithm is guaranteed to produce a tour whose cost is at most 1.5 times the optimal solution cost. Emphasizing how the MST is very useful for Christofides algorithm in getting a TSP solution.

Overall this project highlight how a minimum spanning tree can be viewed from multiple perspectives. As the solution of a integer linear program, as the output of classical graph algorithms, and as a key ingredient in designing good approximation algorithms for harder optimization problems.

# Bibliography


