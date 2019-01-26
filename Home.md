_Written by Ashley Smith_

***

The aim of this wiki is to collate information on development of VirES, focussing on viresclient, and to provide guidance on contribution. This is the dev counterpart to the user-focused documentation on [readthedocs](https://viresclient.readthedocs.io).

VirES comprises three main components: the server; the web client; the python client. There is overlap between these, so discussion of development on viresclient will also involve the other components. Much of the work to be done is in response to formal requirements to EOX from ESA/DISC, so this will be carried out by EOX and will be identified as such. Other work is suitable for the wider community to provide - if there is a missing feature which you would like, please raise it on the GitHub issue tracker or otherwise get in touch. We can then discuss how to proceed with implementing it.

The [SunPy](https://github.com/sunpy) project is a good example of how to manage this project as it grows and I will continue to investigate management processes we could adopt.

Follow progress within HelioPython (http://heliopython.org/meetings/), in particular about the possibility of viresclient as a data source for https://github.com/heliophysicsPy/helio_downloader and recommendation of using pycdf (https://github.com/spacepy/spacepy)

See Python paper "Snakes on a Spaceship" (https://doi.org/10.1029/2018JA025877)

### Vision of viresclient
> I would like viresclient itself to not be specific to individual missions and research domains, i.e. that it supports any VirES server - which today means "VirES for Swarm" and "VirES for Aeolus" (not yet implemented). This means that additional features should be kept minimal, focusing on generic data access and simple plots to inspect the data. Dependencies should be kept minimal so as to limit the complexity and promote maintainability. Other packages will be built on top of viresclient to provide domain-specific functionality, so it is important to keep viresclient simple and reliable. I expect that viresclient will frequently be used within Jupyter notebooks, but also within processing chains and Python-based web services, so this should be kept in mind when designing interfaces.

### Aims
- Users shouldn't need to know about file formats & original data/model organisation/implementation
- Provide access to data structures which support analysis immediately (i.e. pandas etc.)
- Make it easy to share analyses with others (i.e. share reproducible notebooks)
- Flexible to easily work together with other libraries
- Save researchers' time!

See also: [blog post](https://eox.at/2018/10/building-a-python-interface-to-vires/), [Swarm DQW presentation](https://github.com/smithara/viresclient_examples/blob/master/viresclient_SwarmDQW8.pdf)

#### viresclient dependencies
- Jinja2: renders XML templates that form WPS requests
- tqdm: for progress bars
- [cdflib](https://github.com/MAVENSDC/cdflib): pure python access to CDF files
- pandas, xarray, tables

***

### Wider usage of viresclient
To demonstrate usage of viresclient and to help spread ideas and code recipes within the research community, I have set up a [repository](https://github.com/smithara/viresclient_examples) of Jupyter notebooks to act as a kind of cookbook. I hope people will submit modifications and additions, or maintain their own repositories which I will gladly link to from the documentation. This should also serve to prototype and identify new features that could be added to VirES (in the client, the server, or web client).

There are many possibilities for applications that can be built using viresclient to provide easy data access. To start with:
- a geomagnetic field modelling library
  - typical data filtering routines
  - multiple options for SHA
  - tools to analyse field models, e.g. power spectra plots etc.
  - [eoxmagmod](https://github.com/ESA-VirES/MagneticModel), [SHTOOLS](https://shtools.oca.eu/shtools/), [ChaosMagPy](https://github.com/ancklo/ChaosMagPy) are good places to start
    - it would be useful to refactor eoxmagmod to make it easily installable, and to document it
- FAC calculation

These packages would be separate from but affiliated with viresclient: they depend on viresclient, but can also use other tools.

***

### Related projects
- [ChaosMagPy](https://github.com/ancklo/ChaosMagPy): Forward code to evaluate the CHAOS model
- [pyAMPS](https://github.com/klaundal/pyAMPS): Forward code for the Average Magnetic field and Polar current System model
- [swarmtoolkit](https://github.com/miktoki/swarmtoolkit)
- [pysat](https://github.com/rstoneback/pysat): access to and processing of data from many space science instruments
  - It would be good to look into adding viresclient as a data source for pysat
- [MagPySV](https://github.com/gracecox/MagPySV): access to and processing of geomagnetic ground observatory data ([data access via BGS](https://github.com/willjbrown88/geomag_wdc_web_app_interface))
- [GeomagPy](https://github.com/geomagpy/magpy): tools for processing ground observatory data
- [SHTOOLS](https://shtools.oca.eu/shtools/)
- [SpacePy](https://github.com/spacepy)
- [AstroPy](https://github.com/astropy) (look into astropy.units)
- [SunPy](https://github.com/sunpy)
- HelioPy (https://github.com/heliopython) (https://github.com/heliophysicsPy)
- [apexpy](https://github.com/aburrell/apexpy), [aacgmv2](https://github.com/aburrell/aacgmv2), [ocbpy](https://github.com/aburrell/ocbpy)

***

- [pangeo](http://pangeo.io/)
  - examples using zarr, xarray, dask etc: https://github.com/pangeo-data/pangeo-example-notebooks
  - Use their special binder at https://binder.pangeo.io/
    - Read about it: https://medium.com/pangeo/pangeo-meets-binder-2ea923feb34f
    - Add config to viresclient_examples repo: https://pangeo-binder.readthedocs.io/en/latest/
  - Start using zarr http://xarray.pydata.org/en/stable/io.html#zarr
  - geomagnetic field utilities (geomagfu ?) as an affiliated package?
    - http://pangeo.io/packages.html#guidelines-for-new-packages