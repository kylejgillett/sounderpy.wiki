
# SounderPy Helper Functions 
### Several helper functions are included within SounderPy that a user may find useful when working with sounding data


## FINDING LAT-LON PAIRS

  - #### `get_latlon(station_type, station_id)`
      Get a lat/lon pair for a given station 

    - ##### PARAMETERS
            name           dtype    required   example   explanation 
            station_type   str      yes        'metar'   the station 'type' that corresponds with the given station ID
            station_id     str      yes        'KMBS'    the station ID for the given station type.
    - ##### RETURNS
            name       dtype   example             explanation 
            latlon:    list    [42.32, -82.12]     lat lon pair for requested station type and station ID in a list
    - ##### EXAMPLES
            latlon = spy.get_latlon('metar', 'KMBS')
            latlon = spy.get_latlon('bufkit', 'KLAN')
            latlon = spy.get_latlon('raob', 'DTX') 
            latlon = spy.get_latlon('buoy', '45210')
        *note: you can use this lat/lon pair list when calling get_model_data()!*


-----

  
## SOUNDING DATA TO A FILE

   - #### `to_file(file_type, clean_data, filename=None)`
      Create an output file of sounding data from SounderPy. (CSV, CM1, SHARPPY)

     - ##### PARAMETERS
              name           dtype      required      explanation 
              file_type:     str        yes           a str representing the file type ('csv', 'cm1', 'sharppy')
              clean_data:    dict       yes           dict of clean sounding data
              filename:      str        no
     - ##### RETURNS
              name           dtype      explanation 
              'file_name'    file,      output file of sounding data
     - ##### EXAMPLES
            spy.to_file('csv', clean_data)
            spy.to_file('cm1', clean_data)
            spy.to_file('sharppy', clean_data)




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
  