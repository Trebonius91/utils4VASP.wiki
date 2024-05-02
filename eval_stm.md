This program generates STM pictures from a given `PARCHG` file of a surface slab (see in the [STM section](https://github.com/Trebonius91/VASP4CLINT/wiki/Simulation-of-STM-Pictures) how to obtain this file).

Only the `PARCHG` file is needed as input for an arbitrary system.
Two modes can be used: _constant height_, in which the unit cell is essentially cut through parallel to the x-y axis at the given z-value and _constant current_, in which the first z-value (looked from above) at which the partial charge density is equal or larger the given value is determined for each pixel in the image.
A number of command line arguments are available for the program:

* **`-mode=[word]`** Select if the _constant height_ or _constant current_ mode shall be used. `-mode=height` activates the constant height mode, `-mode=current` activates the constant current mode.
* **`-pos=[value]`** For a _constant height_ mode calculation, give the height (z-value) at which the local partial charge density shall be probed (in Angstroms).
* **`-dens=[value]`** For a _constant current_ mode calculation, give the partial charge density to which the STM tip shall be lowered for each pixel of the STM picture. Usually, values between 0.01 and 0.1 give reasonable results (comparable to experimental STM images). The larger the value, the smaller and sharper the contour of the adsorbate or the substrate surface will be. 
* **`-repeat_x=[number]`** How often the STM image of the given unit cell shall be repeated in x-direction (or more general, including nonorthogonal unit cells: the a-axis) to show the periodic pattern more clearly. _Default: 1_
* **`-repeat_y=[number]`** Similar to `repeat_x`, along the y-axis (or b-axis) of the unit cell.
* **`-grid_x=[number]`** The number of STM grid points (or pixels) that shall be calculated along the x-axis (or more general: a-axis) of the unit cell in `PARCHG`. If `repeat_x` is larger than 1, the total number of grid points of x will be multiplied by it (but not recalculated, thus not increasing the calculation effort significantly). _Default: 1_ 
* **`-grid_y=[number]`** Similar to `grid_x`, along the y-axis (or b-axis) of the unit cell.
* **`-gauss_width=[value]`** For smearing of the STM picture, to imitate an experimental STM image with limited resolution available. The given value is the width of the smearing Gaussian at half maximum (FWHM), in Angstroms. Larger values will smear the STM image out, but also increase the computation effort since more `PARCHG` data points need to be included in each STM grid point. _Default: 0.3_ 

