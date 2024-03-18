Welcome to the slsim progress tracker!

slsim is under development. Currently it has 10 contributers and we welcome everyone who wants to contribute.
This page tracks the completed tasks, tasks under progress, tasks under to do list, and suggested tasks.
https://private-user-images.githubusercontent.com/51140042/313776612-892b0bbf-f401-4a91-9c7e-ff0d53fa7580.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTA3ODMwNjksIm5iZiI6MTcxMDc4Mjc2OSwicGF0aCI6Ii81MTE0MDA0Mi8zMTM3NzY2MTItODkyYjBiYmYtZjQwMS00YTkxLTljN2UtZmYwZDUzZmE3NTgwLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzE4VDE3MjYwOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWI3OGEzNjA0MzY0NGQ0YWVkNzI3ZGI3YmM0ZjJjYjVkMmFmNTJmYzNlMTc1MzhkZDVkYjg2NjkzMTRlNTM0ZWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.mrn9-SO2noo9PEOd2tWjvTz8V4sFwYCYQDcubDeggKM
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
17. Supernovae class: [PR](https://github.com/LSST-strong-lensing/slsim/pull/93)

## Tasks under progress:
1. AGN source class (Misha)
2. Line of sight structure (TZ): [PR](https://github.com/LSST-strong-lensing/sim-pipeline/pull/64)
3. Pasting OM10 lensed AGNs on host galaxies drawn from CosmoDC2 data (Padma)
4. Astropy table output of lens sample (Saketh)
5. Make testing faster
   * Remove SkyPy Pipeline from testing where not necessary
   * Cut area in SkyPy Pipeline where it needs to be generated
6. COOLEST interface
7. Opsim integration (Nikki PR)
   * Compare magnitude zero point from opsim and dp0 data.
8. Supernovae image simulation with the data provided by Justin and Nikki.
   * With Ana, find ways to inject catalogues of host galaxies+SNe (no light curve)
9. Alma PR on coadd production under selective single exposures (seeing optimized)
10. Quasar variability model (Henry Best)
    * Make sure units and band pass filters are being set
11. Update SkyPy configuration for double-Schechter red galaxies
    * Make comparison plots/notebook of source and deflector populations (luminosity/mass functions in redshift bins)

## Tasks todo:
1. Integration with Molet:
   * Provide API for observed magnified and time-corrected magnitudes of point source
   * Generate high-res image from COOLEST file
   * GOAL: test codes against the time series challenge
2. Validate SLSim images with dp0 images.
   * Test a single galaxy (not lensing) to see that for same magnitude, the noise properties match on coadd images
   * Test a single galaxy (not lensing) to see that for same magnitude, the noise properties match on single exposure
   * Generate single exposures with SLSim -> make coadd with LSST pipeline (Alma) -> check resulting coadd image with direct SLSim coadd
3. How to set the time of a supernova explosion?
4. Whether time is in physical time or observed apparent time?
5. Pasting lensed sources on existing galaxies as deflectors
   * This is needed to allow slsim lenses to be placed in realistic local and line of sight DC2 environments
   * Routines for specific galaxy in DC2 to inject lensed source
   * Interface to draw deflector mass from deflector light
6. Connecting SLSim with DESC-Roman image simulation.

## Suggested tasks:
1. Querying massive elliptical galaxies as deflectors from DP0
   * query galaxies with selection cut (massive elliptical galaxies)
   * Find description of generating/assigning deflector model
2. Testing deflector and source galaxy population (SkyPy vs DP0)
   * Update to new yaml file with double Schechter function
   * Compare distributions with either literature or DP0 (or are there scripts of the luminosity functions in DP0)

If anyone feels the necessity of adding any feature in the slsim other than above listed tasks, please feel free to add them in the suggested tasks. 

 



