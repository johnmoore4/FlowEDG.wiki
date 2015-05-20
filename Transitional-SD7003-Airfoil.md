In this tutorial we will compute the unsteady, transitional flow about a SD7003 airfoil at a Reynolds number of 60,000 and Mach number of 0.2 using quadrilateral elements of order p = 4. The root directory for this case is `Tutorials/Unsteady_SD7003Airfoil_Navier-Stokes`.

### Mesh Generation
The same procedure used in the previous tutorials will be repeated here to generate a high order mesh. If prefer to generate the high order mesh entirely within GMSH, feel free to do so instead of using MeshOpt.

The geometry definition for this case is contained in the file `SD7003_2D_FF50C.stp`. 