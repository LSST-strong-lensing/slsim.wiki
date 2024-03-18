Welcome to the slsim progress tracker!

slsim is under development. Currently it has 10 contributers and we welcome everyone who wants to contribute.
This page tracks the completed tasks, tasks under progress, tasks under to do list, and suggested tasks.

## slsim structure:
1. Source Class
2. Deflector Class
3. Variability class
4. Lens Class
5. Lens Population class
6. Observations
7. Image Simulation module
8. Plots
9. LSST science pipeline module
10. Util

## Tasks Completed:
1. Structure of the slsim: above diagram will be updated based on the full structure of the slsim.
2. Galaxy source class
   * Elliptical galaxies
   * Spiral galaxies
3. Image simulation module
   * Simulation of sharp image without any noise
   * Useful functions for image simulation (eg: producing rgb images)
4. Plots
   * Creating plot montage of random lenses  from lens class.
   * Different plotting functions for different scenario
5. LSST science pipeline module:[PR](https://github.com/LSST-strong-lensing/sim-pipeline/pull/41)
   * DP0.2 coadd image cutout
   * Extraction of PSF from coadd cutout
   * Convolution of simulated image
   * Injection of convolved image to dp0.2 cutout
   * Multiple injections to produce lens catalog
6. Notebooks: [notebooks](https://github.com/LSST-strong-lensing/slsim/tree/main/notebooks)
   * Galaxy-galaxy lensing tutorial
   * Lens-source injection
   * Multiple lens injection
   * Point source images with variability
   * Point plus extended lensing tutorial
   * Injection of variable lenses to dp0 time series images
   * Agn intrinsic variability tutorial
   * Supernova model sims


