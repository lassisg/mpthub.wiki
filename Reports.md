Now that analysis has been done, the user may export the reports. As before, the 'Save' sub-menu, under the 'File' menu, is disabled at startup. It becomes enabled only after analysis, if ok.

Disabled menu:

![export_results-disabled](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/File_menu_export-disabled.png "Export results (disabled)")

Enabled menu:

![export_results-enabled](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/File_menu_export-enabled.png "Export results (enabled)")

There are currently three reports available:

## Individual Particle Analysis

This report contains five sheets, described below:

![mode_sheets](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Individual_Particle_Analysis-sheets.png "Individual Particle Analysis report sheets")

### Data

This sheet contains the data from each valid trajectory Mean-squared Displacement (MSD) and Diffusivity efficiency coefficient (<em>D<sub>eff</sub></em>).

![mode_data](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Individual_Particle_Analysis-data.png "Individual Particle Analysis report data")

### \<MSD> vs Time

This sheet contains the Ensemble Mean-squared Displacement (\<MSD>) plot.

![ensemble_msd](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Ensemble_MSD_plot.png "Ensemble MSD plot")

### MSD vs Time

This sheet contains the MSD (Mean-squared Displacement) plot with all trajectories.

![individual_msd_plot](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Individual_MSD_plot.png "Individual MSD plot")

### \<<em>D<sub>eff</sub></em>> vs Time

This sheet contains the Ensemble effective diffusivity (\<<em>D<sub>eff</sub></em>>) chart.

![ensemble_deff](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Ensemble_Deff_plot.png "Ensemble Deff plot")

### <em>D<sub>eff</sub></em> vs Time

This sheet contains the effective diffusivity (<em>D<sub>eff</sub></em>) plot with all trajectories.

![individual_deff_plot](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Individual_Deff_plot.png "Individual Deff plot")

## Transport Mode Characterization

This report has three sheets, described below:

![mode_sheets](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Transport_Mode_Characterization-sheets.png "Transport Mode Characterization report sheets")

### Data

This sheet contains the data from each valid trajectory Mean-squared Displacement (MSD) in a logarithm scale.

![mode_data](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Transport_Mode_Characterization-data.png "Transport Mode Characterization report data")

### MSD vs Time

This sheet contains the Mean-squared Displacement (MSD) log-log plot with all trajectories.

![mode_msd](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Transport_Mode_Characterization-plot.png "Transport Mode Characterization report MSD plot (log-log)")

### Characterization

This sheet contains:

- List all valid trajectories slopes;
- Transport Mode Characterization table count;
- Summary information:
  - **\<slope>**: Slope average;
  - **N**: Number of slopes (equal number of valid trajectories);
  - **STD**: Standard Deviation.

![mode_chararcterization](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Transport_Mode_Characterization-chararcterization.png "Transport Mode Characterization report sheets")

## Einstein-Stokes Calculation - D0_Dw-Microviscosity

This report has only one sheet, named _**Microviscosity**_.
It contains the data for calculating microviscosity, <em>D<sub>0</sub>/D<sub>W</sub></em> ratio and some other intermediate calculations.
For the Einstein-Stokes, the particle size is considered to be of <em>200 nm</em>\*.

**\*The particle size can be changed, as mentioned on item _1.2. Analysis configuration_**

![Einstein-Stokes](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Einstein-Stokes.png "Einstein-Stokes")