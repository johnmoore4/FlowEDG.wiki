Runtime parameters are passed to FlowEDG through a configuration file named EDG.config which must be located in the current working directory. EDG.config reads groups of parameters, called parameter lists. Currently there are six available parameter lists:

1. Project
2. EquationParameters
3. NonlinearSolverParameters
4. LinearSolverParameters
6. UnsteadyParameters
5. PostProcessingParameters

The list of current valid options are detailed below for each of the parameter lists. A sample configuration file containing currently supported parameters and their default values is located in the Demo directory.

### Project
* Name (default = ) -- Name of the project.
* Equation (default = Euler, Navier-Stokes) -- Specify which governing equation to solve. Currently, the only two supported options are Euler and Navier-Stokes.
* MeshFile (default = ) -- Name of the GMSH mesh file. 
* Discretization (default = EDG, HDG) -- Specifies whether to use EDG or HDG discretization. Generally, it is ok to use HDG for 2D, but EDG should be used in 3D unless p > 3.
* OptimizedNodeSpacing (default = true) -- Specifies whether or not the specified mesh uses optimized node spacing (see the MeshOpt wiki for more details).

### EquationParameters
* gamma (default = 1.4) -- ratio of specific heats
* Pr (default = 0.72) -- Prandtl number
* Re (default = 1000) -- Reynold's number
* M_inf (default = 0.3) -- Freestream Mach number
* U_inf (default = {1,0,0}) -- Unit freestream velocity vector (magnitude must be 1).

### NonlinearSolverParameters
* Type (default = Quasi-Newton, Newton) -- Which non-linear solver to use. Quasi-Newton does not update the Jacobian every time step, while Newton does.
* MaxIt (default = 1000) -- Maximum number of iterations. 
* RelTol (default = 1.0e-8) -- The tolerance for Newton's method, normalized by the initial residual norm.
* MinStep (default = 1.0e-3) -- The minimum allowable search length. If Newton does not converge using this length, the solver will terminate.

 ### LinearSolverParameters
* Method (default = GMRES) -- The linear solver algorithm to use. The only currently supported algorithm is GMRES.
* RelTol (default = 1.0e-4) -- The relative tolerance to which the linear system is solved.
* Orthog (default = ICGS, DGKS) -- The type of orthogonalization strategy for GMRES to use. 
* MaxIt (default = 1000) -- The maximum number of total iterations allowed (including restarts).
* Restart (default = 500) -- The GMRES orthogonalization will restart every `Restart` iterations.
* MaxRestarts (default = 20) -- The maximum allowed number of restarts.

### Unsteady Parameters
