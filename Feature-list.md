This page is a list of possible features to be discussed, most likely the ones of broader scope. Where I consider them to be desired and specific features, I will move them to the issue tracker.

***

# Upcoming features

### Currently agreed to be implemented on the server by ESA/DISC (i.e. upcoming possibilities for the client)
- VIR-080: Handling user-provided CDF/CSV (upload and manipulation of it, enabling filtering with it etc.)
- VIR-120: Polar Cap Products (PCP)
- VIR-140: Customised models: Limiting range of Gauss coefficients used; grouping of models (e.g. MCO+MLI+MMA) for direct residual calculation
- VIR-150: Arithmetic combination (+, -) of models
- VIR-180: AMPS project
- VIR-190: AEBS project
- VIR-200: IPIR project
- VIR-240: Source lineage, i.e. traceability of input files, see https://github.com/ESA-VirES/VirES-Python-Client/issues/17 and https://github.com/ESA-VirES/VirES-Python-Client/issues/3

### Misc. features that are in discussion/progress
- Replacing authentication procedure; will provide a single sign-in for VirES

### Minor features to add
- Model validity windows (https://github.com/ESA-VirES/WebClient-Framework/blob/staging/app/templates/wps_getModelInfo.hbs)

***

# Other desirable features

### Investigate adding viresclient as a data source for pysat
See https://pysat.readthedocs.io/en/latest/new_instrument.html#

For this it might be better to do it without needing a user account - some features of viresclient, i.e. only downloading, could be made available without requiring a user account?

### Addition of ACC and GOCE data
- Need to look at the data structures
- It may be more appropriate that the GOCE data is on a separate VirES server, or only the "Swarm-compatible" data is served by VirES for Swarm

### Other useful variables / data
- LTAN - local time of ascending node
- Data in a choice of different coordinate systems: Geocentric (default), geodetic, SM, GSM ...
- ...

### Generate automatic reports / quicklooks
Built-in routines, like `SwarmRequest.quicklook(product="AMPS", day=dt.date(2015,1,1))` that generate a quicklook figure. Or `SwarmRequest.report(product="AMPS")` that takes some time to run and gives something more detailed.
- Related to requirements to visualise AEBS, IPIR, AOB, AMPS etc...
- See example notebooks for prototypes of these
- Could be used to feed a web service
- Related to the "model explorer" concept
- Could be used as part of validation reports

### Built-in defaults for "cleaning"
e.g. filtering by data quality flags, removing spikes, screening of particular problematic days. See cleaning in pysat: https://pysat.readthedocs.io/en/latest/new_instrument.html?#optional-routines

### Flexible filtering
For field modelling, we need to be able to select data according to rules like:
- "Kp<3 for selected time, and for the previous 3-hour window"
- "|d/dt(RC)| < 3nT"
- "Em < 0.8 mV/m, averaged over the past two hours from the 1-minute data"  (Em is a function of solar wind parameters)
- Filtering by the size of the residual to a core field model (i.e. removing spikes)

### Further detail on variables
A brief description of each variable is given in CDF files generated, but it would be good to include more details and point to a reference where suitable. (this should be done on the server)

### Fetching model parameters and other model analysis
- Fetch the Gauss coefficients of models
- Plotting power spectra etc., may be more suitable in a separate package, i.e. the geomagnetic field modelling package, with an appropriate interface between the two

### Demonstrate usage via CLI
It should be possible to demo this using a bash script that saves a CDF (or other) file. Users can then modify this to get the data they need then run it as part of a pipeline where some other software loads the CDF (or other) file. I've never tried it.

### Move to netCDF-CF data?
I think it may be better to move to netCDF-CF (http://cfconventions.org/) formatted data, which would be built on the server as the output format. This would give easier and more unified access to metadata, and match with other missions (e.g. Aeolus). It would mean that xarray.Dataset can be used directly by the client to load and write data in a consistent way. This gives performance benefits when working with large datasets (the client translation from CDF to xarray.Dataset is slow) and would enable direct usage of dask to do more heavy work with datasets. A specification for this would need to be written.
See: https://github.com/ESA-VirES/VirES-Python-Client/issues/3

### Do more with xarray
See:
- https://github.com/ESA-VirES/VirES-Python-Client/issues/3
- https://www.unidata.ucar.edu/software/thredds/current/netcdf-java/CDM/
- https://cate.readthedocs.io/en/latest/architecture.html#raster-data