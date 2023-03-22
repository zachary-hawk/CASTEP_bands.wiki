# Introduction

CASTEP is a plane-wave, pseudopotential electronic structure code used for calculating _ab initio_ material properties. 

It is common to calculate spectral properties, that is energy dispersion relations and densities of states. Almost every publication using DFT methods will include some sort of band structure or DOS, however generating these plots is usually only possible using packages which do not really allow for easy customisation. The other alternative is the each researcher writes their own scripts to parse the data and generate plots. This is the motivation behind CASTEP-bands.

This is a Python module for reading and manipulating CASTEP .bands files. The aim to to allow the user to generate high-quality, publication ready figures of band structures and DOS. 

All plots are generated with matplotlib and are therefore easily customisable to the users requirements. 