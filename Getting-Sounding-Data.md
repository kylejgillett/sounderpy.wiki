# Tools included in sounderpy that get you data!
### SounderPy is currently capable of accessing and processing data from:

- ECMWF CDS ERA5 reanalysis [1940-present] *note: you must set up an account through the CDS to unlock ERA5 data. (see: https://cds.climate.copernicus.eu/api-how-to)
- UNIDATA THREDDS TDS RAP reanalysis [2005-present]
- UNIDATA THREDDS TDS RUC reanalysis [2005-2020]
- The University of Wyoming RAOB archive [1973-present, depending on station]
- Iowa State University's RAOB archive [1945-present, depending on station]
- The IGRAv2 Observed profile archive [1905-present, depending on station]
- Iowa State University's BUFKIT archive [2011-present, depending on station & model]
- UNIDATA THREDDS TDS RAP-most-recent-analysis [now, most recent analysis only]

-----

## MODEL DATA | RAP, RUC AND ERA5 REANALYSIS + RAP MOST RECENT ANALYSIS 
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
          raw_data = spy.get_model_data('rap-ruc', [42.3, -97.3], '2014', '06', '16', '18')
          raw_data = spy.get_model_data('era5', [42.3, -97.3], '2014', '06', '16', '18')
          raw_data = spy.get_model_data('rap-now', [42.3, -97.3])
    *note: method 'rap-ruc' will try for RAP data first, if the data is not available, then  it will try for RUC data*

    *note: method 'rap-now' does not require the date kwargs, so they can be set to any date*

------
## OBSERVED DATA | RAOB & IGRAv2
- #### `get_obs_data(station, year, month, day, hour)`
  - function used to access *and* parse RAOB & IGRAv2 profile data
  - this function will search both UW & ISU or the IGRAv2 archives for desired station and date
  - ##### PARAMETERS
          name      dtype  required  example         explanation 
          station:   str,    yes,    'OAX'           3 digit RAOB station identifier, or 11 digit IGRAv2 site ID
          year:      str,    yes,    '2014'          4 digit year (UTC)
          month:     str,    yes,    '06'            2 digit month (UTC)
          day:       str,    yes,    '16'            2 digit day (UTC)
          hour:      str,    yes,    '18'            2 digit hour (UTC)
  - ##### RETURNS
          clean_data: a dict of cleaned profile data ready to use for plotting
  - ##### EXAMPLES
          clean_data = spy.get_obs_data('OAX', '2014', '06', '16', '18')
          clean_data = spy.get_obs_data('GMM00010393', '2014', '06', '16', '00')

    *note: this function will first compare the user's station kwarg to a list of site ID's to determine what dataset (RAOB or IGRAv2) to try first*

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

-----

## BUFKIT DATA | GFS, NAM, NAMNEST, RAP, HRRR, SREF & HIRESW
- #### `get_bufkit_data(model, station, fcst_hour, run_year=None, run_month=None, run_day=None, run_hour=None)`
  - function used to access vertical profile data from the massive IEM BUFKIT archive

  - A full list of valid BUFKIT sites can be found [here](https://raw.githubusercontent.com/kylejgillett/sounderpy/main/txt_files/BUFKIT-STATIONS.txt)

  ## AVAILABLE MODEL DATA
  - #### MOST RECENT MODEL RUNS: 
       - GFS, NAM, NAMNEST, RAP, HRRR, SREF & HIRESW
  - #### ARCHIVE MODEL RUNS: 
       - GFS, NAM, NAMNEST, RAP, HRRR

  - ##### PARAMETERS
          name      dtype  required  example         explanation 
          model:     str,    yes,    'rap'           model data source: 'gfs', 'nam', 'nam4km', 'rap', 'hrrr', 'hiresw', 'sref'.
          station:   str,    yes,    'KMOP'          Valid BUFKIT site ID
          fcst_hour  int,    yes,    6               Valid forecast hour. Ex: 12z HRRR @ fcst_hour of 6 = 18z
          run_year:  str,    no,     '2014'          4 digit year (UTC)
          run_month: str,    no,     '06'            2 digit month (UTC)
          run_day:   str,    no,     '16'            2 digit day (UTC)
          run_hour:  str,    no,     '20'            2 digit hour (UTC)

  - ##### RETURNS
          clean_data: a dict of cleaned profile data ready to use for plotting

  - ##### EXAMPLES
      To access past model runs:

          clean_data = spy.get_bufkit_data('rap', 'KMOP', 6, '2014', '06', '16', '18')

      To access the most recent run:

          clean_data = spy.get_bufkit_data('hrrr', 'KMBS', 3)
   
