This program generates reference data for training of different machine-learned potentials (MLPs) from VASP calculations. 
Currently, second generation Behler artificial neural networks (ANN) and message-passing atomic cluster expansion (MACE) MLPs are supported, and further MLP flavors will be added in the future.

Three types of VASP calculations can be translated:

* Nudged elastic band ([NEB](https://github.com/Trebonius91/utils4VASP/wiki/Nudged-Elastic-Band)) calculations 
* VASP on-the-fly ML-FF training set data, condensed in the [ML_AB file](https://github.com/Trebonius91/utils4VASP/wiki/Machine%E2%80%90Learning-Force-Fields).
* (AI)MD simulations, with subsequent recalculation (currently mainly used for MACE fine-tunings)

 
