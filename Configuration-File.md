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
* 