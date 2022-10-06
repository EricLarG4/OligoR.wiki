# Scope
MSxploR allows to explore an imported mass spectrum and to select the peaks of interest. The selected peaks are here processed using different options on the left panel depending on the experiment carried (kinetics, HDX or titration)
# Input
The sidebar contains numerous user inputs:

   * A file importer. It only accepts .ms1 file so far (see the Raw data section).
    * A m/z range slider, to narrow the data to process. This only impacts the speed of data summing, not the pre-processing occuring upon data import. To decrease data import speeds, the m/z range must be narrowed during conversion to the ‘.ms1’ format.
    * An m/z binning slider, to define the width of data binning before summing.
    * A data selection box that contains
        A data selection switch to select whether to select the scan range by brushing the TIC, or text input
        A select reference button, to send the data currently displayed in the MS spectrum window into the OligoR tab.
        A select data point button, to send the data to the MSstackR and HDXplotR tabs
        A species dropdown menu, to assign a species number (1 to 4) to the species currently processed. This allows to plot spectra and kinetics data per sample in the MSstackR and HDXplotR modules.
        A kinetics dead time text field, to correct the time assigned from the TIC time scale, if the acquisition was not initiated at the same time as the kinetics (which is usually the case)
        A manual time text field, to assign a time regardless of the TIC time scale. This is useful for continuous-flow experiments. It is expressed in seconds as it is more adapted to the time range of continuous flow experiments.
        A scan range and an m/z range text inputs, to accurately specify these ranges rather than selecting with a brush (see below).
## Import MS data
Use the "Browse" button to import a mass spectrum with format .mzML or .mzXML.
## m/z range
Adjusts the spectrum's m/z range between 0 and 4,000 Da
## m/z binning width
Define the width of data binning before summing.
## Data selection
* The dead time between the experiment start and the acquisition by the mass spectrometer can be specified to adjust the final kinetics data.
* Up to ten species can be selected for kinetics comparison. The species number are selected in the drop-down menu

## In the main window, the user can use:
* The scan range brush to combine the desired TIC region.
       * The brush window remain visible at all time which allows the user to resize and/or move it across the TIC.
        The latter is very practical to combine the same number of spectra at different time points.
        The time range of the brush is also kept constant when opening a new file (even if the TIC time range is different), facilitating the summing of the same number of scans across several experiments.
* The m/z range brush to zoom in the desired m/z region.
      The scale can be reset by double-ckicking on the spectrum.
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