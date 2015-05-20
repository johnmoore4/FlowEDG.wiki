In this tutorial we will compute the high Mach number viscous solution about a RAE2822 airfoil using a mesh composed of primarily quadrilateral elements of order p=3. This case pushes the current limits of FlowEDG in terms of the ability to capture shocks, as this case relies on physical viscosity to stabilize shocks. We plan to add artificial viscosity for shock capturing in the future. The root directory for this tutorial is `Tutorials/Steady_RAE2822Airfoil_Navier-Stokes`.

### Mesh Generation
The same procedure used in the previous tutorials will be repeated here to generate a high order mesh. If prefer to generate the high order mesh entirely within GMSH, feel free to do so instead of using MeshOpt.

The geometry definition for this case is contained in the file `