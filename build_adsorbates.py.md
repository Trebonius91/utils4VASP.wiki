This script enables the placement of arbitrary adsorbate molecules or atoms on arbitrary structures (surfaces seen as standard case).
In order to execute it, **at least two files** need to be present in the current folder:

* **`POSCAR_surf`** The geometry of the surface (or more general: the substrate) on which the adsorbates shall be placed. _Cartesian coordinates_ must be given! Use the (modify_poscar.py script)[add link] if the current file has direct coordinates.
* **`adsorb_list.dat`** A command file, containing information about the species and the positions (center of masses relative to the surface and the Euler angles defining their orientations).

Besides being in cartesian coordinates, the surface slab in `POSCAR_surf` is assumed to be orthogonal to the z (or c) axis and be located in the lower half of the unit cell!

A typical `adsorb_list.dat` file looks like this:

     sb  3.20  6.46  2.5  0.0 0.0 0.0
     c-o  12.4 0.5   2.0  90.0 90.0 0.0
     local1  5.0  3.12  1.8  90.0 124.0 34.2

In this case, a single Sb atom is placed at x=3.20 Ang. and y=6.46 Ang. with respect to the cartesian coordinate system defined by `POSCAR_surf`. The z-coordinate (2.5 Ang.) defines the position _with respect to the highest atom in the surface slab_, such that the Sb atom is placed 2.5 Ang. above the surface, if its upper layer is a flat plane with the z-axis being its normal vector. 
The three zeros are the Euler angles, which in case of a point-particle are of course not used.

The second adsorbate is a cabon monoxide molecule (CO), located 2.0 Ang. above the surface (the distance between its lowest atom and the highest atom in the surface). The 90°,90°,0 Euler angles let the molecule be oriented upwards (parallel to the z-axis) and with the C atom below the O atom. 

Finally, a user-defined molecule is introduced via the `local1` specifier. In this case, 