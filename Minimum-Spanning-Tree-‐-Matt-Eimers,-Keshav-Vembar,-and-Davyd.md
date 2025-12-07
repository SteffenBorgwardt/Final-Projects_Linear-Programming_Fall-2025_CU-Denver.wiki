# Authors
This project was completed by [Matt Eimers](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Matt-Eimers) and [Keshav Vembar](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Keshav-Vembar) and [Davyd](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Davyd-Sadovskyy).  Our project files can be found at the following link [here](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/tree/main/Minimum%20Spanning%20Tree%20-%20Matt%2C%20Keshav%20and%20Davyd). Here you can find our presentation beamer slides along, Minimum Spanning Tree Examples, Christofides algorithm code and writeup.

# Abstract
**Matt's Section**

This project investigates at the minimum spanning tree (MST) problem and its role as a building block for more advanced optimization algorithms with a particular focus on its connection to the Traveling Salesman Problem (TSP). A minimum spanning tree of weighted connected graphs is a subgraph that connects all vertices with no cycles and with the smallest possible total edge weight. MSTs occur in applications such as network design, clustering, and infrastructure planning. They provide a clean setting in which to see ideas from which optimization and integer linear programming work.

We begin with the MST problem as a integer linear program. Writing MST as a integer linear program makes the underlying structure of the problem explicit. The objective of it to minimize total edge cost while the constraints make it so that the chosen edges form a spanning non cycling subgraph. We then explain what each part of the formulation means and explain why it correctly models MSTs. Then briefly discuss how this connects to a more graphical example for the class.

Next we then work through a small example with five to six nodes. Using this graph we manually construct a candidate spanning tree and explain why it is the minimal weight. Next we then verify this claim by running code that checks all spanning trees through python to confirm that the chosen tree has the smallest possible total weight. This example is meant to help the audience see how the formulation corresponds to the computations and to illustrate how algorithmic ideas translate into actual implementations.

Finally we connect MSTs to a approximation algorithms for TSP by implementing and demonstrating Christofides algorithm. Christofides algorithm first builds an MST then augments it using a minimum weight perfect matching on the odd degree vertices and finally shortcuts repeated visits to produce a Hamiltonian tour. We wont go into too much detail regarding the process in which it is solved but just running the algorithm to solve a TSP with at least 100 cities. We also outline why Christofides algorithm is guaranteed to produce a tour whose cost is at most 1.5 times the optimal solution cost. Emphasizing how the MST is very useful for Christofides algorithm in getting a TSP solution.

Overall this project highlight how a minimum spanning tree can be viewed from multiple perspectives. As the solution of a integer linear program, as the output of classical graph algorithms, and as a key ingredient in designing good approximation algorithms for harder optimization problems.

**Keshav's Section**

In addition to the integer linear program for calculating the MST, there is a wealth of algorithms that 
use standard graph-theoretic methods to iteratively construct one. In this project, we will also take a 
look at two of the most popular algorithms for constructing an MST, known as Prim’s Algorithm and 
Kruskal’s Algorithm.

 Prim’s algorithm utilizes a greedy method to constructing the MST where edges are added one-by
one onto one connected component. Meanwhile, Kruskal’s algorithm leverages a similarly greedy, but 
explicit approach to constructing nodes. Edges are also added one-by-one in a greedy manner, but 
allowing multiple separate connected components as they merge into one large spanning tree while 
avoiding cycles. We will walk through an example execution of each algorithm on a graph, as well have 
an informal discussion on its correctness, time complexity, and performance on sparse/dense graphs.

 We will compare their execution to that of the Linear Program discussed earlier. At each step of 
the process, Prim’s and Kruskal’s intermediate steps are not necessarily in the feasible space for an 
execution of the ILP, yet still arrive at the optimal tree. Namely, the algorithms do not start at a 
spanning tree and optimize their way to the MST, but iteratively construct the tree while avoiding 
subtours. Combined with the fact that the MST is an optimal integral solution, this indicates that the 
problem is an “easy” integer linear program that allows for an LP relaxation while still making its way 
to a solution.

 Overall this exploration demonstrates how the solving of a minimum spanning tree using graph 
theoretic methods highlight the strict constraints in the linear program. It also demonstrates how 
certain linear program architectures allow for relaxations beyond a simple domain relaxation from ℤ 
to ℝ.

**Davyd's Section**

Some applications do not require all nodes in a graph to be included. The Prize-Collecting Steiner Tree (PCST) extends the MST and Steiner Tree formulations by assigning each vertex a prize and selecting a connected subgraph that maximizes total prize minus total edge cost. Unlike MSTs, PCST does not require all nodes to be present, and unlike Steiner Trees, there is no fixed set of terminal nodes. This allows the solution to include only nodes whose prizes justify their cost.

PCST is NP-hard, so standard greedy MST algorithms do not apply. Approximation approaches such as the Goemans–Williamson primal–dual algorithm and its Fast-PCST variant are commonly used. These methods build solutions by growing regions around nodes and merging them when edges become tight, followed by a pruning step to remove unnecessary nodes.

In biological networks, nodes often represent genes or proteins, and edges represent functional relationships. Assigning each node a score based on experimental or statistical evidence allows PCST to identify connected subsets of high-scoring nodes. Methods for active module identification, such as the DOMINO algorithm, apply clustering followed by PCST to extract modules that summarize the relevant signal while maintaining connectivity.

# Bibliography

Kruskal, J. B. “On the Shortest Spanning Subtree of a Graph and the Traveling Salesman Problem.” Proceedings of the American Mathematical Society, vol. 7, no. 1, 1956, pp. 48-50. DOI: 10.1090/S0002-9939-1956-0078686-7. 

Prim, R. C. “Shortest Connection Networks and Some Generalizations.” Bell System Technical Journal, vol. 36, no. 6, Nov. 1957, pp. 1389-1401. DOI: 10.1002/j.1538-7305.1957.tb01515.

Krymgand, Alon. “The Christofides Algorithm.” Approximating the Metric TSP Problem: An Introduction to Combinatorial Optimization, 20 May 2023, [https://alon.kr/posts/christofides](https://alon.kr/posts/christofides)

Minkoff, M. The Prize Collecting Steiner Tree Problem. Master’s thesis, Massachusetts Institute of Technology, Department of Electrical Engineering and Computer Science, 2000.

Barabási, A.-L., Gulbahce, N., & Loscalzo, J. “Network medicine: a network-based approach to human disease.” Nature Reviews Genetics, vol. 12, no. 1, 2011, pp. 56–68. doi:10.1038/nrg2918.

Levi, H., Elkon, R., & Shamir, R. “DOMINO: a network-based active module identification algorithm with reduced rate of false calls.” Molecular Systems Biology, vol. 17, 2021, MSB20209593. doi:10.15252/msb.20209593.
