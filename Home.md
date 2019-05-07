Welcome to the MRCPSP wiki!

# MILP format of the MRCPSP 
For a restoration project with a set ![img](http://latex.codecogs.com/svg.latex?J) of restoration tasks, tasks 2 to ![img](http://latex.codecogs.com/svg.latex?n)−1 represent actual restoration tasks. Task 1 and task n are dummy tasks, representing the start and the end of all restoration tasks. The precedence relationships between tasks are represented in the form of a finish-to-start project network. Each task ![img](http://latex.codecogs.com/svg.latex?j) j ∈ ![img](http://latex.codecogs.com/svg.latex?J) can be processed in one of several different modes ![img](http://latex.codecogs.com/svg.latex?s) ∈ {1, 2, ..., ![img](http://latex.codecogs.com/svg.latex?p_%7Bj%7D)}. For every task ![img](http://latex.codecogs.com/svg.latex?j), there is a duration ![img](http://latex.codecogs.com/svg.latex?d_%7Bj%2Cs%7D) and demand of ![img](http://latex.codecogs.com/svg.latex?u_%7Bj%2Cs%2Cr%7D) for the type r resource when executing at mode s for every time step. For the dummy start and end tasks, there is only a single mode s = 1. The duration is ![img](http://latex.codecogs.com/svg.latex?d_%7B1%2C1%7D) = 0, and ![img](http://latex.codecogs.com/svg.latex?d_%7Bn%2C1%7D) = 0; the resource demands are ![img](http://latex.codecogs.com/svg.latex?u_%7B1%2C1%2Cr%7D) = 0 and ![img](http://latex.codecogs.com/svg.latex?u_%7Bn%2C1%2Cr%7D)= 0, ∀![img](http://latex.codecogs.com/svg.latex?r). The set of renewable resource types is denoted by ![img](http://latex.codecogs.com/svg.latex?R) and the set of non-renewable resource types is denoted by ![img](http://latex.codecogs.com/svg.latex?n). The resource availability of type ![img](http://latex.codecogs.com/svg.latex?r) is represented by ![img](http://latex.codecogs.com/svg.latex?a_%7Br%7D%28t%29) at time step ∀t = 1, ..., ![img](http://latex.codecogs.com/svg.latex?T%5Eh), and ![img](http://latex.codecogs.com/svg.latex?a_%7Br%7D%28t%29) can be either constant values or nonuniform values over time. 

The mixed integer linear programming (MILP) for the multi-mode resource-constrained project scheduling problem (MRCPSP) is presented as follows, based on ([Klein 2000](https://www.springer.com/us/book/9780792386377); [Cheng et al. 2015](http://www.sciencedirect.com/science/article/pii/S0305054814001099)).

Find
![img](http://latex.codecogs.com/svg.latex?%5Cfrac%7B%5Csigma%7D%7B%5Cmu%7D)


![img](http://latex.codecogs.com/svg.latex?d_%7Bj%2Cs%7D)


![img](http://latex.codecogs.com/svg.latex?x_%7Bj%2Cs%2Ct%7D%5Cin%5C%7B0%2C1%5C%7D%2C%5Cforallj%5CinJ%2C%5Cforalls%5Cin%5C%7B1%2C2%2C...%2Cp_j%5C%7D%2C%5C%5Cforall+t%5Cin%5BEFT_j%2CLFT_j%5D)





\begin{equation}\label{eq:EQ01}
x_{j,s,t}\in\{0, 1\},\; \forall j\in J,\; \forall s\in \{1,2,...,p_j\},\ \forall t\in[EFT_j,LFT_j]
\end{equation}


so that the completion time (CT) of all restoration tasks is minimal. 
\begin{equation}\label{eq:EQ02}
\text{minimize } \Bigg( CT = \sum_{t=EFT_{n}}^{LFT_{n}} t\cdot x_{n,1,t} \Bigg)
\end{equation}

subjected to
\begin{equation}\label{eq:EQ03}
\sum_{t = EFT_j}^{LFT_j} \sum_{s=1}^{p_j} x_{j,s,t} = 1,\; \forall j\in J
\end{equation}

\begin{equation}\label{eq:EQ04}
\sum_{t=EFT_i}^{LFT_i} \sum_{s=1}^{p_i} t\cdot x_{i,s,t} \leqslant \sum_{t=EFT_j}^{LFT_j} \sum_{s=1}^{p_j} \big(t-d_{\textit{j},\textit{s}}\big)\cdot x_{j,s,t},\; \forall i\in \mathrm{Pre}_j,\; \forall j\in J\ 
\end{equation}



# Supporting Equations
EFT and LFT





