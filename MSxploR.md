# Scope
The aim of this module is to: 
1. Import MS data (in the .mzML format), 
2. Combine the desired scans by _brushing _the TIC, 
3. Zoom on the m/z range of the species of interest to select its isotopic distribution (also by _brushing_). 
4. Export the obtained mass spectra to either: 
   * [OligoRef](https://github.com/EricLarG4/OligoR/wiki/OligoRef) module as a reference point 
   * [MSstackR](https://github.com/EricLarG4/OligoR/wiki/MSstackR) as an HDX time point with a fixed mixing time (e.g. for continuous-flow experiments)
   * [TimeR](https://github.com/EricLarG4/OligoR/wiki/TimeR) for time-dependent experiments (e.g. binding kinetics, real-time HDX experiments)

It also allows the user to manually specify the mixing time of each selected spectra, or use the TIC time scale (modulo a user specified void time)

# Input

## Sidebar

The sidebar contains most user inputs.

### MS file import

File import is performed at the top of the sidebar using the following inputs:

* The file importer is located in the _Import MS data_ box. It accepts .mzML or .mzXML files, which are open formats.
* The _m/z_ range slider, to narrow the data to process. To increase data import speeds, the m/z range may be narrowed during conversion to the ‘.mzML’ format.
* The _m/z_ binning slider, to define the width of data binning before summing. Higher resolution instruments and higher charge states require narrower binning. This is not critical for centroid determination or signal quantification, but may be of importance for isotopic deconvolution.

### Data information and transfer

After importing MS data (see above) and selecting the species (_m/z_ range) and time range of interest (see *Main window* below), the user may add the necessary information and transfer the data to another processing module using the following boxes:  

* The _Data selection_ box contains 
  - A species drop-down menu, to assign a species number (1 to 8) to the species currently processed. This applies to the data sent to any module using the boxes below
  - A kinetics dead time field, to correct the time assigned from the TIC time scale, if the acquisition was not initiated at the same time as the kinetics (which is usually the case)
* The _HDX_ box contains    
  - A select reference button, to send the data currently displayed in the MS spectrum window into the [OligoRef](https://github.com/EricLarG4/OligoR/wiki/OligoRef) module
  - A select data point button, to send the data to the [MSstackR](https://github.com/EricLarG4/OligoR/wiki/MSstackR) module
  - A manual time field, to assign a mixing time (regardless of the TIC time scale) for e.g. continuous-flow experiments
* The _Kinetics_ box with a button to send the data to the [TimeR](https://github.com/EricLarG4/OligoR/wiki/TimeR) module (e.g. real-time HDX, binding kinetics)
* The _Titration_ box contains
  - Two fields to assign the ligand stoichiometry (in the species of interest) and its total concentration in solution.
  - Two buttons to send the data to [TitratR](https://github.com/EricLarG4/OligoR/wiki/TitratR) as either a _target_ or an internal reference (for response factor determination)

## Main window

### Data selection
In the main window, the user can combine spectra in the _TIC_ box. The scan range must be selected by brushing the desired time range. Note that:  
* The brush window remain visible at all time which allows the user to resize and/or move it across the TIC.  This is very practical to combine the same number of spectra at different time points.  
* The time range of the brush is also kept constant when opening a new file (at the same time range where possible), facilitating the summing of the same number of scans across several experiments.  
The species of interest is selected in the _MS spectrum_ box by brushing the corresponding _m/z_ range. The scale can be reset by double-ckicking on the spectrum.

### Figure theming
See the [figure customization and export page](https://github.com/EricLarG4/OligoR/wiki/Figure-customization-and-export).

# Output

All results are shown in the main panel. Figures can be exported by clicking on the download button at the top-right of a box, then selecting the .png or .pdf format button in the right sidebar. See the [figure customization and export page](https://github.com/EricLarG4/OligoR/wiki/Figure-customization-and-export) for more details.

## TIC

* The TIC, with the x-axis expressed in units of time, is shown in the _TIC_ box
* The selected time and scan ranges are indicated in the _Selected time range_ and _Selected scans_ boxes on the right-hand side of the _TIC_ box

## MS spectrum

* The MS spectrum, obtained from the TIC brush input, is shown in the _MS spectrum_ box
* The selected m/z range is indicated in the _Selected m/z_ box on the right-hand side of the _MS spectrum_ box

## Transfer boxes

All boxes below the MS spectrum contains data table containing the data transferred to other modules, and are useful for diagnostics only.