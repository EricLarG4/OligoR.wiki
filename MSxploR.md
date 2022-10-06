# Scope
MSxploR allows to explore an imported mass spectrum and to select the peaks of interest. The selected peaks are here processed using different options on the left panel depending on the experiment carried (kinetics, HDX or titration)
# Input
## Import MS data
Use the "Browse" button to import a mass spectrum with format .mzML or .mzXML.
## m/z range
Adjusts the spectrum's m/z range between 0 and 4,000 Da
## m/z binning width
## Data selection
* The dead time between the experiment start and the acquisition by the mass spectrometer can be specified to adjust the final kinetics data.
* Up to ten species can be selected for kinetics comparison. The species number are selected in the drop-down menu
## HDX
* In the case one uses an experimental reference press "select reference" after the peak selection. 
* For the data analysis first write the mixing time in the "Manual time (s)" part then press "select timepoint". The peak and the corresponding timepoint are then automatically exported to the MSstackR tab.
## Kinetics
Attribute the species number selected in "Data selection" to the peak selected in the "MS spectrum" window. 
## Titration
# Output
## TIC
Displays the time scale of the experiment. The window of time selection can be adjusted using the extremities of the rectangle. TIC can be exported using the download icon on top right of the tab.
## MS Spectrum
The sum of the mass spectra extracted from the TIC selection is displayed here. You can zoom on a specific peak by dragging the mouse and left-clicking around it. Double click to zoom out completely. The mass spectrum can be exported using the download icon on top right of the tab.