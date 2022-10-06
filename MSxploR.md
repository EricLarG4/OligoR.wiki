# Scope
The aim of this module is to: 1. Import MS data (in the mzML format), 2. Combine the desired scans (either by brushing the TIC, or manually specifying scan numbers), 3. Zooming on the desired m/z range (also by brushing or text input). 4. Exporting the obtained mass spectra to either the OligoR module (as a reference point) or the [MSstackR](https://github.com/EricLarG4/OligoR/wiki/MSstackR) and HDXplotR as an HDX time point. It also allows the user to manually specify the mixing time of each selected spectra, or use the TIC time scale (modulo a user specified void time)

# Input

The sidebar contains numerous user inputs:

* A file importer. It only accepts .mzML or .mzXML files.
* A m/z range slider, to narrow the data to process. This only impacts the speed of data summing, not the pre-processing occurring upon data import. To decrease data import speeds, the m/z range must be narrowed during conversion to the ‘.mzML’ format.
* An m/z binning slider, to define the width of data binning before summing.
* A data selection box that contains  
      > A data selection switch to select whether to select the scan range by brushing the TIC, or text input  
      > A select reference button, to send the data currently displayed in the MS spectrum window into the OligoR   tab.
      > A select data point button, to send the data to the [MSstackR](https://github.com/EricLarG4/OligoR/wiki/MSstackR) and [HDXplotR](https://github.com/EricLarG4/HDXplotR) tabs  
      > A species drop-down menu, to assign a species number (1 to 8) to the species currently processed. This allows to plot spectra and kinetics data per sample in the MSstackR and HDXplotR modules.  
      > A kinetics dead time text field, to correct the time assigned from the TIC time scale, if the acquisition was not initiated at the same time as the kinetics (which is usually the case)  
      > A manual time text field, to assign a time regardless of the TIC time scale. This is useful for continuous-flow experiments. It is expressed in seconds as it is more adapted to the time range of continuous flow experiments.  
      > A scan range and an m/z range text inputs, to accurately specify these ranges rather than selecting with a brush (see below).
## Data selection
* The dead time between the experiment start and the acquisition by the mass spectrometer can be specified to adjust the final kinetics data.
* Up to ten species can be selected for kinetics comparison. The species number are selected in the drop-down menu

## In the main window, the user can use:
* The scan range brush to combine the desired TIC region.  
      The brush window remain visible at all time which allows the user to resize and/or move it across the TIC.  
      The latter is very practical to combine the same number of spectra at different time points.  
      The time range of the brush is also kept constant when opening a new file (even if the TIC time range is different), facilitating the summing of the same number of scans across several experiments.  
* The m/z range brush to zoom in the desired m/z region.
      The scale can be reset by double-ckicking on the spectrum.

## Kinetics
Attribute the species number selected in "Data selection" to the peak selected in the "MS spectrum" window. 

# Output
The sidebar has two output, namely:

    A progress bar for the file import (that doesn’t cover the pre-processing time however)
    The manual time in min, because the input is in seconds but all other time variables are expressed in minutes.

##    The TIC, with the x-axis expressed in units of time.

    Two text fields informing on the scan and time range selected with the brush are located on the right. This can be useful to tune the selection and/or latter replicating it accurately by manual input.

##  The MS spectrum, obtained from the TIC brush input.

    One field informing on the selected m/z is located on the right, useful to tune or manually replicate the selection.

    The MS spectrum (text input), obtained from the manual text input. It is a separate instance from the brush-input spectrum, which allows to compare them.