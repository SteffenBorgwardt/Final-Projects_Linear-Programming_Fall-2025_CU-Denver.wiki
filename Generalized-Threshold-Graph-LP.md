**Author**: 
-[[Baihan Liu]]

**Summary**:

In this project, we develop mixed-integer linear programming (MILP) methods to address the following question: given a collection S of k-sets of a vertex set V, does there exist a simple graph G whose independent sets of size k are exactly S, where S is shifted (or “k-sum-threshold”) up to relabeling?

We begin by analyzing the independent k-sets question using an integer programming formulation and its LP relaxation. We also show that working with the complement graph of G is equivalent for this problem. 

Next, we prove that being shifted up to relabeling is equivalent to being k-sum-threshold: there exists a vertex weight function w: V → R and a threshold t in R such that S consists precisely of those k-subsets whose total weight is at most t. To decide whether a family S is shifted, we formulate an IP model based on the original shifted definition and an LP model based on the k-sum-threshold characterization. We find that the shifted-definition IP requires on the order of n² binary variables, whereas the k-sum-threshold LP uses only on the order of n continuous variables.

We are particularly interested in families S that are both the independent k-sets of a graph G and shifted. Such graphs have strong structural properties that connect combinatorial information encoded by edges to linear information on vertices. This motivates us to define a generalized threshold-graph class, which we call k-sum-threshold graphs. When k = 2, 2-sum-threshold graphs coincide with classical threshold graphs. Threshold and k-sum-threshold graphs are of interest because they satisfy useful structural properties, such as iterative constructions.

To determine whether a given family S is simultaneously the family of independent k-sets of some graph G and shifted, we then formulate an MILP model. In particular, we assign weights to edges and vertices, introduce auxiliary variables to handle strict inequalities, and normalize the weights to keep them within prescribed bounds. We implement these models in AMPL and test them on several examples. In addition, we analyze the variables and constraints in our LP formulations and state their computational limitations for large n and k (for example, n = 50, k = 5). This LP analysis is informative because every feasible solution corresponds to a graph satisfying the imposed constraints.

Finally, we discuss two closely related polytopes: size-k independent sets appear as integer points in the intersection of the independence polytope with an affine hyperplane, and threshold graphs can be understood via the degree-sequence polytope, where they arise as extreme points.


**Repository subfolder and project files**:

Folder:
* Folder's repository: https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/blob/main/Generalized%20Threshold%20Graph%20LP/README
* Folder's Name: Generalized Threshold Graph LP

Files:
* Slides: Presentation Slides
* Details_Slides: Detailed Slides
* Code: AMPL Code


**Bibliography**:

[1] Baihan, & Lei Xue(Supervisor). Shifted Total Cut Complex. 2025. In preparation. 

[2] Bayer, M., Denker, M., Milutinović, M. J., Rowlands, R., Sundaram, S., & Xue, L. (2025). Total cut complexes of graphs. Discrete & Computational Geometry, 73(2), 500-527. Retrieved from:  https://arxiv.org/abs/2209.13503.

[3] Klivans, C. J. (2003). Combinatorial properties of shifted complexes (Doctoral dissertation, Massachusetts Institute of Technology). Retrieved from: https://www.dam.brown.edu/people/cklivans/thesis_cjk.pdf.

