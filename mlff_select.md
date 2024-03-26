This program enables fast and fully controlled selections of basis sets for VASP machine-learning force fields. Further, training sets of several on-the-fly learning can be combined.

It takes one or several **`ML_AB` files** and writes a new file **`ML_AB_sel`**, which can be used for subsequent generations of ML-FFs (see [here](https://github.com/Trebonius91/VASP4CLINT/wiki/Machine%E2%80%90Learning-Force-Fields#generate-a-fast-ml-ff)).

The program offers a number of keywords, which need to be given as command line arguments, e.g.:

    mlff_select -keyword1 -keyword2 -keyword3

If a overview of all important keywords and the general functionality of the program is needed, type:

    mlff_select -help

The following keywords (either required or optional) are available:

* **`-ml_ab=[file1],[file2],...`** The list of `ML_AB` files that shall be analyzed and processed by the program. Up to 20 different files can be used. Example: `-ml_ab=ML_AB_liquid,ML_AB_solid1,ML_AB_solid2`
* **`-nbasis=[number]`** The desired total number of basis functions to be selected by the program. In this option, the same number is used for all involved elements. In principle, arbitrary numbers can be chosen. There are, however, restraints. The number shall not be larger than the total number of different atoms of the element with the smallest number of atoms (e.g., 1000 configurations with 3 Pt atoms per configuration, then, `nbasis` needs to be smaller than 3000). Further, huge numbers might still lead to memory problems with the VASP Refit calculation. Numbers larger than 10.000 are thus currently not recommended. 
* **`nbasis_el=[el1:number1],[el2:number2],...`** Number of basis functions, resolved by elements. This option should be used if one element is much less abundant than the others. If, e.g., a system with 200 Ga and 5 Pt atoms has been trained, a useful choice might be `nbasis_el=Ga:8000,Pt:4000`. In general, however, the number for scarce elements should not be too low since the amount of needed total memory is determined by the element with the largest number of basis functions.
* **`cutoff=[value]`** The radial (and angular) cutoff (in Angstroms) to be used in the subsequent refit calculation. This keyword is analogous to the `ML_RCUT1` and `ML_RCUT2` keywords of VASP (see [here](https://github.com/Trebonius91/VASP4CLINT/wiki/Machine%E2%80%90Learning-Force-Fields#on-the-fly-training)). Currently, radial and angular cutoffs cannot be distinguished. With this, useful basis function selections can be provided for refits with different cutoffs.
* **`grad_frac=[value]`** (_optional_) The fraction of basis functions to be allocated for atoms with the largest gradient components. The mlff_select program calculates the gradient norm of each atom in each configuration from the gradient data provided within the `ML_AB` file(s). From the global list of atoms with their gradients, the N atoms with the largest gradients are taken as basis functions, where N is the total number of desired basis functions times this fraction for each element, respectively (if `nbasis_el` is given). The idea is that atoms with large gradients might be part of extreme situations such as almost merging atoms or unwanted dissociations, such that a disproportionately high fraction of these outliers is included into the training set, increasing the overall stability of the force field (extrapolation problems become less likely). _Default: 0.1_
* **`train_div=[value]`** (_optional_) Increasing the diversity of the included basis set. All atoms within the given `ML_AB` file(s) are sorted by their number of neighbors. The fraction of the total basis functions given by this keyword is chosen by uniformly picking atoms of all neighbor-number bins, independent of the total number of atoms in each bin. If this value is raised, more atoms from less populated bins are taken, thus increasing the number if outliers in the training set. _Default: 0.1_
* **`rdf2adf=[value]`** (_optional_) Relative weight of radial distribution function (RDF) and angular distribution function (ADF) weights in the final clustering of atoms within each neighborhood-diversity bin. Example: `rdf2adf=2.0`: RDF will have 67% weight, ADF will have 33% weight. This effect of this keyword is so far not well tested, therefore, the default (equal weight of both) should be a good choice. _Default: 1.0_

