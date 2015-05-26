In this tutorial we will compute the viscous solution about a SD7003 airfoil at low Reynolds number using quadrilateral elements of order p=5. Since most of the process for running this case is similar to the first tutorial, fewer details will be given. The root directory for this tutorial is `Tutorials/Steady_SD7003Airfoil_Navier-Stokes`.

### Mesh Generation
Much like the in the first tutorial, we will generate a low order quad-dominated mesh with GMSH and then generate a high order mesh with MeshOpt. Note that you may generate the high order mesh (including boundary layer) with GMSH if you don't want to use MeshOpt. 

The geometry definition for this case is contained in the file `SD7003TE.stp`. The contents of the GMSH configuration file for this case, `SD7003Airfoil.geo` are copied below.

```

fflc = 10.0;
surf_len = 0.05;
lete_factor = 0.25;

Mesh.CharacteristicLengthMax = fflc;
Mesh.SaveParametric = 1;
Merge "SD7003TE.stp";


Mesh.Algorithm=8;
Mesh.RecombineAll=1;


Physical Line(6) = {1:4};
Physical Line(7) = {5:7};
Physical Surface(0) = {1};

Field[1] = Attractor;
Field[1].NodesList = {5:7};

Field[2] = Threshold;
Field[2].IField = 1;
Field[2].LcMin = 0.002;
Field[2].LcMax = surf_len;
Field[2].DistMin = 0.0;
Field[2].DistMax = 0.15;
Field[2].StopAtDistMax = 1;


Field[5] = Box;
Field[5].VOut = fflc;
Field[5].VIn = surf_len;
Field[5].XMax = 4;
Field[5].XMin = -0.25;
Field[5].YMax = 0.2;
Field[5].YMin = -0.1;
Field[5].ZMax = 1;
Field[5].ZMin = -1;

Field[6] = Box;
Field[6].VOut = fflc;
Field[6].VIn = 0.1;
Field[6].XMax = 12;
Field[6].XMin = -0.5;
Field[6].YMax = 0.75;
Field[6].YMin = -0.25;
Field[6].ZMax = 1;
Field[6].ZMin = -1;

Field[7] = Box;
Field[7].VOut = fflc;
Field[7].VIn = 0.25;
Field[7].XMax = 30;
Field[7].XMin = -1;
Field[7].YMax = 2;
Field[7].YMin = -0.5;
Field[7].ZMax = 1;
Field[7].ZMin = -1;


Field[8] = Box;
Field[8].VOut = fflc;
Field[8].VIn = 0.5;
Field[8].XMax = 50;
Field[8].XMin = -3;
Field[8].YMax = 3;
Field[8].YMin = -1;
Field[8].ZMax = 1;
Field[8].ZMin = -1;

Field[9] = Box;
Field[9].VOut = fflc;
Field[9].VIn = 1.5;
Field[9].XMax = 100;
Field[9].XMin = -10;
Field[9].YMax = 10;
Field[9].YMin = -5;
Field[9].ZMax = 1;
Field[9].ZMin = -1;

Field[11] = MathEval;
Field[11].F = "0.04 + 0.03*((x-0.5)*(x-0.5) + y*y)";

Field[10] = Min;
Field[10].FieldsList = {2,5,6,7,8,9,11};

Background Field = 10;
``` 

Other than the refinement fields being different, the primary distinction between this file and that of the first tutorial is that the airfoil geometric edges (5:7) are assigned a boundary condition ID of 7 (no-slip) instead of 6 (slip). 

We generate the initial mesh as follows:

`gmsh -2 SD7003Airfoil.geo`

Again, we create a MeshOpt.config file, this time with a `BLParameters` list:

```
CaseParameters{
	GMSHFileName = SD7003Airfoil.msh;
	STEPFileName = SD7003TE.stp;
	OutputFileName = SD7003AirfoilBL.msh;
}

BLParameters{
	GenerateBL = true;
	Thickness = 0.07;
	NLayers = 6;
	GrowthRatio = 1.4; 
}

HighOrderParameters{
	Order = 5;
	TargetMinQuality = 0.9;
	OptimizedNodeSpacing = true;
}
```

The primary difference between this configuration file and that of the first tutorial is the addition of the `BLParameters` list and the fact that `Order` has been increased to 5. In the BLParameters list, we tell MeshOpt that we would like it to generate a boundary layer by setting `GenerateBL=true`. By default, MeshOpt will generate a boundary layer on all edges/surfaces with a boundary condition ID of 7, although this behavior can be modified. We then specify the desired thickness, number of layers, and growth ratio within the boundary layer.

To generate the high order mesh, execute MeshOpt within the project root directory. This will create a high-order mesh file named `SD7003AirfoilBL.msh`.

### Configuring and running the solver
Now that we have created a mesh with elements of order p=5, we can now configure the project. The FlowEDG.config file is copied below.

```
Project{
	Name = SD7003;
	Equation = Navier-Stokes;
	MeshFile = SD7003AirfoilBL.msh;
	Discretization = HDG;
	OptimizedNodeSpacing = true;
}

EquationParameters{
	gamma = 1.4;
	Pr = 0.72;
	Re = 6e3;
	M_inf = 0.1;
	U_inf = {0.999390827019096,0.034899496702501,0};  # alpha = 2 degrees
}

NonlinearSolverParameters{
	MaxIt = 100;
	RelTol = 1.0e-10;
	Type = Quasi-Newton;
}

LinearSolverParameters{
	RelTol = 1.0e-3;
	MaxIt = 400;
	Restart = 100;
}

PostProcessing{
	ValuesToSave = rho p M s |Vort|;
	NRefinements = 3;
}
```

The configuration file for this case is very similar to that of the first tutorial. The primary differences are:
* The Equation has been changed from Euler to Navier-Stokes
* Specification of the Reynolds number (6000) and Prandtl number (0.72). 
* Changed the freestream velocity to correspond to an angle of attack of 2 degrees
* Additional values are written out during post-processing, including entropy and vorticity magnitude

Now that the configuration file has been generated, we are free to run the solver. Assuming that we want to run on four processors:

`mpirun -np 4 FlowEDG`

This case should take several minutes to run using four MPI processors. The post-processing files will be automatically written once the solution has converged.

## Post-Processing
The solution can now be post-processed in ParaView. Below is a plot of Mach number.
![](https://s3.amazonaws.com/flowedgedata/Steady_SD7003_Mach.png)