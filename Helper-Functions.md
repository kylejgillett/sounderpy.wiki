
# SounderPy Helper Functions 
### Several helper functions are included within SounderPy that a user may find useful when working with sounding data


## FINDING LAT-LON PAIRS

  - #### `metar_latlon(metar_site)`
      Get a lat/lon pair for a METAR site
    - ##### PARAMETERS
            name        dtype    required   example   explanation 
            metar_site  str      yes        'KMBS'    4 digit METAR site id
    - ##### RETURNS
            latlon:     list     lat lon pair for requested METAR site in a list
    - ##### EXAMPLES
            latlon = spy.metar_latlon('KMBS')
        *note: you can use this lat/lon pair list when calling get_model_data()!*
     
-----

   - #### `raob_latlon(raob_site)`
      Get a lat/lon pair for a RAOB site
      - ##### PARAMETERS
              name        dtype    required   example   explanation 
              raob_site  str      yes        'DTX'     3-4 digit RAOB site id
      - ##### RETURNS
              latlon:     list     lat lon pair for requested RAOB site in a list
      - ##### EXAMPLES
              latlon = spy.raob_latlon('OUN')
          *note: you can use this lat/lon pair list when calling get_model_data()!*

-----

   - #### `bufkit_latlon(bufkit_site)`
      Get a lat/lon pair for a bufkit site
      - ##### PARAMETERS
              name        dtype    required   example   explanation 
              bufkit_site  str     yes        'KMOP'     3-4 digit BUFKIT site id
      - ##### RETURNS
              latlon:     list     lat lon pair for the requested BUFKIT site in a list
      - ##### EXAMPLES
              latlon = spy.bufkit_latlon('KMOP')
          *note: you can use this lat/lon pair list when calling get_model_data()!*

-----

   - #### `igra_latlon(igra_site)`
      Get a lat/lon pair for a IGRAv2 site
      - ##### PARAMETERS
              name       dtype    required   example          explanation 
              igra_site  str      yes       'GMM00010393'     11 digit IGRAv2 site id
      - ##### RETURNS
              latlon:     list     lat lon pair for requested IGRA site in a list
      - ##### EXAMPLES
              latlon = spy.igra_latlon('GMM00010393')
          *note: you can use this lat/lon pair list when calling get_model_data()!*

------
      
   - #### `buoy_latlon(buoy_site)`
      Get a lat/lon pair for a Buoy site
      - ##### PARAMETERS
              name       dtype    required   example         explanation 
              buoy_site  str      yes       '42080'          5 digit buoy site id
      - ##### RETURNS
              latlon:     list     lat lon pair for requested buoy site in a list
      - ##### EXAMPLES
              latlon = spy.buoy_latlon('41001')
          *note: you can use this lat/lon pair list when calling get_model_data()!*
   
-----

  
## SOUNDING DATA TO A FILE
   - #### `to_cm1(clean_data, filename=None)`
      Create a CM1 input_sounding file or sounding data
     - ##### PARAMETERS
              name           dtype      required      explanation 
              clean_data:    dict,      yes,          dict of clean sounding data
              filename:      str        no
     - ##### RETURNS
              name           dtype      explanation 
              'file_name'    file,      file of sounding data in a CM1 input_sounding format 
              
              *Derived from Kelton Halbert / Leigh Orf via github: https://github.com/leighorf/LOFS-read/blob/master/bin/sndmod*

-----

   - #### `to_csv(clean_data, filename=None)`
      Create a CSV file of sounding data
     - ##### PARAMETERS
              name           dtype      required      explanation 
              clean_data:    dict,      yes,          dict of clean sounding data
              filename:      str        no
     - ##### RETURNS
              name           dtype      explanation 
              'file_name'    file,      CSV file of sounding data 
  

## OTHER HELPER FUNCTIONS   


   - #### `interp_data(variable, heights, step=100)`
      Interpolate vertical data 
     - ##### PARAMETERS
              name        dtype    required   explanation 
              variable:   array    yes        the data to be interpolated. Must be same length as height array
              heights:    array    yes        heights corresponding to the vertical profile used to interpolate
              step:       int      no         resolution of interpolation. Default is 100 (recommended value is 100)
          
      - ##### RETURNS
              varinterp:  array,  array of interpolated data 
      - ##### EXAMPLES
              interp_temp = spy.interp_data(temp, heights, step=100)

-----

   - #### `find_nearest(array, value)`
      Find the index of the nearest value of an array
      - ##### PARAMETERS
              name         dtype                        required    explanation 
              array        array of ints or floats      yes         the array of data search through to 'find the nearest'
              value        int or float (same as array) yes         the value used to compare against the array of data
          
      - ##### RETURNS
              nearest_idx:  int,  index of the data array that corresponds with the nearest value to the given value.  
      - ##### EXAMPLES
              z_equals_500m = spy.interp_data(z, 500)
  