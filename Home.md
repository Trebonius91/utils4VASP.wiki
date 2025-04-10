## Welcome to the utils4VASP wiki!


In the **first part**, a short **overview of different calculation types** that we are doing with VASP is given. 
It includes some tips which we found to be useful over the last years.
The original [VASP Wiki](https://www.vasp.at/wiki/index.php/The_VASP_Manual) is of course still the main reference, but this overview could be really helpful if you just want to setup quick a new calculation of a certain kind and want to know what exactly needs to be done for this, including fixes for frequent problems or bugs.

* [Description of Input Files](https://github.com/Trebonius91/utils4VASP/wiki/Description-of-Input-Files)
* [Geometry Optimizations](https://github.com/Trebonius91/utils4VASP/wiki/Geometry-Optimization)
* [Single Point Energy](https://github.com/Trebonius91/utils4VASP/wiki/Singe-Point-Energy)
* [Ab Initio Molecular Dynamics](https://github.com/Trebonius91/utils4VASP/wiki/Ab-Initio-Molecular-Dynamics)
* [Machine-Learning Force Fields](https://github.com/Trebonius91/utils4VASP/wiki/Machine%E2%80%90Learning-Force-Fields)
* [Normal Modes and IR Spectrum](https://github.com/Trebonius91/utils4VASP/wiki/Normal-Modes-and-IR-Spectrum)
* [Implicit Solvation](https://github.com/Trebonius91/utils4VASP/wiki/Implicit-Solvation)
* [Gibbs Free Energies](https://github.com/Trebonius91/utils4VASP/wiki/Gibbs-Free-Energies)
* [External Electric Fields](https://github.com/Trebonius91/utils4VASP/wiki/External-Electric-Fields)
* [Density of States](https://github.com/Trebonius91/utils4VASP/wiki/Density-of-States)
* [Band Structure](https://github.com/Trebonius91/utils4VASP/wiki/Band-Structure)
* [Bader Charges](https://github.com/Trebonius91/utils4VASP/wiki/Bader-Charges)
* [Core Level (Shifts)](https://github.com/Trebonius91/utils4VASP/wiki/Core-Level-(Shifts))
* [Simulation of STM Pictures](https://github.com/Trebonius91/utils4VASP/wiki/Simulation-of-STM-Pictures)
* [Charge Density Difference Plots](https://github.com/Trebonius91/utils4VASP/wiki/Charge-Density-Difference-Plots)
* [Two-Dimensional Charge Densities](https://github.com/Trebonius91/utils4VASP/wiki/Two%E2%80%90Dimensional-Charge-Densities/)
* [Electrostatic Potential](https://github.com/Trebonius91/utils4VASP/wiki/Electrostatic-Potential)
* [Nudged Elastic Band](https://github.com/Trebonius91/utils4VASP/wiki/Nudged-Elastic-Band)
* [TS Optimization](https://github.com/Trebonius91/utils4VASP/wiki/TS-Optimization)
* [Steered Molecular Dynamics](https://github.com/Trebonius91/utils4VASP/wiki/Steered-Molecular-Dynamics)

In the **second part**, all **scripts and programs included into the repository are described**. The method as well as the handling for each of them is outlined and short examples are given were appropriately.

* [gen_incar.py](https://github.com/Trebonius91/utils4VASP/wiki/gen_incar.py) (generate a template for an `INCAR` file for all calculation types presented here)
* [analyze_poscar.py](https://github.com/Trebonius91/utils4VASP/wiki/analyze_poscar.py) (generate `KPOINTS` and `POTCAR` files for a `POSCAR file and analyze it)
* [build_adsorbate.py](https://github.com/Trebonius91/utils4VASP/wiki/build_adsorbates.py) (place and align adsorbates on substrate structures)
* [build_alloy.py](https://github.com/Trebonius91/utils4VASP/wiki/build_alloy.py) (build `POSCAR files for metal alloys: bulk, surface or droplet)
* [manage_mlff_md.py](https://github.com/Trebonius91/utils4VASP/wiki/manage_mlff_md.py) (check and correct MD of surface slabs with potentially unstable ML-FFs)
* [manage_neb.py](https://github.com/Trebonius91/utils4VASP/wiki/manage_neb.py) (prepare, restart, check and evaluate nudged elastic band (NEB) calculations)
* [modify_poscar.py](https://github.com/Trebonius91/utils4VASP/wiki/modify_poscar.py) (modify a `POSCAR file, shift, multiply, insert, conversion etc.)

* [analyze_slab](https://github.com/Trebonius91/utils4VASP/wiki/analyze_slab) (analysis of MD simulations of surface slabs: element densities, diffusion coefficients etc.)
* [cut_unitcell](https://github.com/Trebonius91/utils4VASP/wiki/cut_unitcell) (cut an arbitrary shaped surface unit cell from a given surface slab)
* [eval_bader](https://github.com/Trebonius91/utils4VASP/wiki/eval_bader) (evaluation of Bader charge calculations, automatically calculate actual partial charges)
* [eval_stm](https://github.com/Trebonius91/utils4VASP/wiki/eval_stm) (generation of STM pictures (constant height and constant current) from `PARCHG` files)
* [manage_cls](https://github.com/Trebonius91/utils4VASP/wiki/manage_cls) (preparation and evaluation of core level shift calculations for many atoms at once)
* [modify_xdatcar](https://github.com/Trebonius91/utils4VASP/wiki/modify_xdatcar) (Modification of VASP trajectory files: shifts, modifications, pick frames etc.)
* [mlff_select](https://github.com/Trebonius91/utils4VASP/wiki/mlff_select) (fast selection of ML-FF local reference configurations from one or several `ML_AB` files)
* [partial_dos](https://github.com/Trebonius91/utils4VASP/wiki/partial_dos) (Evaluation of density of states calculations, plot DOS of certain atoms or orbitals)
* [split_freq](https://github.com/Trebonius91/utils4VASP/wiki/split_freq) (prepare and evaluate VASP frequency calculations, split the calculation in parts for large systems)
* [vasp2trainset](https://github.com/Trebonius91/utils4VASP/wiki/vasp2trainset) (Generate machine-learned potential training set files from different VASP calculation types)
* [mlp_quality](https://github.com/Trebonius91/utils4VASP/wiki/mlp_quality) (Evaluate the quality of an optimized machine-learned potential against VASP training/verification set)