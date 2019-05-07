Welcome to the MRCPSP wiki!

# MILP format of the MRCPSP 
For a restoration project with a set ![img](http://latex.codecogs.com/svg.latex?J) of restoration tasks, tasks 2 to ![img](http://latex.codecogs.com/svg.latex?n)−1 represent actual restoration tasks. Task 1 and task n are dummy tasks, representing the start and the end of all restoration tasks. The precedence relationships between tasks are represented in the form of a finish-to-start project network. Each task ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dj%7B%5Cin%7DJ) can be processed in one of several different modes ![img](http://latex.codecogs.com/svg.latex?s) ∈ {1, 2, ..., ![img](http://latex.codecogs.com/svg.latex?p_%7Bj%7D)}. For every task ![img](http://latex.codecogs.com/svg.latex?j), there is a duration ![img](http://latex.codecogs.com/svg.latex?d_%7Bj%2Cs%7D) and demand of ![img](http://latex.codecogs.com/svg.latex?u_%7Bj%2Cs%2Cr%7D) for the type r resource when executing at mode s for every time step. For the dummy start and end tasks, there is only a single mode s = 1. The duration is ![img](http://latex.codecogs.com/svg.latex?d_%7B1%2C1%7D%3D0), and ![img](http://latex.codecogs.com/svg.latex?d_%7Bn%2C1%7D%3D0); the resource demands are ![img](http://latex.codecogs.com/svg.latex?u_%7B1%2C1%2Cr%7D%3D0) and ![img](http://latex.codecogs.com/svg.latex?u_%7Bn%2C1%2Cr%7D%3D0), ∀![img](http://latex.codecogs.com/svg.latex?r). The set of renewable resource types is denoted by ![img](http://latex.codecogs.com/svg.latex?R) and the set of non-renewable resource types is denoted by ![img](http://latex.codecogs.com/svg.latex?n). The resource availability of type ![img](http://latex.codecogs.com/svg.latex?r) is represented by ![img](http://latex.codecogs.com/svg.latex?a_%7Br%7D%28t%29) at time step ∀![img](http://latex.codecogs.com/svg.latex?t) = 1, ..., ![img](http://latex.codecogs.com/svg.latex?T%5Eh), and ![img](http://latex.codecogs.com/svg.latex?a_%7Br%7D%28t%29) can be either constant values or nonuniform values over time. 

The mixed integer linear programming (MILP) for the multi-mode resource-constrained project scheduling problem (MRCPSP) is presented as follows, based on ([Klein 2000](https://www.springer.com/us/book/9780792386377); [Cheng et al. 2015](http://www.sciencedirect.com/science/article/pii/S0305054814001099)).

Find

![img](http://latex.codecogs.com/svg.latex?x_%7Bi%2Cs%2Ct%7D%7B%5Cin%7D%7B%5B0%2C1%5D%7D), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dj%7B%5Cin%7DJ), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Ds%7B%5Cin%7Dp_%7Bj%7D), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dt%7B%5Cin%7D%5BEFT_%7Bj%7D), ![img](http://latex.codecogs.com/svg.latex?LFT_%7Bn%7D%5D)

so that the completion time (CT) of all restoration tasks is minimal. 

![img](http://latex.codecogs.com/svg.latex?min%7B%5Csum_%7Bt%3DEFT_%7Bn%7D%7D%5E%7BLFT_%7Bn%7D%7Dt%5Ccdot%7Bx_%7Bn%2C1%2Ct%7D%7D%7D)

subjected to

![img](http://latex.codecogs.com/svg.latex?%5Csum_%7Bt%3DEFT_j%7D%5E%7BLFT_j%7D%7B%5Csum_%7Bs%3D1%7D%5E%7Bp_j%7D%7D%7Bx_%7Bj%2Cs%2Ct%7D%7D%3D1), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dj%7B%5Cin%7DJ)

![img](http://latex.codecogs.com/svg.latex?%5Csum_%7Bt%3DEFT_i%7D%5E%7BLFT_i%7D%7B%5Csum_%7Bs%3D1%7D%5E%7Bp_i%7D%7Dt%7B%5Ccdot%7D%7Bx_%7Bi%2Cs%2Ct%7D%7D%7B%5Cleqslant%7D%7B%5Csum_%7Bt%3DEFT_j%7D%5E%7BLFT_j%7D%7D%7B%5Csum_%7Bs%3D1%7D%5E%7Bp_j%7D%7D%7B%5Cbig%28t-d_%7B%5Ctextit%7Bj%7D%7D%5Cbig%29), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Di%7B%5Cin%7DPre_%7Bj%7D), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dj%7B%5Cin%7DJ)

![img](http://latex.codecogs.com/svg.latex?%5Csum_%7Bj%5Cin%7BE%28t%29%7D%7D%7B%5Csum_%7Bs%3D1%7D%5E%7Bp_j%7Du_%7Bj%2Cs%2Cr%7D%7D%7B%5Ccdot%7D%7B%5Csum_%7Bq%3D%5Cmathrm%7Bmax%7D%28EFT_j%2Ct%29%7D%5E%7B%5Cmathrm%7Bmin%7D%28LFT_j%2C%7Bt%2Bd_%7Bj%2Cs%7D-1%29%7D%7D%7Bx_%7Bj%2Cs%2Cq%7D%7D%7D%7B%5Cleqslant%7D%7Ba_r%28t%29%7D), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dt%7B%5Cin%7DH), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dr%7B%5Cin%7DR)

![img](http://latex.codecogs.com/svg.latex?%5Csum_%7Bj%3D1%7D%5E%7Bn%7D%7B%5Csum_%7Bs%3D1%7D%5E%7Bp_j%7D%7D%7Bu_%7Bj%2Cs%2Cr%7D%7D%7B%5Ccdot%7D%7B%5Csum_%7Bq%3DEFT_j%7D%5E%7BLFT_j%7Dx_%7Bj%2Cs%2Cq%7D%7D%7B%5Cleqslant%7D%7Ba_%7Br%7D%7D), ![img](http://latex.codecogs.com/svg.latex?%7B%5Cforall%7Dr%7B%5Cin%7DN)

where ![img](http://latex.codecogs.com/svg.latex?x_%7Bj%2Cs%2Ct%7D) is the binary decision variable to determine whether task ![img](http://latex.codecogs.com/svg.latex?j) finishes with mode ![img](http://latex.codecogs.com/svg.latex?s) at time step ![img](http://latex.codecogs.com/svg.latex?t); ![img](http://latex.codecogs.com/svg.latex?J) is the set of restoration tasks ![img](http://latex.codecogs.com/svg.latex?%7B%7B1%2C2%2C...%2C%24n%24%7D%7D); ![img](http://latex.codecogs.com/svg.latex?n) is the total number of tasks; ![img](http://latex.codecogs.com/svg.latex?T%5Eh) is an upper bound for the total restoration duration, which can be determined from pre-processing; ![img](http://latex.codecogs.com/svg.latex?Pre_%7Bj%7D) represents the set of tasks which precedes task ![img](http://latex.codecogs.com/svg.latex?j); ![img](http://latex.codecogs.com/svg.latex?H%3D%7B1),2,...,![img](http://latex.codecogs.com/svg.latex?T%5Eh%7D); ![img](http://latex.codecogs.com/svg.latex?EFT_%7Bj%7j) and ![img](http://latex.codecogs.com/svg.latex?LFT_%7Bj%7j) are the earliest finishing time and the latest finishing time of task ![img](http://latex.codecogs.com/svg.latex?j), respectively.






