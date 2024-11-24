This program evaluates MD trajectories of surface slabs, either liquid systems or mixed liquid/solid systems. 

Both VASP format XDATCAR files (the usual case) and xyz files originating from a periodic calculation (usually LAMMPS) can be processed.

To start the program, simply type the name and a list of possible commands appears. 

* **`-lammps`** A xyz file named `dump.xyz` will be read in instead of the default `XDATCAR`. The program still assumes a periodic system. The dimensions of the unit cell (so far only orthogonal) need to be read in from the separate file `box_dims.dat`, where the axis lengths in Angstrom must be written in a single line (x,y and z)
* **`-write_traj`** In addition to the analysis, all trajectory frames are written to the file `trajectory.xyz`. Only useful if a `XDATCAR` file is read in and you want to visualize the dynamics.
* **`-track_atoms=[list of numbers]`** The time-dependent x-,y- and z-coordinates of the chosen atoms during the dynamics (indices in the trajectory file, beginning from 1) are written in plot files, one file for each atom. The files are called track_atom[number].dat. Example: `-track_atoms=2,28,107` would produce three files, `track_atom2.dat`, `track_atom28.dat` and `track_atom107.dat`. Each line contains the step number (or time, if the `timestep` keyword is given, see below) and the x-, y- and z-coordinates of the respective atom. 