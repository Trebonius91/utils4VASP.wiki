There are different ways to visualize the electrostatic potential of a structure calculated by VASP.

Here, we will plot a charge density isosurface of the system and color this isosurface by the local potential present at this isosurface in space.

For this method, the `CHGCAR` file and the `LOCPOT` file of the system need to be calculated. General calculation settings are the same as for a [single point energy calculation](https://github.com/Trebonius91/VASP4CLINT/wiki/Singe-Point-Energy).

The following keywords need to be added to the `INCAR` file:

* `LCHARG = .TRUE.` Writes the `CHGCAR` file with the charge density of the system.
* `LVTOT = .TRUE.` Writes the total local potential (the potential energy of a unit charge set into the current point in space) to the `LOCPOT` file.

Then, open the `CHGCAR` file with `VESTA` ([visit homepage](https://jp-minerals.org/vesta/en/)). Go to _Edit -> Edit Data -> Volumetric Data_ and go to _Surface coloring_. There, load the `LOCPOT` file. 

Change the properties of the generated isosurface by going to _Objects -> Properties -> Isosurfaces..._. The isovalue (charge density at which the isosurface is plotted) can be changed in the box _Isovalue__. Further, the _Opacity_ can be changed if you want to increase or decrease the visibility of the atoms below the surface.

The resulting image can be rendered by going to: _File -> Export -> Raster Image_.