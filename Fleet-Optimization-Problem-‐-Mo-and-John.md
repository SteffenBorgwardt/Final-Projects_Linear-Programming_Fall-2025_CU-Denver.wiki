### Project Contributors

Contributors to this project were Mo Hessien and John Pflugh. Links to the personal pages of these contributors are given below.

- [John Pflugh](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/John-Pflugh)
- [Mo Hessien](https://github.com/SteffenBorgwardt/Final-Projects_Linear-Programming_Fall-2025_CU-Denver/wiki/Mo-Hessien)

The repository that contains our project files is linked below. This includes AMPL model files, AMPL data files, and Python code to automate the solving process.

- Add project repository
- [model.py](https://github.com/user-attachments/files/23870468/model.py)
- [AMPL Files.zip](https://github.com/user-attachments/files/23870469/AMPL.Files.zip)

### Abstract

This project focuses on solving a real operational challenge faced by Mo's first employer, Total. We model the single-shift schedule of a petroleum company that must make deliveries from a central set of depots to a set of outlying stations. We formulate our model as an integer program with binary variables - these decision variables determine from which depots to which stations each truck in the company's fleet is sent in a shift. We use a single objective method due to Yager to obtain the same solutions as a multi-objective lexicographic approach where we prioritize maximizing total capacity moved in a shift and as a secondary consideration minimize total distance travelled.

Our example petroleum company has a certain capacity of each product at each depot, and all trucks together in a shift cannot remove more of a given product from a depot than this capacity. A similar limit exists for each station, as our company cannot ship more of a given product to a station over all trucks in a shift than that station has capacity to hold. Station capacity limits represent a sum of actual physical station capacity and the amount of the product a station is able to sell during the shift - the station-product demand. Each truck can make multiple trips, but all trips, including loading time at depots and unloading time at stations, must be completed within the 12-hour shift length. Each truck, which has a certain capacity for each of the products must be fully filled for each trip due to safety concerns. Multiple products may be carried by a truck at once - trucks have separate compartments for different products, so at a depot when beginning a trip a truck must fully fill each compartment with the appropriate product. A truck cannot fill a compartment designated for one product with a different product, as this can degrade product quality and integrity.

We model a month of shifts for a given data set by solving the integer program for each shift consecutively, and updating relevant data between shifts. Especially, we show that our model can account for varying station-product demand within a month.

For each data set, we obtain solutions for a month of consecutive shifts for different numbers of available trucks. The different available truck amounts we obtain solutions for in a data set is based off a recursive process where for a given number of trucks, we determine if truck availability is a bottleneck during any shift in the month, and solve for one additional available truck if so. We solve, analyze, and plot data for our real-world data set. Statistical analysis as well as known and possible sources of error are enumerated. We provide our additional data sets to illustrate key features of the model.

### Bibliography

Sherali, H. D., and A. L. Soyster. 1983. “Preemptive and Nonpreemptive Multi-Objective Programming: Relationship and Counterexamples.” Journal of Optimization Theory and Applications 39 (2): 173–86. https://doi.org/10.1007/bf00934527.

Yager, Ronald R. 1997. “On the Analytic Representation of the Leximin Ordering and Its Application to Flexible Constraint Propagation.” European Journal of Operational Research 102 (1): 176–92. https://doi.org/10.1016/s0377-2217(96)00217-2.
‌
