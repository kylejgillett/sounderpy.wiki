# Making Quick Plots of SounderPy Data:

- ### `metpy_sounding(clean_data, method='show', filename=None)`
  - this function inputs cleaned profile data through a simple sounding that uses MetPy skew-t and hodograph functionality.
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
- ### `metpy_hodograph(clean_data, method='show', filename=None)`
  - this function inputs cleaned profile data through a simple hodograph that uses MetPy hodograph functionality.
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

<img src="https://raw.githubusercontent.com/kylejgillett/sounderpy/main/images/sounderpy_v2-0-6_example-hodograph.png" width="600">


### EXAMPLE SOUNDING: 
<img src="https://raw.githubusercontent.com/kylejgillett/sounderpy/main/images/sounderpy_v2-0-6_example-sounding.png" width="600">