### simms
The simms image is for creating simulated measurement sets. This image is based on the [simms](https://github.com/radio-astro/simms)

- **msnane** : Name of simulated MS to be created  
- **telescope** : Name of telescope to be simulated. The following telescopes are provided by the package (you will to provide antenna tables for others):  
 - meerkat : MeerKAT  
 - kat-7   : KAT 7
 - wsrt    : Westerbork Synthesis Telescope
 - vla-<config> : K. G. Jansky Very Large Array, with configuration. Example, "vla-d" for VLA D configuration
 - ska1mid197   : SKA1MID Telescope with 197 dishes. "ska1mid254" is the 254 antenna version
- **antennas**: Telescope antenna coordinates. These can be a CASA table or an ASCII file, go [here](https://github.com/radio-astro/simms/blob/master/README.rst) for more information. This only needs to be specified if you not using one of the provided telescopes.
- **synthesis** : Synthesis time in hours  
- **dtime** : Integration time
- **freq0** : Starting frequency for MS (the middle of the first channel). This can be a string like "1.4GHz", or a float 1.4e9, assumed to be Hertz.  
- **dfreq** : Channel width.  
- **nchan** : Number of frequency channels
- **direction** : Phase tracking centre of simulated observation. This should be a string in the form, "EPOCH,RA,DEC", e.g., "J2000,0deg,-30deg"

All other [simms parameters](https://github.com/radio-astro/simms/blob/master/simms/config.json) can also be used.

### simulator
This image uses MeqTrees to simulate visibilities from a parameterized (point sources and Gaussians). 
- **msname**: MS name  
- **skymodel**: Sky model from which to simulate the visibilites  
- **addnoise**: Add thermal noise to simulated visibilities (Boolean, False by default)
- **sefd**: SEFD value from which to determine the thermal noise
- **recenter**: Recenter sky model to phase centre of MS (Boolean, False by default)
- **Gjones** : Add direction independent corruptions to data (Boolean, False by default)
- **Ejones**: Specify a primary beam (FITS files) following the MeqTrees convention
- **beam_l_axis**: Primary beam *l-axis*
- **beam_m_axis**: Primary beam *m-axis*


### Calibrator
This image uses MeqTrees to calibrate data
- **msname**:  MS name  
- **skymodel**: Calibration sky model
- **column**: Column in MS to calibrate  
- **Gjones**: Set to true to perform a direction independent (DI) calibration 
- **Gjones_solution_intervals**: DI calibration solution intervals in time and frequency. For example, to get a unique solution for every time bin and every frequency channel one would set this to `1,1`.
- **Ejones** : Primary beam model (FITS format)
- **beam_l_axis**: Primary beam *l-axis*
- **beam_m_axis**: Primary beam *m-axis*
- **DDjones**: Set true to perform a direction dependent calibration. This will be applied to appropriately tagged sources in the sky model.
- **DDjones_solution_intervals**: DD calibration solution intervals
- **DDjones_smoothing_intervals**: DD calibration smoothing intervals


### Imaging 
There are various imaging tools available through stimela; casa (the casa clean task), wsclean, and lwimager.

- **msname**: MS name
- **column**: MS column to image
- **npix**:  Size of output image in pixels
- **cellsize**: Pixel size
- **weight**: $uv$-weighting scheme to use
- **robust**: Robust parameter if Briggs using Briggs weighting
- **stokes** : Polarization

All of these parameters will be mapped to the appropriate imager specific options. Imaging options not listed above must specified using the parameters known by the imaging tool that user is using. For example, use **nwlayers** to specify the number of $w$-layers when using the wsclean imager.



 