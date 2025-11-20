**Author**: 
-[[Baihan Liu]]

**Summary**:

In this project, we develop LP/MILP methods to address the following question: given a collection S of k-subsets of a vertex set, does there exist a simple graph G whose independent sets of size k are exactly S, where S is shifted (or “k-sum-threshold”) up to relabeling? 

To begin, we analyze the independence question, using an integer formulation and its LP relaxation. We also show that working with the complement graph of G is equivalent. 

Next, we prove that being shifted up to relabeling is equivalent to the existence of a vertex weight function and a threshold such that S consists precisely of the k-subsets whose total weight is at most that threshold. This motivates us to define a generalized threshold graph, named k-sum-threshold graphs. When k=2, 2-sum-threshold graphs are classical threshold graphs. Threshold and k-sum-threshold graphs are of interest because they satisfy useful structural properties, such as iterative constructions.

We formulate LP and MILP models for these structures. In particular, we set weights to edges and vertices and introduce new variables to handle strict inequalities and use normalized weight to bound the weight. We implement these models in AMPL and run examples for testing. Furthermore, we also analyze the variables and constraints of these LPs and show their computational limitations for large n and k (such as n=50, k=5). The LP analysis is useful because every feasible solution corresponds to a graph that satisfies the given constraints.

Finally,  we also mention two related polytopes: size-k independent sets are integer points in the intersection of the independence polytope with an affine hyperplane, and threshold graphs arise as extreme points of the degree-sequence polytope.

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

