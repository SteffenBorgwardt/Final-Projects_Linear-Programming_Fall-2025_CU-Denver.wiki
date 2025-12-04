# Authors
A project by [Aidan Johnson](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Aidan-Johnson) and [Sam Harris](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Sam-Harris).  Our project files, found [here](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/tree/main/Maximum%20Flow%20Problem%20-%20Aidan%20and%20Sam), include an extended set of slides, a abbreviated set of presentation slides, and an implementation of the Ford-Fulkerson algorithm in Python.

# Abstract
A flow network is a directed graph where the flow moves from a source vertex to a sink vertex. The capacity of an edge is the maximum amount of flow that can go across an edge. A flow is an assignment of weights to the graph such that the flow of over each edge is less than or equal to the capacity of that edge and the flow entering a vertex is equal to the amount of flow leaving a vertex. The goal of the maximum flow problem is to find a flow that maximizes the amount of flow from the source to the sink.

A source-sink cut of a weighted, directed graph is a partition $(A,B)$ of the vertices with the source vertex in $A$ and the sink vertex in $B$. The dual of the maximum flow problem is known as the minimum cut. This problem seeks to 'cut' a weighted, directed graph into two pieces, one containing the source and one containing the sink. The minimum cut problem attempts to find the source-sink cut(s) $(A,B)$ of $G$ for which the sum total of the weights of edges from $A$ to $B$ is at a minimum. Conceptually, the minimum cut tries to find the smallest 'bottleneck' in any flow from the source to the sink. Any flow must pass through this smallest bottleneck, and so by finding the minimum cut problem, we simultaneously find the maximum flow. This idea is formalized in the Max Flow - Min Cut Theorem, which we state and show a proof of in this project.

One application of the Max Flow - Min Cut Theorem is Menger's Theorem. While Menger's Theorem can be stated in terms of vertices or in terms of edges, we will be focusing on the edge version. Let $G = (V,E)$ be an undirected graph and let $s,t \in V$ be two non-adjacent vertices. An edge cut of a graph $G$ is a subset of $E$ whose deletion results in a disconnected graph. We say two paths are pairwise edge disjoint if they have no edges in common. Let $\kappa'(s,t)$ be the minimum edge-cut such that $s$ and $t$ are in separate components; in other words, there is no path between $s$ and $t$. Let $\lambda'(s,t)$ be the maximum number of pairwise edge disjoint paths between $s$ and $t$. Menger's Theorem states that $\kappa'(s,t) = \lambda'(s,t)$. Note that Menger's Theorem is on an undirected graph, but the Max Flow - Min Cut Theorem requires a directed graph. In order to use the Max Flow - Min Cut theorem, we form a new multigraph $G'$ from $G$ by replacing every edge $xy \in E$ with the two directed edges $x \rightarrow y$ and $y \rightarrow x$. Then every edge is given a capacity of 1. From there, we can apply the Max Flow - Min Cut Theorem to prove Menger's Theorem.

Although the maximum flow problem can be formulated and solved as a linear program, it can also be solved using combinatorial methods. One of the most commonly used is the Ford-Fulkerson method. The Ford-Fulkerson method follows a 'greedy' approach, by adding in flow along any path from the source node to the sink node with available capacity, until no such path exists. Throughout this process, the algorithm uses a residual flow network to undo any 'bad' decisions made by the order of the chosen augmenting paths.  While Ford-Fulkerson gives this general method of solving the max-flow problem, there are several variations of algorithmic implementations, one of which we discuss in this project.

# Bibliography
Kleinberg, J., & Tardos, É. (2005). *Network Flow I* [Lecture slides]. Princeton University. https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pdf/07NetworkFlowI.pdf

CP-Algorithms Contributors. (2014-2025). *Maximum flow – Ford-Fulkerson and Edmonds-Karp*. CP-Algorithms. https://cp-algorithms.com/graph/edmonds_karp.html

Vanderbei, R. J. (n.d.). *Lecture 2: Linear programming and network flows* [Lecture notes]. Princeton University. https://vanderbei.princeton.edu/542/lectures/lec2.pdf

Schwartz, R. (2022). Applications of max flow min cut [Lecture notes]. Brown University. https://www.math.brown.edu/~reschwar/M1230/maxflow.pdf

West, D. B. (2001). Introduction to Graph Theory (2nd ed.). Prentice Hall. See Chapter 4.3.




