For a band structure calculation, a high-quality single point ([see here](https://github.com/Trebonius91/VASP4CLINT/wiki/Singe-Point-Energy) or a DOS ([see here](https://github.com/Trebonius91/VASP4CLINT/wiki/Density-of-States)) calculation needs to be done first.
The only change/addition is that the **`CHGCAR` file** needs to be printed out! Add the line `LCHARG = .TRUE.` to the `INCAR` file.

After the calculation has been made, copy the `CHGCAR` file (and the input) to a new folder and add the following keywords to the `INCAR` file:

* **`ICHARG = 11`** Density will be kept fix, no self-consistency!
* **`ISMEAR = 0`** Gaussian smearing, tetrahedron smearing cannot be used for band structures!
* **`SIGMA = 0.01`** Small value needed

Further, the `KPOINTS` file must be edited, since now only a 1D path through the reciprocal space shall be sampled.
Such a path can either be set up by knowledge or with the **xcrysden program** (obtain it from [here](http://www.xcrysden.org/)). 

In order to use xcysten, the `POSCAR` file of the system of interest must be converted to an **xsf-file**. In order to do this, download the **v2xsf** program from the respective [github page](https://github.com/jenskunstmann/xsfconvert). 
Execute the program:

    v2xsf POSCAR

With this, a compressed file `POSCAR.xsf.gz` will be generated. Start the `xcrysden` program with the command:

    xcrysden 

and open the compressed xsf-file with _File -> Open Structure -> Open XSF_. After opening, go to _Tools -> k-path Selection_. In the new window, you can select points of high symmetry. Their reciprocal coordinates will directly be written on the right side.
You then either copy them manually or export them to a `name.kpf` file. 

Finally, the `KPOINTS` file should look something like this:

     K-points
     30
    line-mode
    fractional
    0.0  0.0  0.0   Gam
    0.5  0.0  0.0   X

    0.5  0.0  0.0   X
    0.0 -0.5  0.0   M

    0.5 -0.5  0.0   M
    0.0  0.0  0.0   Z

    0.0  0.0  0.5   Z
    0.0  0.0  0.0   Gam

In this file, two coordinates written in lines without empty line between them are always connected with a one-dimensional path for integration.
If the single paths shall be connected, the coordinates of the first point in the second block must be the same as of the second point of the first point, and so forth. The number in the second line of the `KPOINTS` file (30 in this case) determines on how many points along one single line the band energies shall be calculated.

After the calculation is finished, the results can be visualized with [analyze_dft](https://github.com/Trebonius91/utils4VASP/wiki/analyze_dft#band-structures).