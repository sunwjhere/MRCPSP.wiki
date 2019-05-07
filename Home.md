Welcome to the MRCPSP wiki!

# MILP format of the MRCPSP 
For a restoration project with a set J of restoration tasks, tasks 2 to n−1 represent actual restoration tasks. Task 1 and task n are dummy tasks, representing the start and the end of all restoration tasks. The precedence relationships between tasks are represented in the form of a finish-to-start project network. Each task j ∈ J can be processed in one of several different modes s ∈ {1, 2, ..., p_j}. For every task j, there is a duration d_{j,s} and demand of u_{j,s,r} for the type r resource when executing at mode s for every time step. For the dummy start and end tasks, there is only a single mode s = 1. The duration is d_{1,1} = 0, and d_{n,1} = 0; the resource demands are u_{1,1,r} = 0 and u_{n,1,r} = 0, ∀r. The set of renewable resource types is denoted by R and the set of non-renewable resource types is denoted by
N. The resource availability of type r is represented by ar(t) at time step ∀t = 1, ..., T^h, and a_r(t) can be either constant values or nonuniform values over time. 

The mixed integer linear programming (MILP) for the multi-mode resource-constrained project scheduling problem (MRCPSP) is presented as follows, based on ([Klein 2000](https://www.springer.com/us/book/9780792386377); [Cheng et al. 2015](http://www.sciencedirect.com/science/article/pii/S0305054814001099)).

Find
\begin{linenomath*}
\begin{equation}\label{eq:EQ01}
x_{j,s,t}\in\{0, 1\},\; \forall j\in J,\; \forall s\in \{1,2,...,p_j\},\ \forall t\in[EFT_j,LFT_j]
\end{equation}
\end{linenomath*}

so that the completion time (CT) of all restoration tasks is minimal. 
\begin{linenomath*}\begin{equation}\label{eq:EQ02}
\text{minimize } \Bigg( CT = \sum_{t=EFT_{n}}^{LFT_{n}} t\cdot x_{n,1,t} \Bigg)
\end{equation}\end{linenomath*}

subjected to
\begin{linenomath*}\begin{equation}\label{eq:EQ03}
\sum_{t = EFT_j}^{LFT_j} \sum_{s=1}^{p_j} x_{j,s,t} = 1,\; \forall j\in J
\end{equation}\end{linenomath*}

\begin{linenomath*}\begin{equation}\label{eq:EQ04}
\sum_{t=EFT_i}^{LFT_i} \sum_{s=1}^{p_i} t\cdot x_{i,s,t} \leqslant \sum_{t=EFT_j}^{LFT_j} \sum_{s=1}^{p_j} \big(t-d_{\textit{j},\textit{s}}\big)\cdot x_{j,s,t},\; \forall i\in \mathrm{Pre}_j,\; \forall j\in J\ 
\end{equation}\end{linenomath*}



# Supporting Equations
EFT and LFT





