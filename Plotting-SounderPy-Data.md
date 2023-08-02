# Making Quick Plots of SunderPy Data:
#### SounderPy is not currently a tool for plotting, as it's main focus is getting and parsing data. However, for ease of the user, SounderPy does include a quick plotting option to visualize the data. This plotting utility uses MetPy functionality.

- #### `metpy_sounding(clean_data)`
  - this function inputs cleaned profile data through a slightly modified MetPy sounding plot script. As mentioned above, sounderPy is a tool for accessing and processing sounding data and as such this is only a very simple built-in plotting tool
  - ##### PARAMETERS
          name         dtype    required   example      explanation 
          clean_data:  dict,      yes,    clean_data    a dict of cleaned profile data acquired from the above functions. 
  - ##### RETURNS
          img: MetPy Sounding Plot
  - ##### EXAMPLES
          spy.metpy_sounding(clean_sounding)
