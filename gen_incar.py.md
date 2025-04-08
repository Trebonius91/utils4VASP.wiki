This script generates a template for an `INCAR` file of any of the calculation types presented in this Wiki.
Each keyword is explained by a brief command, further, different options are commented in/out if they are useful as well.
The following options are available (simply add the command line argument when invoking the script):

* **`-single_point`** A simple energy+gradient calculation for a given structure (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Singe-Point-Energy) for details)
* **`-geoopt`** A geometry optimization to find the next local minimum (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Geometry-Optimization) for details)
* **`-aimd`** An ab-initio molecular dynamics (AIMD) calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Ab-Initio-Molecular-Dynamics) for details)
* **`-freq`** A normal mode frequency calculation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Normal-Modes-and-IR-Spectrum) for details)
* **`-solvation`** A single point calculation with implicit solvation (see [here](https://github.com/Trebonius91/utils4VASP/wiki/Implicit-Solvation) for details)