This script builds a `POSCAR` file of a bulk or surface slab system, based on the most common lattice systems and surface facets.

An arbitrary number of elements can be added to the slab and their distribution on the lattice positions is done by chance, such that random alloys can be built.

To start the script, simply call it in the command line, together with the following keywords:
* **`-lattice=[option]`** The chosen crystal lattice for the system. Currently available are: `fcc` (face-centered cubic), `hcp` (hexagonal close package) and `sc` (simple cubic).
* **`-facet=[option]`** Which crystal facet shall be oriented in z-direction. If vacuum is introduced in z-direction, the slab corresponds to a surface of the respective facet. Currently available are: **for fcc**: `111`, `100`, `110`: **for hcp**: `0001`, `10-10`; **for sc**: `100`, `110`. If the keyword is not given, the first facet in the list for the respective lattice will be chosen, e.g., `0001` for `hcp`.
* **`-el_symbols=[list]`** The list of element symbols for the contained elements. This list determines in which order the elements will be given in the POSCAR file. Example: `-el_symbols=Ga,Ag,In`. An arbitrary number of elements can be given. There will however an error be thrown if any element has zero atoms (see below).
* **`-el_freq=[list]`** The relative frequency of the elements in the system. Arbitrary numbers can be given, they are normalized internally. For example: `-el_freq=0.5,0.25,0.25`: 50% of the atoms will be element 1, and 25% each are element 2 and 3. The same result is reached with the command `-el_freq=10,5,5`. The number of values given must be identical to the number of elements in `-el_symbols´. Further, any element must be represented by at least one atom, else, an error is thrown. The placement of the elements is done by chance on the atom positions in the chosen lattice.
* **`-lat_const=[value]`** The lattice constant of the chosen lattice, in Angstroms. Default value is 3.0.
* **`-unit_x=[number]`** The number of lattice unit cells along the x axis (or, more general, the a axis). All given lattice facet unit cells contain only one atom, such that the total number of atoms in the system is equal to the product of the units in all three directions.
* **`-unit_y=[number]`** The number of lattice unit cells along the y axis (or, more general, the b axis).
* **`-unit_z=[number]`** The number of lattice unit cells along the z axis (or, more general, the c axis).

Further, a number of optional keywords with default values can be given to fine-tune the generation of the system:

* **`-z_vac=[value]`** Size of the vacuum above the slab. Default: 20 Angstrom (i.e., a surface slab with enough separation to minimize interactions). If a bulk system shall be simulated, give 0 as value.
* **`-x_vac=[value]`** Analog to `-z_vac`, but along the x-axis. Default: 0 Angstrom.
* **`-x_vac=[value]`** Analog to `-z_vac`, but along the x-axis. Default: 0 Angstrom.
* **`-z_shift=[value]`** Shift of the whole unit cell along the z axis. Default: 0 Angstrom. Give a value here if you want to have a slab in the center of the unit cell, with vacuum to both sides.
* **`-x_shift=[value]`** Shift of the whole unit cell along the x axis. Default: 0 Angstrom. Give a value here and in the other shifts to generate an isolated particle.
* **`-y_shift=[value]`** Shift of the whole unit cell along the y axis. Default: 0 Angstrom. Give a value here and in the other shifts to generate an isolated particle.


In the following, some example cases for typical setups are given:

**Case 1: bulk**: If we want to generate a bulk cell, for example with Sn and Ni, we could give a command like this:

    build_alloy.py -elnum=2 -unit_num=8 -el_symbols=Sn,Ni -natoms=450,62 -z_vac=0.0 

An alloy containing 512 atoms on a regular 8x8x8 grid is built. Note that only the x and y grid dimensions are predefined by the `-unit_num` argument. The dimension of the z grid needs to be defined indirectly by the total number of atoms. Here, 450+62=512, with 8x8=64 per layer, such that 8 layers are filled in the z-direction, leading to the symmetric cubic simulation cell.

**Case 2: surface slab**: A surface slab containing Ga, Cu and Ag is generated with the following command:

    build_alloy.py -elnum=3 -unit_num=5 -el_symbols=Ga,Cu,Ag -natoms=200,30,20 -z_vac=25

The alloy contains 250 atoms in total, with 25 atoms per layer in z-direction (10 layers in total). A vacuum of 25 Angstrom is introduced in z-direction.

**Case 3: isolated droplet**: To generate an isolated alloy droplet containing Sn, Ag and Pt, use the following command:

    build_alloy.py -elnum=3 -unit_num=10 -el_symbols=Sn,Ah,Pt -natoms=700,150,150 -z_vac=25 -x_vac=25 -y_vac=25

A droplet (initially a cube) containing 1000 atoms in total is built, with 25 Angstroms of vacuum around it. Add the keywords `-z_shift` etc. to move the droplet in the middle of the simulation cell.