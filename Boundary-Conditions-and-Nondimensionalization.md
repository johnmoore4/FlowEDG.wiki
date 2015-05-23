### Boundary Conditions

Here we will briefly cover the types of boundary conditions currently supported in FlowEDG and how to perform nondimensionalization. Currently, the number of boundary conditions is quite limited, but we are working on adding more in the near future. The list of available boundary conditions and their corresponding ID are shown below.
* `Subsonic Far-Field` (ID = 6) -- Standard far-field boundary condition. If V_inf dot n >= 0 on a surface, an outflow boundary condition will be applied. Otherwise the boundary condition will be set to inflow. 
* `No-slip` (ID = 7) -- No-slip adiabatic boundary condition for viscous surfaces.
* `Slip` (ID = 5) -- Slip boundary condition for inviscid surfaces. Can also be used for symmetry planes.
* `Symmetry` (ID = 20) -- Alias for Slip for the sake of meshing purposes and compatibility with MeshOpt.
* `Subsonic Inflow` (ID = 3) -- Use when you would like to explicitly set an inflow boundary.
* `Subsonic Outflow` (ID = 4) -- Use when you would like to explicitly set an outflow boundary.

The boundary condition ID's must be set within GMSH's configuration files before generating the mesh. Examples of how to do this will be covered in the upcoming tutorials.

### Nondimensionalization
FlowEDG's nondimentinalization mirrors that of FUN3D. Essentially, we will assume a reference density of unity and a reference velocity equal to unity. From these assumptions and the gas constants, we can compute the required quantities of interest, primarily the Reynolds number and Mach number. A more detailed explanation of nondimensionilization will be added leater.


