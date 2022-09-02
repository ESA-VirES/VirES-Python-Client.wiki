## How to improve display of available data in docs?

- What about ways to automatically generate a reasonable view of the data at https://github.com/ESA-VirES/VirES-Python-Client/blob/staging/src/viresclient/_data/config_aeolus.json ?
- Tools like https://jsononline.net/json-viewer can make a tree view of the data
- I tried to use https://github.com/useblocks/sphinx-data-viewer but it gave an error with the Aeolus json  
  in `pyproject.toml, [project.optional-dependencies], docs`: add `"sphinx-data-viewer == 0.1.2",`  
  in `conf.py, extensions`: add `"sphinx_data_viewer",`  
  in `available_parameters_aeolus.rst`:  
  ```
  .. data-viewer::
    :file: ../src/viresclient/_data/config_aeolus.json
  ```