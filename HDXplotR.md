# Purpose
The HDXplotR tab is used to plot the centroids as a function of time, convert said centroids to number of unexchanged sites NUS using the deuterium content, charge, and reference centroid m/z, and plot the results. Non-linear fitting of the results can also be achieved.
# Principle
Centroid masses (<i>m/z</i>)<sub>t</sub> are extracted from the selected spectra by calculating the average isotopic mass mi weighted by the abudance a<sub>i</sub>:  
	(m/z)<sub>t</sub> = <span class="math">
  <span class="frac">
    <span class="num">∑<sub>i</sub> m<sub>i</sub>a<sub>i</sub></span>
    <span class="fracbar">/</span>
    <span class="den">∑<sub>i </sub>a<sub>i</span>
</span>
$$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$
The NUS is defined as the measured mass shift between the sample centroid mass (m/z)t at a time t calculated abovce and that of the fully-exchanged reference centroid (m/z) (user supplied, can be determined in OligoR), converted to mass units by multiplying by |z| (user-supplied), and divided by the apparent isotopic mass shift for a single site (ms):

\(NUS_t = \frac{[(m/z)_t-(m/z)_\infty ]|z|}{\Delta m_s}\)
# Features
## User input
In the sidebar, the user can input:  

 1. The choice of timescale (manual or TIC)  
 2. The deuterium content pre- and post-exchange  
 3. The m/z of the fully-exchanged reference  
 4. The charge of the analyte (the reference and the kinetics data must have the same charge)  
 5. Non-linear fitting parameter initial values, for a double exponential decay  

In the main window, the user can select the data points to be converted to NUS by clicking on the corresponding table lines, or simply tick the select all box, from the data table (see output).
## Output
The output is composed of two plots and on table:

 1. The raw exchange plot displays the centroid values as a function of time
    * The time axis depends on the selected timescale (manual or TIC)
    * All species are displayed in the same color (gray by default)
 2. The data table that presents the centroid and NUS values for each data point, alongside the time (for all timescales), the species number, the reference centroid and charge used in the NUS calculation, and the selected timescale (hidden by default)
    * The user-selected lines are colored in orange
    * The table is sortable, searchable and exportable in the clipboard or csv/Excel files
 3. The <i>NUS</i> exchange plot, which is the same as the raw plot, except for the y-axis that is now NUS values
    * Species are colored differently
    * Non-linear fitting is also displayed there