# Author: [Hanbyul (Han) Lee](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Hanbyul-(Han)-Lee) 

# Abstract

We model the single-team League of Legends (LoL) ban–pick phase as a structured minimum‑cost‑flow problem between roles and champions on a layered network. Eligibility and bans appear as deletions of role–champion arcs, and utilities \(u_{r,c}\) are mapped to edge costs \(-u_{r,c}\), so that solving a min‑cost‑flow linear program yields an integral 0–1 lineup with one eligible champion per role and no duplicate champions. On a toy two‑role instance we compute the value function and perform a parametric "buff" analysis, showing how the piecewise‑linear optimal cost captures the threshold at which the optimal draft swaps champions. A Python implementation builds and solves the model, visualizes the network and sensitivity plots, and provides a foundation for future extensions toward two‑team, game‑theoretic drafting models.


# Repository subfolder and project files

All files for my project are located in the subfolder

`Final-Projects_Linear-Programming_Fall-2025_CU-Denver/League-of-Legends-ban–pick-phase-as-an-assignment-min–cost-flow-problem: Hanbyul-(Han)-Lee/project_materials`

of the course GitHub repository:  
https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/tree/main/League-of-Legends-ban%E2%80%93pick-phase-as-an-assignment-min%E2%80%91cost-flow-problem%3A-Hanbyul-(Han)-Lee/project_materials

This subfolder currently contains the main project artifacts:

- **Jupyter notebook**  
  - `lol_banpick_mincostflow_parametric.ipynb`  
    – Python implementation of the min‑cost‑flow / assignment model, the toy
      two‑role instance, and the parametric buff analysis that generates the
      plots below.

- **Slides**  
  - `LoL_BanPick_MinCostFlow_extendedSlides.pdf`  
    – Full 17‑slide deck with detailed model formulation, value‑function
      analysis, and pseudo‑code.  
  - `LoL_BanPick_MinCostFlow_talk10min.pdf`  
    – Condensed 7‑slide version used for a 10‑minute project presentation.

- **Plots and figures (PNG)**  
  - `01.optimal_utility_vs_buff_level.png`  
    – Optimal total utility as a function of the buff level \(\theta\).  
  - `02.topA_usage_vs_theta.png`  
    – Indicator of whether the buffed TOP–A champion is used at each
      buff level.  
  - `03.lineup_role_swap_heatmap.png`  
    – Role–champion heatmap showing how the lineup swaps champions as
      \(\theta\) increases.

Together, these files document the model, the numerical experiments,
and the slides used to present the project.


# Bibliography
1. R. J. Vanderbei, *Linear Programming: Foundations and Extensions*, 5th ed., Springer, 2020.
2. S. Borgwardt, *MATH 5593: Linear Programming – Lecture Notes*, University of Colorado Denver, Fall 2025 (unpublished class notes).
3. Riot Games, *League of Legends*, <https://www.leagueoflegends.com>, accessed Nov. 2025.


