# Overview

GrowClust3D is a new-and-improved Julia implementation of GrowClust, a software package for the relative relocation of earthquake hypocenters. Just as in the original (Fortran90) implementation, GrowClust3D uses a clustering approach to relocate earthquake catalogs based on differential time data obtained (externally by the user) from waveform cross-correlation. The Julia release includes several new features that will likely be of interest to users, including:
* the ability to relocate using travel time grids obtained from 3D models
* the option to parallelize uncertainty quantification through multithreading or multiprocessing
* the explicit use of map projections and station elevations during the relocation process
* the removal of array size constraints, which are now determined on the fly
* the refinement of several program defaults and definitions to improve algorithm robustness
* and more yet to come!

If you use GrowClust3D in your work, please take care to cite our upcoming manuscript: Trugman et al., Seismological Research Letters (2022). Full publication details will be updated after peer review.

# Installation

# Algorithm Control File

# Input Files

# Running the Program

# Output Files

# Examples
