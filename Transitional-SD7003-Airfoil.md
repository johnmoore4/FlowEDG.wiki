In this tutorial we will compute the unsteady, transitional flow about a SD7003 airfoil at a Reynolds number of 60,000 and Mach number of 0.2 using quadrilateral elements of order p = 4. The root directory for this case is `Tutorials/Unsteady_SD7003Airfoil_Navier-Stokes`.

### Mesh Generation
The same procedure used in the previous tutorials will be repeated here to generate a high order mesh. If you prefer to generate the high order mesh entirely within GMSH, feel free to do so instead of using MeshOpt.

The geometry definition for this case is contained in the file `SD7003_2D_FF50C.stp`. We create a GMSH configuration file:
```
fflc = 5.0;
surf_len = 0.02;
lete_factor = 0.25;

Mesh.CharacteristicLengthMax = fflc;
Mesh.CharacteristicLengthExtendFromBoundary = 0;
Mesh.SaveParametric = 1;

Merge "SD7003_2D_FF50C.stp";


Mesh.Algorithm=8;
Mesh.RecombineAll=1;

Physical Line(6) = {1:4};
Physical Line(7) = {5:6};
Physical Surface(0) = {1};

Field[1] = Attractor;
Field[1].NodesList = {5,6};
Field[1].NNodesByEdge = 200;

Field[2] = Threshold;
Field[2].IField = 1;
Field[2].LcMin = 0.002;
Field[2].LcMax = 0.1;
Field[2].DistMin = 0.0;
Field[2].DistMax = 0.2;
Field[2].StopAtDistMax = 1;


Field[3] = Box;
Field[3].VOut = fflc;
Field[3].VIn = 0.5*surf_len;
Field[3].XMax = 1.5;
Field[3].XMin = 0.97;
Field[3].YMax = 0.05;
Field[3].YMin = -0.04;
Field[3].ZMax = 1;
Field[3].ZMin = -1;

Field[5] = Box;
Field[5].VOut = fflc;
Field[5].VIn = surf_len;
Field[5].XMax = 3;
Field[5].XMin = -0.15;
Field[5].YMax = 0.2;
Field[5].YMin = -0.1;
Field[5].ZMax = 1;
Field[5].ZMin = -1;

Field[6] = Box;
Field[6].VOut = fflc;
Field[6].VIn = 2*surf_len;
Field[6].XMax = 5;
Field[6].XMin = -0.25;
Field[6].YMax = 0.75;
Field[6].YMin = -0.2;
Field[6].ZMax = 1;
Field[6].ZMin = -1;

Field[7] = Box;
Field[7].VOut = fflc;
Field[7].VIn = 4*surf_len;
Field[7].XMax = 10;
Field[7].XMin = -1;
Field[7].YMax = 1.5;
Field[7].YMin = -0.5;
Field[7].ZMax = 1;
Field[7].ZMin = -1;


Field[8] = Box;
Field[8].VOut = fflc;
Field[8].VIn = 0.25;
Field[8].XMax = 25;
Field[8].XMin = -3;
Field[8].YMax = 3;
Field[8].YMin = -3;
Field[8].ZMax = 1;
Field[8].ZMin = -1;

Field[9] = Box;
Field[9].VOut = fflc;
Field[9].VIn = 1;
Field[9].XMax = 100;
Field[9].XMin = -10;
Field[9].YMax = 10;
Field[9].YMin = -10;
Field[9].ZMax = 1;
Field[9].ZMin = -1;


Field[10] = Min;
Field[10].FieldsList = {2,3,5,6,7,8,9};

Background Field = 10;
```

It should be noted that this mesh is finer than that of the previous cases since it will need to capture small-scale turbulent structures that may convect downstream for a significant distance before dissipating.

The next step is to create the high order mesh. For this case, we will choose an order of p=4 and to use optimized nodal interpolation points, as in the previous examples. The MeshOpt.config file for this case is:

```
CaseParameters{
	GMSHFileName = SD7003Airfoil.msh;
	STEPFileName = SD7003_2D_FF50C.stp;
	OutputFileName = SD7003AirfoilBL.msh;
}

BLParameters{
	GenerateBL = true;
	Thickness = 0.07;
	NLayers = 7;
}

HighOrderParameters{
	Order = 4;
	TargetMinQuality = 0.9;
	OptimizedNodeSpacing = true;
}
```

We now generate the high order mesh as before by executing MeshOpt within the project root directory. This will create a high order mesh named `SD7003AirfoilBL.msh`.

### Configuring and running the solver
Now that we have a valid high order mesh, we can configure the run with a FlowEDG.config file. The configuration file for this case is:
```
Project{
	Name = Transitional_SD7003;
	Equation = Navier-Stokes;
	MeshFile = SD7003AirfoilBL.msh;
	Discretization = HDG;
	OptimizedNodeSpacing = true;
}

EquationParameters{
	gamma = 1.4;
	Pr = 0.72;
	Re = 6.0e4;
	M_inf = 0.2;
	U_inf = {0.997564050259824,0.069756473744125,0}; # alpha = 4 degrees
}

NonlinearSolverParameters{
	MaxIt = 50;
	RelTol = 1.0e-4;
	Type = Quasi-Newton;
}

LinearSolverParameters{
	RelTol = 1.0e-4;
	MaxIt = 200;
	Restart = 200;
}

UnsteadyParameters{
	SolveUnsteady = true;
	dt = 0.01;
	Nt = 1000;
	Integration = DIRK33;
#	Restart = true;
#	RestartTimestep = 0;
}

PostProcessingParameters{
#	PostProcessOnly = true;
#	ValuesToSave = rho M s |Vort|;
#	StartTimestep = 1000;
#	NRefinements = 2;
}
```
The primary differences between this configuration file and those of the previous tutorials is that we have added a a new parameter list, `UnsteadyParameters`, and have commented out the post-processing settings. Again, we choose to discretize using the HDG method. The Reynolds number is set to 60,000 and the Mach number to 0.2. 

Under the `UnsteadyParameters` list, we signify that we would like to run the solver in unsteady mode by setting `SolveUnsteady = true`. We set the time step to 0.01, and the number of time steps to 1000. Finally, we select to use the DIRK33 scheme, which is a three stage, third-order-accurate diagonally-implicit Runge-Kutta method. Note that we have commented out the `Restart` and `RestartTimestep` options. These are here to demonstrate that you can restart a solution by setting them to the appropriate values if the solver terminates prematurely.

All of the post-processing parameters have been commented out. If they were to be uncommented before the start of the run, post-processing solution files will be written at each time step. This is slow and will consume an enormous amount of disk space. Therefore, we encourage users to post-process each time step individually after the entire run has completed using the process outlined in the section below.



We are now ready to run the solver.

**Please be aware that this run will require approximately 10 hours to compute using four MPI processes**

`mpirun -np 4 FlowEDG`

You may stop and restart the solver at any point by setting `Restart=true` and `RestartTimestep` to the appropriate value.

### Post-Processing
Is is recommended to post-process each time step individually, invoking FlowEDG each time step to generate the post-processing data and then deleting it once you are done post-processing that time step. Our preferred method is detailed below:

1. Uncomment the parameters in `UnsteadyParameters`.
2. Set `StartTimestep` to the time step that you would like to post-process.
3. Run FlowEdge as before with the same number of mpi processes as the solution was computed with.
4. Post-process the solution in ParaView.
5. Delete the '.pvtu' and '.vtu' files to free up disk space.

We have written a Python script that loops through the time steps and automates this procedure. Feel free to contact us for a copy or for suggestions on how to write one.

Below is a plot of density for time step = 1000.
![](https://s3.amazonaws.com/flowedgedata/DensityWaves.png)

An animation of the entire run can be found [here](https://www.youtube.com/watch?v=G5S9Eq_cZdw).

