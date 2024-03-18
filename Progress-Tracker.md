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
5. LSST science pipeline module: [PR](https://github.com/LSST-strong-lensing/sim-pipeline/pull/41)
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
7. Refactoring of some naming conventions and base classes: [PR](https://github.com/LSST-strong-lensing/sim-pipeline/pull/31)
8. Allowed different astropy cosmologies in the generation of galaxy population: [PR](https://github.com/LSST-strong-lensing/sim-pipeline/pull/73)
9. Skeleton for point source: [PR](https://github.com/LSST-strong-lensing/sim-pipeline/pull/72)
   * Variability class is created: This class manages variability of a source.
   * Quasar_catalog folder (here one can put code to generate realistic point source. eg: agn, currently it has a fake quasar catalog generator)  and Quasar class are created.
   * Created a source class which deals with the individual source. This class handles all the source related tasks which are intrinsic to source. This function calls the Variability class to determine variable magnitude of the source.
   * Added a function in the image simulation module to get point source image properties  from lens class.
   * Added a coordinate system function. Users can define their coordinate through this function and use it for image simulation.
   * Static and variable point source image simulation: this function is in image simulation module
10. Renamed sim-pipeline to slsim.
11. Pypi release
    * Pypi project repository
    * Release after renaming
12. lsst  science pipeline for dp0.2 time series images: [PR](https://github.com/LSST-strong-lensing/slsim/pull/88)
    * Query visit information for each visits.
    * Create data_ids, visit_ids, and get date and time for each visit before querying single exposure images for it
    * Query desired single exposure images based on (b) and create cutouts from single exposures with correct coordinates.
    * Create a time series dp0.2 images from this. 
    * Extract single-epoch PSF and noise/exposure time and add them to simulated lenses.
    * Document notebook and write definitions in pipeline.
13. Exposure times or weight map for Poisson noise estimates  for coadd.
14. Class for point source plus extended host: [PR](https://github.com/LSST-strong-lensing/slsim/pull/95)
15. Skeleton for supernovae lens population
16. Variability with interpolation


