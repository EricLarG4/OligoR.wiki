# Scope
OligoRef computes: 
* The chemical formula, 
* The electrospray series (monoisotopic and average masses and m/z as a function of z) 
* The natural and deuterated isotopic distributions of oligonucleotide anions. 
and allows comparison with experimental data.

# Input
All input parameters are located in the left sidebar.

Default values correspond to the [23TAG sequence](https://ericlarg4.github.io/SI/g4db%20report%20-%202JSM.html), binding two K<sup>+</sup> cations, in 9% deuterium oxide, at the 4- charge state. Demo data files corresponding to this analyte are available in the demo data directory.

## Analyte information
To do so, the user must input the following parameters in the left sidebar: 
* the oliognucleotide sequence (keep empty if the analyte is not DNA), 
* the molecularity of the analyte, 
* the charge state of the analyte. 
* Additional atoms accounting for cation adducts (K<sup>+</sup>, NH<sub>4</sub><sup>+</sup>), ligands, or modified nucleotides, where necessary. 

The corresponding chemical formula and number of exchangeable protons is given in the left sidebar, below these inputs.

## Exchangeable sites
The number of exchangeable protons is determined automatically or can be manually specified, which is useful for e.g., non-canonical nucleotides.
Use one of the presets or simply enter a custom number in the left sidebar.

## Isotopic abundance
Set up the percentage of deuterium and <sup>41</sup>K isotopes in the left sidebar. 
It is also possible to change the number of isotopic peaks to be calculated. Note that calculating two few peaks will result in erroneous results; make sure that the resulting isotopic distribution does decrease to ~0 at larger m/z.

# Output
All results are shown in the main panel. Figures can be exported by clicking on the download button at the top-right of a box, then selecting the .png or .pdf format button in the right sidebar. See the [figure customization and export page](https://github.com/EricLarG4/OligoR/wiki/Figure-customization-and-export) for more details.

Note that these results are valid for the analyte in the mass spectrometer (at a given charge state), and do not correspond to the solution-phase chemical formula.

## Analyte characteristics
A table that includes the total number of phosphates and neutralized phosphates, the number of exchangeable sites, the monoisotopic and average mass, and the monoisotopic and average m/z values.

## Electrospray series
A table giving the average and monoisotopic masses and m/z of the analyte at all possible charge states.

## Theoretical distribution
A plot of the isotopic envelope of the analyte, reflecting the input parameters. The values can be seen and exported from the Theoretical distribution data table.

## Reference accuracy
A plot of the isotopic envelope calculated by OligoRef with a selected species imported from MSxploR. It gives the experimental centroid value and the mass error (in ppm) vs. the theoretical centroid.