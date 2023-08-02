# Making Quick Plots of SunderPy Data:
#### SounderPy is not currently a tool for plotting, as it's main focus is getting and parsing data. However, for ease of the user, SounderPy does include a quick plotting option to visualize the data. This plotting utility uses MetPy functionality.

- #### `metpy_sounding(clean_data, method='show', filename=None)`
  - this function inputs cleaned profile data through a slightly modified MetPy sounding plot script. As mentioned above, SounderPy is a tool for accessing and processing sounding data, and as such this is only a very simple built-in plotting tool
  - ##### PARAMETERS
          name         dtype    required   example      explanation 
          clean_data:  dict,      yes,    clean_data    a dict of cleaned profile data acquired from the above functions. 
          method:      str,     no,        'show'       what to do with the plot: `'show'` inline, or `'save'` to a file, default = 'show'
          filename     str,     no,        '061614_data' filename desired if method == `'save'`
  - ##### RETURNS
          img: MetPy Sounding Plot
  - ##### EXAMPLES
          spy.metpy_sounding(clean_data)
-----
- #### `metpy_hodograph(clean_data, method='show', filename=None)`
  - this function inputs cleaned profile data through a slightly modified MetPy hodograph plot script. As mentioned above, SounderPy is a tool for accessing and processing sounding data, and as such this is only a very simple built-in plotting tool
  - ##### PARAMETERS
          name         dtype    required   example      explanation 
          clean_data:  dict,    yes,       clean_data   a dict of cleaned profile data acquired from the above functions. 
          method:      str,     no,        'show'       what to do with the plot: `'show'` inline, or `'save'` to a file, default = 'show'
          filename     str,     no,        '061614_data' filename desired if method == `'save'`
  - ##### RETURNS
          img: MetPy Hodograph Plot
  - ##### EXAMPLES
          spy.metpy_hodograph(clean_data)

------
### EXAMPLE HODOGRAPH: 

![example-hodo_RAP_06162014-20z](https://github.com/kylejgillett/sounderpy/assets/100786530/a6196e0d-14db-4231-aa11-8a127f18fd84)


### EXAMPLE SOUNDING: 
![example-sounding_RAP_06162014-20z](https://github.com/kylejgillett/sounderpy/assets/100786530/84fee9e2-3204-4002-b62e-c84ac9e3f504)