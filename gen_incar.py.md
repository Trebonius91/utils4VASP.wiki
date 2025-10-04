This script generates a template for an `INCAR` file of any of the calculation types presented in this Wiki.
Each keyword is explained by a brief command, further, different options are commented in/out if they are useful as well.
The following options are available (simply add the command line argument when invoking the script):

* **`-single_point`** A simple energy+gradient calculation for a given structure (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Singe-Point-Energy) for details)
* **`-geoopt`** A geometry optimization to find the next local minimum (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Geometry-Optimization) for details)
* **`-aimd`** An ab-initio molecular dynamics (AIMD) calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Ab-Initio-Molecular-Dynamics) for details)
* **`-freq`** A normal mode frequency calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Normal-Modes-and-IR-Spectrum) for details)
* **`-solvation`** A single point calculation with implicit solvation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Implicit-Solvation) for details)
* **`-dos`** A density of states calculation (orbital-resolved) (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Density-of-States) for details)
* **`-band`** An electronic band structure calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Band-Structure) for details)
* **`-charge`** A Bader/DDEC6 partial charge calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Bader-Charges) and [here](https://github.com/Trebonius91/utils4VASP/wiki/DDEC6-Charges) for details)
* **`-wannier`** A localized Wannier orbital construction (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Wannier-Orbitals) for details)
* **`-cls_is`** An initial state core level shift calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Core-Level-(Shifts)) for details)
* **`-cls_fs`** A final state core level shift calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Core-Level-(Shifts)) for details)
* **`-stm`** A simulation of a STM image (production of data) (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Simulation-of-STM-Pictures) for details)
* **`-neb`** A nudged elastic band (NEB) calculation with the VTST addon (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Nudged-Elastic-Band) for details)
* **`-ts_opt`** A transition state (TS) optimization with the VTST addon (see [here](https://github.com/Trebonius91/utils4VASP/wiki/TS-Optimization) for details)
* **`-steered`** A steered (ab-initio) molecular dynamics simulation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Steered-Molecular-Dynamics) for details)
* **`-mlff_train`** A on-the-fly ML-FF training calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Machine%E2%80%90Learning-Force-Fields#on-the-fly-training) for details)
* **`-mlff_select`** A reselection of ML-FF local reference configurations (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Machine%E2%80%90Learning-Force-Fields#reselection-of-training-set-data) for details)
* **`-mlff_refit`** A refit of a ML-FF to obtain its fast version (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Machine%E2%80%90Learning-Force-Fields#reselection-of-training-set-data) for details)
* **`-mlff_md`** A ML-FF molecular dynamics simulation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Machine%E2%80%90Learning-Force-Fields#apply-a-ml-ff) for details)