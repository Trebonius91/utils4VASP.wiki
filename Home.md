## Welcome to the utils4VASP wiki!

## A: Overview of VASP Calculation Types

A short overview and tutorial of important VASP calculation types, for which utils4VASP is helpful, is given in the following pages.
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
* [DDEC6 Charges](https://github.com/Trebonius91/utils4VASP/wiki/DDEC6-Charges)
* [Wannier Orbitals](https://github.com/Trebonius91/utils4VASP/wiki/Wannier-Orbitals)
* [Core Level (Shifts)](https://github.com/Trebonius91/utils4VASP/wiki/Core-Level-(Shifts))
* [Simulation of STM Images](https://github.com/Trebonius91/utils4VASP/wiki/Simulation-of-STM-Images)
* [Charge Density Difference Plots](https://github.com/Trebonius91/utils4VASP/wiki/Charge-Density-Difference-Plots)
* [Two-Dimensional Charge Densities](https://github.com/Trebonius91/utils4VASP/wiki/Two%E2%80%90Dimensional-Charge-Densities/)
* [Electrostatic Potential](https://github.com/Trebonius91/utils4VASP/wiki/Electrostatic-Potential)
* [Nudged Elastic Band](https://github.com/Trebonius91/utils4VASP/wiki/Nudged-Elastic-Band)
* [TS Optimization](https://github.com/Trebonius91/utils4VASP/wiki/TS-Optimization)
* [Steered Molecular Dynamics](https://github.com/Trebonius91/utils4VASP/wiki/Steered-Molecular-Dynamics)

## B: Included Scripts and Programs
The scripts are programs included into utils4VASP are described in the following. The method as well as the handling for each of them is outlined and short examples are given were appropriately.

### Setup 

* [gen_incar.py](https://github.com/Trebonius91/utils4VASP/wiki/gen_incar.py): Generate INCAR file templates for several job types
* [gen_poscar.py](https://github.com/Trebonius91/utils4VASP/wiki/gen_poscar.py): Build POSCAR files of bulk and surface slab structures 
* [analyze_poscar.py](https://github.com/Trebonius91/utils4VASP/wiki/analyze_poscar.py): Analyze POSCAR, generate KPOINTS and POTCAR
* [modify_poscar.py](https://github.com/Trebonius91/utils4VASP/wiki/modify_poscar.py): Modify POSCAR: multiply, transform, shift, insert etc.
* [build_adsorb.py](https://github.com/Trebonius91/utils4VASP/wiki/build_adsorb.py): Place adsorbates on surface, set translation, rotation
* [split_freq](https://github.com/Trebonius91/utils4VASP/wiki/split_freq): Divide frequency calculations for large molecules

### Evaluation

* [modify_xdatcar](https://github.com/Trebonius91/utils4VASP/wiki/modify_xdatcar):  Modify trajectory files: multiply, shift, pick etc.
* [analyze_md](https://github.com/Trebonius91/utils4VASP/wiki/analyze_md): Analyze MD trajectories for RDFs, diffusion, density etc.
* [analyze_dft](https://github.com/Trebonius91/utils4VASP/wiki/analyze_dft): Analyze DFT calculations (Bader charges, STM, CLS, pDOS)
* [check_geoopt.py](https://github.com/Trebonius91/utils4VASP/wiki/check_geoopt.py): Monitor geometry optimizations with selective dynamics
* [manage_neb.py](https://github.com/Trebonius91/utils4VASP/wiki/manage_neb.py): Setup, monitor and restart NEB calculations

### ML-FF

* [mlff_select](https://github.com/Trebonius91/utils4VASP/wiki/mlff_select): Heuristic selection of local reference configurations
* [vasp2trainset](https://github.com/Trebonius91/utils4VASP/wiki/vasp2trainset): Generate ML-FF training sets from VASP calculations
* [mlp_quality](https://github.com/Trebonius91/utils4VASP/wiki/mlp_quality): Determine quality of MLPs for VASP validation set
* [manage_mlff_md.py](https://github.com/Trebonius91/utils4VASP/wiki/manage_mlff_md.py): Manages unstable VASP ML-FF MD simulations
















