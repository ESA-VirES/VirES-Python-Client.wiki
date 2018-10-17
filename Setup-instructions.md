### Instructions to set up a Python environment with viresclient
These should be re-written in more detail some time.

- If you already have an environment you want to use (with Python>=3.5) then just `pip install viresclient` - although it may be better to install dependencies first using conda if you are using conda (except cdflib which is not yet available on conda) - I am not sure. 
- Starting from scratch: set up a conda environment with appropriate packages. [conda](https://conda.io/docs/user-guide/overview.html) is the recommended way to manage python installations, isolating environments from each other and providing easy installation of software.
  - To create an environment called "py37" in the location "custom_location" (you can rename these to whatever you like), with some recommended packages:
    - `conda create --prefix custom_location/py37 python=3.7 scipy matplotlib ipython ipykernel cython tqdm Jinja2 pandas xarray pytables netCDF4 cartopy`
    - And then activate this environment with `source activate custom_location/py37`, then `pip install viresclient`
  - See https://conda.io/docs/user-guide/tasks/manage-environments.html
- To register this kernel, "py37", in Jupyter:
  - Open a notebook and run `!jupyter kernelspec list` to see what kernels are already linked
  - If you have an old environment you wish to remove:`!jupyter kernelspec remove test -f` to remove an environment called "test"
  - `!custom_location/py37/bin/python -m ipykernel install --user --name py37 --display-name "py37"` to register the new kernel
  - See https://ipython.readthedocs.io/en/stable/install/kernel_install.html#kernels-for-different-environments
- To add to the environment in the future:
  - `source activate custom_location/py37` then use `conda` or `pip`
- See: https://github.com/ESA-VirES/VirES-Python-Client/issues/12 regarding putting viresclient on conda

### Instructions to set up for development
...