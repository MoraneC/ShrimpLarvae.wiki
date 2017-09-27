# Function used with OpenDrift 

## _Vertical_module_

Have 2 functions which are activated if process of Vertical movement is implemented in the configuration of the IBM. Cannot work together.


**Verticalmodule:** Implement the vertical displacement of the particles without the diffusivity coefficient.

Activated by `Processes:verticalmodule` is True
To implement only buoyancy, turn `processes:Buoyancy` to True
To implement only Settlement, turn `processes:Settlement` to True

**Verticalmixing:** Implement the vertical displacement of the particles with the diffusivity coefficient

Activated by `Processes:turbulentmixing` is True.
To implement only Diffusivity, set `processes:buoyancy` and `processes:Settlement` to **False**.


## _Get_2Dvar_interp_

Is getting the Bathymetry of the point coordinates by interpolation
