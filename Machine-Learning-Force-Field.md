The new Machine Learning Force field (ML-FF) within VASP allows for the on-the-fly generation of force fields from AIMD trajectories. 
In total, four different calculation modes are available:

1. **On-the-fly training**: Generate a new training set and a force field.
2. **Reselection of local reference configurations** from a given training set.
3. **Generation of a  fast ML-FF** from a given trainset.
4. **Application of a generated ML-FF**, either MD calculations or geometry optimizations.

# On The Fly Training

The input for such a calculation is similar to that for an AIMD simulation (see [dedicated section](https://github.com/Trebonius91/VASP4CLINT/wiki/Ab-Initio-Molecular-Dynamics)). First, set up such a calculation for the system of interest (either NVT or NpT), then add the following keywords to the `INCAR` file:

* **`ML_LMLFF = .TRUE.`** Activates the ML-FF mode (_master keyword_).
* **`ML_MODE = train`** Activates the learning. It starts from scratch if a new calculation without previous training set data is done and continues with a given training set, if this is given in the `ML_AB` file.
* **`ML_MB = [number]`** The number of basis functions (local reference configurations) per element. Depending on the complexity and flexibility of a system, this number could be grow large. For the start 2000-4000 should be sufficient. If the maximum value is reached, old configurations are automatically replaced by new ones during learning and the number is kept.
* **`ML_MCONF = [number]`** The number of collected reference configurations (full system screenshots). Should be set to 3000-4000.
* **`ML_LBASIS_DISCARD = .TRUE.`** The calculation will not aborted if the number of collected reference configurations (`ML_MCONF`) is reached. Instead, the first configuration is deleted. Important for large systems, where `ML_MCONF` cannot be raised arbitrarily due to memory problems!
* **`ML_RCUT1 = [value]`** The cutoff for the distance (pair) descriptors in Å. The default value (since VASP 6.4.2) is 8.0, before it was 5.0. Values between those should be OK mostly. The cutoff should not be larger than half of the smallest unit cell dimension! (else, image flags will be learned).
* **`ML_RCUT2 = [value]`** The cutoff value for the angle (or three-body) descriptor in Å. Default is 5.0. Should always be smaller or equal to `ML_RCUT1`.
* **`TEBEG = [value1]`** In machine learning, a temperature-ramp should always be applied. The lower temperature should be low enough to enable a stable simulation with the early force field, but should not be too low, since the calculation might take too long and many unnecessary low-energy configurations are sampled. 300-500 K should be OK.
* **`TEEND = [value2]`** The final value of the heating ramp should be 1.2 or 1.3 times the maximum application temperature of the ML-FF. If, e.g., a ML-FF shall be applied for calculations up to 1000 K, `TEEND = 1250` might be a reasonable choice.

An on-the-fly learning can take several days for weeks. In such a case it is advisable to use our `ml_long.sh` script, which also enables steered MD options.

After learning, the (expected) quality of the force field can directly be analyzed by postprocessing the `ML_LOGFILE` file. The predicted energy+force component error can be printed out by:

    grep ERR ML_LOGFILE

If you want to **restart** a learning trajectory of a system at a certain point without the `ml_long.sh` script, it is important to the `ML_CTIFOR` parameter, which avoids the automatic dense sampling of DFT reference at the beginning of a trajectory. 
First evaluate the `ML_LOGFILE` of the previous calculation:

    grep THRUPD ML_LOGFILE

Which gives something like the following:

      .....
     # THRUPD ##################################################### ...
     # THRUPD            nstep      ctifor_prev       ctifor_new    ... 
     # THRUPD                2                3                4    ...
     # THRUPD ##################################################### ...
     THRUPD                 13   2.00000000E-03   3.46063871E-02    ...
     THRUPD                 26   3.46063871E-02   3.11928675E-02    ...
      ....
     THRUPD             434606   2.33277435E-02   2.29238666E-02    ...
     THRUPD             459015   2.29238666E-02   2.30776577E-02    ...
     THRUPD             466213   2.30776577E-02   2.31027590E-02    ...

The last `ctifor_new` value needs to be taken (2.31027590E-02) and given as keyword in the `INCAR` file for the next run: `ML_CTIFOR = 31027590E-02 in this case.
Further, the start temperature `TEBEG` must be recalculated based on the fraction of the total trajectory already sampled.

#  Reselection of Training Set Data