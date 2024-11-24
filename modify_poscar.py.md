This python script performs several modifications of `POSCAR` files for a convenient modification of periodic structures in general.
It can multiply unit cells, shift some or all atom of a unit cell by a certain factor, convert between fractional and cartesian coordinates, freeze or unfreeze certain atoms and insert another structure into a POSCAR file, by removing all atoms of it in the area where collisions could occur.

The script is managed entirely via command line arguments. To apply it, go into a folder where the `POSCAR` file is located and execute the script. If no arguments are given, all available commands are written. Else, the desired operation is done and a modified file named `POSCAR_mod` is written. The modified (or unmodified) structure can be also stored as xyz file, which is then called `poscar_mod.xyz`.

List of available commands:

* **`-shift=a,b,c`** Shift all or some chosen atoms in the unit cell by a vector in direct coordinates, given by the values after the command.  If only some atoms shall be moved, the commands `select_el` or `select_ind` can be used to select the atoms that shall be moved (for example only some adsorbate molecules, but not the underlying surface and other molecules). For example: `-shift=0.1,0.5,0.0`, would shift the atoms mostly along the b axis, but not along the c axis.
* **`-multiply=a,b,c` ** Multiplies the unit cell, such that a supercell with many identical unit cells is obtained. For example: `multiply=3,3,1`, would be suitable if a surface slab shall be multiplied threefold in both directions.
* **`-frac2cart`** Translate a `POSCAR` given in fractional/direct coordinates to cartesian coordinates.
* **`-cart2frac`** Translate a `POSCAR` given in cartesian coordinates to fractional/direct coordinates.
* **`-map2unit`** If image flags are present in a `POSCAR` file, for example after doing a MD simulation where some atoms moved several unit cells, they are removed and all atoms are put back into the unit cell. 
* **`-freeze=list`** Set the movement flags of all atoms belonging to the given list of elements to `F F F`, i.e., freezes them for a selective dynamics. For example `-freeze=Si,O` would freeze all atoms of a silica surface, whereas the Pt cluster located on it is still movable.
* **`-select_el=list`** If only some atoms shall be moved with the `shift` command, select the elements whose atoms shall be moved. Example `-select_el=C,H`** selects only C and H atom, maybe of an anthracene molecule adsorbed on a metal surface.
* **`-select_ind=list`** Select all indices of atoms that shall be moved with the `shift` command, if for example only some atoms of a certain element shall be moved. Both individual indices and longer lists of connected indices can be given simultaneously. For example: `-select_ind=20,51-76,82,100-110`.
* **`-insert_struc=a,b,c`** 