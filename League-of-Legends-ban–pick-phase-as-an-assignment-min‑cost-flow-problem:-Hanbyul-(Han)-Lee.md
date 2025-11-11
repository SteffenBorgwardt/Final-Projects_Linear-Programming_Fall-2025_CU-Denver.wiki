# Project Overview

I'm working on a project for Dr.Borgwardt's Linear Programming course that models the League of Legends ban–pick phase as an assignment/min‑cost flow problem. I represent roles and champions as a bipartite network with hard eligibility and global bans, maximize team utility via an LP whose integrality yields 0–1 selections, and interpret the dual node potentials as shadow prices. I implement a small Python solver to visualize the network, compute quick scan‑based upper/lower bounds, and study scalability as the champion pool grows. The report also outlines extensions to mixed‑integer ban optimization and a zero‑sum matrix‑game formulation of draft strategy.

---
Author: [Hanbyul (Han) Lee](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Hanbyul-(Han)-Lee) 