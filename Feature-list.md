This page is a list of possible features to be discussed, most likely the ones of broader scope. Where I consider them to be desired and specific features, I will move them to the issue tracker.

### Generate automatic reports / quicklooks
Built-in routines, like `SwarmRequest.quicklook(product="AMPS", day=dt.date(2015,1,1))` that generate a quicklook figure. Or `SwarmRequest.report(product="AMPS")` that takes some time to run and gives something more detailed.
- Related to requirements to visualise AEBS, IPIR, AOB, AMPS etc...
- Could be used to feed a web service
- Related to the "model explorer" concept
- Could be used as part of validation reports

### Built-in defaults for "cleaning"
e.g. filtering by data quality flags, removing spikes. See cleaning in pysat: https://pysat.readthedocs.io/en/latest/new_instrument.html?#optional-routines

### Move to netCDF-CF data?
I think it may be better to move to netCDF-CF formatted data, which would be built on the server as the output format. This would give easier and more unified access to metadata, and match with other missions (e.g. Aeolus). It would mean that xarray.Dataset can be used directly by the client to load and write data in a consistent way. This gives performance benefits when working with large datasets (the client translation from CDF to xarray.Dataset is slow) and would enable direct usage of dask to do more heavy work with datasets. A specification for this would need to be written.
See: https://github.com/ESA-VirES/VirES-Python-Client/issues/3

### Do more with xarray
See:
- https://github.com/ESA-VirES/VirES-Python-Client/issues/3
- https://www.unidata.ucar.edu/software/thredds/current/netcdf-java/CDM/
- https://cate.readthedocs.io/en/latest/architecture.html#raster-data