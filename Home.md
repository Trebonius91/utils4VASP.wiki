## Welcome to the VASP4CLINT wiki!


In the **first part**, a short **overview of different calculation types** that we are doing with VASP is given. 
It includes some tips which we found to be useful over the last years.
The original [VASP Wiki](https://www.vasp.at/wiki/index.php/The_VASP_Manual) is of course still the main reference, but this overview could be really helpful if you just want to setup quick a new calculation of a certain kind and want to know what exactly needs to be done for this.

* [Description of Input Files](https://github.com/Trebonius91/VASP4CLINT/wiki/Description-of-Input-Files)
* [Geometry Optimizations](https://github.com/Trebonius91/VASP4CLINT/wiki/Geometry-Optimization)
* [Single Point Energy](https://github.com/Trebonius91/VASP4CLINT/wiki/Singe-Point-Energy)
* [Ab Initio Molecular Dynamics](https://github.com/Trebonius91/VASP4CLINT/wiki/Ab-Initio-Molecular-Dynamics)
* [Machine-Learning Force Fields](https://github.com/Trebonius91/VASP4CLINT/wiki/Machine%E2%80%90Learning-Force-Fields)
* [Normal Modes and IR Spectrum](https://github.com/Trebonius91/VASP4CLINT/wiki/Normal-Modes-and-IR-Spectrum)
* [Implicit Solvation](https://github.com/Trebonius91/VASP4CLINT/wiki/Implicit-Solvation)
* [Gibbs Free Energies](https://github.com/Trebonius91/VASP4CLINT/wiki/Gibbs-Free-Energies)
* [External Electric Fields](https://github.com/Trebonius91/VASP4CLINT/wiki/External-Electric-Fields)
* [Density of States](https://github.com/Trebonius91/VASP4CLINT/wiki/Density-of-States)
* [Band Structure](https://github.com/Trebonius91/VASP4CLINT/wiki/Band-Structure)
* [Bader Charges](https://github.com/Trebonius91/VASP4CLINT/wiki/Bader-Charges)
* [Core Level (Shifts)](https://github.com/Trebonius91/VASP4CLINT/wiki/Core-Level-(Shifts))
* [Simulation of STM Pictures](https://github.com/Trebonius91/VASP4CLINT/wiki/Simulation-of-STM-Pictures)
* [Charge Density Difference Plots](https://github.com/Trebonius91/VASP4CLINT/wiki/Charge-Density-Difference-Plots)
* [Two-Dimensional Charge Densities](https://github.com/Trebonius91/VASP4CLINT/wiki/Two%E2%80%90Dimensional-Charge-Densities/)
* [Electrostatic Potential](https://github.com/Trebonius91/VASP4CLINT/wiki/Electrostatic-Potential)
* [Nudged Elastic Band](https://github.com/Trebonius91/VASP4CLINT/wiki/Nudged-Elastic-Band)
* [TS Optimization](https://github.com/Trebonius91/VASP4CLINT/wiki/TS-Optimization)
* [Steered Molecular Dynamics](https://github.com/Trebonius91/VASP4CLINT/wiki/Steered-Molecular-Dynamics)

In the **second part**, all **scripts and programs included into the repository are described**. The method as well as the handling for each of them is outlined and short examples are given were appropriately.

* [build_adsorbate.py](https://github.com/Trebonius91/VASP4CLINT/wiki/build_adsorbates.py) (place and align adsorbates on substrate structures)
* [manage_mlff_md.py](https://github.com/Trebonius91/VASP4CLINT/wiki/manage_mlff_md.py) (check and correct MD of surface slabs with potentially unstable ML-FFs)

* [analyze_slab](https://github.com/Trebonius91/VASP4CLINT/wiki/analyze_slab) (analysis of MD simulations of surface slabs: element densities, diffusion coefficients etc.)
* [eval_bader](https://github.com/Trebonius91/VASP4CLINT/wiki/eval_bader) (evaluation of Bader charge calculations, automatically calculate actual partial charges)
* [eval_stm](https://github.com/Trebonius91/VASP4CLINT/wiki/eval_stm) (generation of STM pictures (constant height and constant current) from `PARCHG` files)
* [manage_cls](https://github.com/Trebonius91/VASP4CLINT/wiki/manage_cls) (preparation and evaluation of core level shift calculations for many atoms at once)
* [mlff_select](https://github.com/Trebonius91/VASP4CLINT/wiki/mlff_select) (fast selection of ML-FF local reference configurations from one or several `ML_AB` files)
* [split_freq](https://github.com/Trebonius91/VASP4CLINT/wiki/split_freq) (prepare and evaluate VASP frequency calculations, split the calculation in parts for large systems)