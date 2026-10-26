Configuration reviewed, reports loaded to app. It is time to make some math.
Under the 'Tools' menu, the 'Start analysis' sub-menu starts analysis. This sub-menu is disabled at startup and only becomes enabled if the previous step occurs with no errors.

Disabled menu:

![start_analysis-disabled](https://raw.githubusercontent.com/lassisg/mpthub/main/docs/assets/Start_analysis-disabled.png "Start analysis (disabled)")

Enabled menu:

![start_analysis-enabled](https://raw.githubusercontent.com/lassisg/mpthub/main//docs/assets/Start_analysis-enabled.png "Start analysis (enabled)")

As the 'Start analysis' sub-menu, both 'Remove selected' and 'Clear summary' sub-menus are also enabled/disabled, according to data imported.

The app must process the data from those files and perform a series of calculations, described below:

- Keep only those trajectories longer than the minimum frame number defined by the filter configuration.
- Compute MSD (mean squared displacement) for the group of results (near 100 trajectories)
- Compute <em>D<sub>eff</sub></em> (effective diffusivity) for the group of results (near 100 trajectories)
- Compute the slope (<em>&alpha;</em>) for each trajectory

When the analysis process is complete, the status bar will show a message to inform the user.

![analysis_complete](https://raw.githubusercontent.com/lassisg/mpthub/main//docs/assets/Analysis_complete.png "Analysis complete")