# Author: [Hanbyul (Han) Lee](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Hanbyul-(Han)-Lee) 

# Abstract
We model the League of Legends (LoL) ban–pick phase as a bipartite assignment / minimum-cost-flow problem between roles and champions. Eligibility and bans are encoded as edge deletions, and utilities (base fit plus counter value) are mapped to edge costs −u, so maximizing lineup value reduces to solving a min-cost-flow LP. The model yields integral 0–1 drafts, interpretable dual shadow prices, and supports sensitivity analysis. A Python prototype visualizes the network, explores scalability, and sketches extensions to MIP-based ban choices and zero-sum game-theoretic drafting.

## Bibliography
1. R. J. Vanderbei, *Linear Programming: Foundations and Extensions*, 5th ed., Springer, 2020.
2. S. Borgwardt, *MATH 5593: Linear Programming – Lecture Notes*, University of Colorado Denver, Fall 2025 (unpublished class notes).
3. Riot Games, *League of Legends*, <https://www.leagueoflegends.com>, accessed Nov. 2025.


