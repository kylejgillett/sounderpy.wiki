# Tools included in sounderpy that get you data!


- #### `get_model_data(method, latlons, year, month, day, hour, domain='point')`
  - function used to access model profile data from the ERA5, RAP or RUC
  - ##### PARAMETERS
          name      dtype  required  example         explanation 
          method:    str,    yes,    'rap'           model data source: 'rap-ruc', 'era5' 
          latlon:    list,   yes,    [42.3, -97.3]   ordered list of lat, lon points 
          year:      str,    yes,    '2014'          4 digit year (UTC)
          month:     str,    yes,    '06'            2 digit month (UTC)
          day:       str,    yes,    '16'            2 digit day (UTC)
          hour:      str,    yes,    '20'            2 digit hour (UTC)
          domain:    str,    no,     'point'         default='point', single lat/lon 'point' or 'map' for lat/lon box *under dev*
  - ##### RETURNS
          raw_data: for ERA5, an xarray.Dataset of ERA5 reanalysis data or
          raw_data: for RAP/RUC, a netCDF4._netCDF4.Dataset of RAP/RUC reanalysis data
  - ##### EXAMPLES
          raw_data = spy.get_model_data('rap', [42.3, -97.3], '2014', '06', '16', '18')
          raw_data = spy.get_model_data('era5', [42.3, -97.3], '2014', '06', '16', '18')
    *note: method 'rap-ruc' will try for RAP data first, if the data is not available, then  it will try for RUC data*
--------
- #### `get_obs_data(station, year, month, day, hour)`
  - function used to access *and* parse RAOB profile data
  - this function will search both UW & ISU for desired station and date
  - ##### PARAMETERS
          name      dtype  required  example         explanation 
          station:   str,    yes,    'OAX'           3 digit RAOB station identifier
          year:      str,    yes,    '2014'          4 digit year (UTC)
          month:     str,    yes,    '06'            2 digit month (UTC)
          day:       str,    yes,    '16'            2 digit day (UTC)
          hour:      str,    yes,    '18'            2 digit hour (UTC)
  - ##### RETURNS
          clean_data: a dict of cleaned profile data ready to use for plotting
  - ##### EXAMPLES
          clean_data = spy.get_obs_data('OAX', '2014', '06', '16', '18')

    *note: this function will first attempt to get data from the UW archive, if it is not available from UW then it will search the ISU IEM archive*

--------

- #### `parse_data(raw_data)`
  - function used to parse and clean up raw model data *NOTE: only needed for *model data*
  - ##### PARAMETERS
          name       dtype    required   example      explanation 
          raw_data: dataset,    yes,    raw_data      raw_data is produced by get_model_data()
  - ##### RETURNS
          clean_data: a dict of cleaned profile data ready to use for plotting
  - ##### EXAMPLES
          clean_data = spy.parse_data(raw_data)
