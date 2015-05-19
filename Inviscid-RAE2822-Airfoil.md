In this tutorial we will cover computing the inviscid flow about a RAE2822 airfoil using primarily quadrilateral elements of order p=4. The freestream Mach number will be set to 0.7, as to not encounter any supersonic flow. Note that FlowEDG is not currently designed to capture shocks; however we plan on implementing this capability in the future. The root directory for this tutorial is Tutorials/Steady_RAE2822Airfoil_Euler.

### Mesh Generation
For this case, we will use GMSH to generate a linear mesh composed primarily of quadrilaterals. We will then use MeshOpt to generate a high order mesh with optimized node locations (see [What MeshOpt can and can't do](https://github.com/johnmoore4/MeshOpt/wiki/What-MeshOpt-can-and-can%27t-do) ). 

Mesh generation will not be covered in detail in these tutorials. For a more comprehensive explanation, please see [MeshOpt tutorials](https://github.com/johnmoore4/MeshOpt/wiki/Tutorials).

The geometry definition for this case is contained in the STEP file `rae2822Square.stp`. We need to generate a GMSH configuration file, which we will name `rae2822.geo`. The contents of the file we will generate are duplicated below.

```
fflc = 5.0;
surf_len = 0.04;
lete_factor = 0.25;

Geometry.Tolerance = 1.0e-12;
Mesh.CharacteristicLengthMax = fflc;
Mesh.CharacteristicLengthExtendFromBoundary = 1;
Mesh.SaveParametric = 1;
Merge "rae2822Square.stp";

Mesh.Algorithm = 8;
Mesh.RecombineAll = 1;

Physical Line(6) = {1:4};
Physical Line(5) = {5,6};
Physical Surface(0) = {1};


Field[1] = Attractor;
Field[1].NodesList = {5,6};


Field[2] = Threshold;
Field[2].IField = 1;
Field[2].LcMin = 0.002;
Field[2].LcMax = surf_len;
Field[2].DistMin = 0.0;
Field[2].DistMax = 0.1;
Field[2].StopAtDistMax = 1;


Field[5] = Box;
Field[5].VOut = fflc;
Field[5].VIn = surf_len;
Field[5].XMax = 1.5;
Field[5].XMin = -0.5;
Field[5].YMax = 0.4;
Field[5].YMin = -0.2;
Field[5].ZMax = 1;
Field[5].ZMin = -1;

Field[6] = Box;
Field[6].VOut = fflc;
Field[6].VIn = 0.15;
Field[6].XMax = 30.0;
Field[6].XMin = -1.5;
Field[6].YMax = 2.5;
Field[6].YMin = -0.25;
Field[6].ZMax = 1;
Field[6].ZMin = -1;

Field[7] = Box;
Field[7].VOut = fflc;
Field[7].VIn = 0.4;
Field[7].XMax = 30.0;
Field[7].XMin = -1.5;
Field[7].YMax = 4;
Field[7].YMin = -2;
Field[7].ZMax = 1;
Field[7].ZMin = -1;



Field[11] = MathEval;
Field[11].F = "0.05 + 0.03*((x-0.5)*(x-0.5) + y*y)";


Field[10] = Min;
Field[10].FieldsList = {2,11};

Background Field = 10;

```

First, we set the far-field characteristic mesh size to 5, and the surface mesh size to 0.04. We thin import the step file `rae2822Square.stp`. Next, we tell GMSH which meshing algorithm we would like it to use. In this case, we set `Mesh.Algorithm=8` and `Mesh.RecombineAll=1`. This tells GMSH to use the Blossom meshing algorithm and to recombine the mesh into as many quadrilateral elements as possible (i.e. with as few triangular elements as possible). 

Next we set the boundary conditions: a far-field condition (ID = 6) for geometric edges 1:4 and a slip condition (ID = 5) for the airfoil with geometric edges 5 and 6. Note that we must also tag the surface to have an ID  of 0 in order for the elements to be written out correctly. We then create several size fields to more precisely control the element size distribution. If the user is not familiar with generating GMSH meshes, it is recommended that they go through GMSH's [tutorials](http://geuz.org/gmsh/doc/texinfo/gmsh.html#Tutorial) and [documentation](http://geuz.org/gmsh/doc/texinfo/gmsh.html).

We can now use GMSH to generate our linear mesh:

`gmsh -2 rae2822.geo`

Now, since we would like to use optimized nodal placement for high order elements, we need to use MeshOpt. The first step in this process is to create a MeshOpt.config file, the contents of which are listed below.

```
CaseParameters{
	GMSHFileName = rae2822.msh;
	STEPFileName = rae2822Square.stp;
	OutputFileName = rae2822BL.msh;
}

HighOrderParameters{
	Order = 4;
	TargetMinQuality = 0.9;
	OptimizedNodeSpacing = true;
}
```
The `CaseParameters` section specifies which files to read and write. MeshOpt requires a valid GMSH file and reference geometry in STEP format, as provided. We can also (optionally) specify the desired file name for the high order mesh to be generated. 

The `HighOrderParameters` section specifies order of the elements to generate along with the minimum acceptable element quality measure. Note that we set `OptimizedNodeSpacing=true` since we would like to generate elements with optimized nodal interpolation points.

We now execute MeshOpt:

`MeshOpt`

which writes the file `rae2822HO.msh` to the disk. It's always a good idea to look at MeshOpt's output to ensure that the determinant of the Jacobian matrices is always positive (the quality measure may not detect invalid non-simplex elements).

If the user prefers to generate the high order meshes with MeshOpt, we recommend reading through the [MeshOpt wiki](https://github.com/johnmoore4/MeshOpt/wiki).

If you would like to avoid using MeshOpt to generate your high order mesh, you can have GMSH generate one for you:

`gmsh -2 SD7003Airfoil.geo -order 4 -optimize_ho -ho_min 0.9 -o SD7003AirfoilHO.msh`

Since GMSH only supports creating high order meshes with equispaced nodes, you will need to set remove `OptimizedNodeSpacing = true` from the FlowEdge.config file if you choose this rout.

### Configuring the Project
We now need to generate a FlowEDG.config file. The configuration file for this case is shown below.

```
Project{
	Name = rae2822;
	MeshFile = rae2822HO.msh;
	Equation = Euler;
	Discretization = HDG;
	OptimizedNodeSpacing = true;
}

EquationParameters{
	gamma = 1.4;
	Pr = 0.72;
	M_inf = 0.7;	
	U_inf = {1,0,0};
}

NonlinearSolverParameters{
	MaxIt = 50;
	RelTol = 1.0e-10;
	Type = Quasi-Newton;
}

LinearSolverParameters{
	Restart = 200;
	MaxIt = 400;
	RelTol = 1.0e-3;
}

PostProcessingParameters{
	ValuesToSave = rho p M;
	NRefinements = 3;
}

```
This configuration file features five parameter lists (`UnsteadyParameters` is omitted since this is a steady run), briefly detailed below.

 First, we define the `Project` parameter list, where the project name, mesh file, equation, discretization, and node interpolation type are specified. Here we choose to use the HDG discretization method (as opposed to EDG) and to use optimized node spacing, since the mesh was generated with optimized nodal interpolation points. 

**As a general rule, it is generally more efficient to use EDG when p < 4 and HDG when p >= 4.**

This is followed by the `EquationParameters` list, where the physical constants and boundary conditions for the problem are specified. 

Next we specify several parameters for the nonlinear solver in the `NonlinearSolverParameters` list. Specifically, we tell the solver to use a Quasi-Newton solver to drive the relative residual to 1.0e-10 and to use no more than 50 iterations. 

We then pass parameters to the `LinearSolverParameters` list. We specify that for each linear system solve, the relative residual should be driven below 1.0e-3 using no more than 400 total iterations, with restarts every 200 iterations. 

Lastly, we tell FlowEDG which parameters to write out to a ParaView post-processing file using the `PostProcessingParameters` list. Here, it is specified that density, pressure, and Mach number are to be evaluated and written to a file using three uniform refinements for each high order element.

### Running FlowEDG
Now that we have generated a high order mesh and configured the project, the next step is to run the case. FlowEDG is provided as a statically linked binary in the directory `/flow/edge/root/bin`. The binary may be run in either serial or parallel. For a serial run, simply run FlowEDG in the project directory:

`/flow/edge/root/bin/FlowEDG`

For a parallel run, simply execute FlowEDG with mpirun:

`mpirun -np 4 `/flow/edg/root/bin/FlowEDG`

Note that since the binary was statically linked with the MPI libraries, the version of MPI used to run FlowEDG is very important. It is only recommended that FlowEDG be run with OpenMPI 1.8.3, otherwise you may get unresolved symbol errors. We have also included a statically linked mpirun that should be compatible, also in the `bin` directory. However, using a MPI library optimized for your machine will most likely provide better performance than the one we provide.

FlowEDG shouldn't require much more than a minute to compute the solution using four processors.

### Post-Processing
Now that we have computed our solution, the raw high order solution data is contained in files named solution_timestep000000_proc00000{0..4}, if we used four MPI processes. Note that steady-state solutions are written out to the "zero'th" time step. The user should never directly interface with these files, as they are compressed and written in binary to save space. These files are generally used to re-start a solution, or to generate a post-processing file at a later time.

Assuming we ran with four mpi processes, five ParaView (VTK) files will be generated, dgsolution_timestep000000_proc{0..3}.vtu and dgsolution_timestep000000.pvtu. The '.pvtu' file contains references to each of the '.vtu' files which were written by each MPI process, and is the one you will want to load into ParaView:

`paraview dgsolution_timestep000000.pvtu`

Below is an image of the solution field visualized by pressure.

![](https://s3.amazonaws.com/flowedgedata/rae2822_pressure.png)

Feel free to change parameters in the configuration file as you like to see how they effect the solution and efficiency of the solver.
