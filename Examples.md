# EXAMPLE USE

## 1. Loading SounderPy:

- #### In your Python environment: 
    ```
    pip install sounderpy
    ```
- #### and then in your Python script:
    ```
    import sounderpy as spy
    ```
-----

## 2. Getting Model Data:
### This is where SounderPy makes its mark: getting sounding data easily. 
- #### Let's get some RAP reanalysis data: 
   
    We only need a few user-defined variables here, the first will be some dates! Add a year, month, day, and hour (in UTC time) as a string. Let's look at Pilger, 2014.
    
    ```.py
    year   = '2014'
    month  = '06'
    day    = '16'
    hour   = '18'
    ```
    The next thing we need is location, which needs to be a list of a single lat, lon point:
    
    ```.py
    latlon = [41.32, -96.37]
    ```

    Now we can use the get_model_data() function, which takes these keyword arguments:
    + method: the model you want to access. Available models are: 'rap-ruc', 'era5' or 'ncep'
    + latlon: the lat/lon point list we made above
    + the year, month, day, and hour we defined above. 
    

    ```.py
    raw_data = spy.get_model_data(method='rap-ruc', latlon=latlon, year=year, month=month, day=day, hour=hour)
    ```

### Cleaning up the data for use
#### Above we loaded the *raw dataset*, now we need to get it cleaned up and ready for use: 
- #### Cleaning reanalysis data is easy! 
    Above we created the `raw_data` variable which contains raw and tough-to-use model reanalysis data. Now we can use the `parse_data()` function to "clean it up". This function takes one argument, which is `raw_data`!

    *NOTE: This is only needed for **model reanalysis data**, observed data, BUFKIT data, & ACARS data will come "clean".*

    ```.py
    clean_data = spy.parse_data(raw_data)
    ```

    if you want to use a one-liner for both functions, use this: 
    ```
    clean_data = spy.parse_data(spy.get_model_data('rap-ruc', spy.raob_latlon('OAX'), '2014', '06', '16', '18'))
    ```
-----

## 3. Getting Observed Data:
- #### Let's get some RAOB data: 

    We only need a few user-defined variables here, the first will be some dates! Add a year, month, day, and hour (in UTC time) as strings. Let's look at Pilger, 2014.
    
    ```.py
    year   = '2014'
    month  = '06'
    day    = '16'
    hour   = '18'
    ```
    The next thing we need is location, which for observed data, must be the station id for a RAOB site or IGRA site.
    
    ```.py
    station = 'OAX'
    ```

    Now we can use the get_obs_data() function, which takes these keyword arguments:
    + station: the observed-station (RAOB or IGRAv2) site ID
    + the year, month, day, and hour we defined above. 
    
    *Note that observed data already comes 'cleaned'!*
    ```.py
    clean_data = spy.get_obs_data(station=station, year=year, month=month, day=day, hour=hour)
    ```

-----

## 3. Getting BUFKIT Model Forecast Data:
- #### Let's get some BUFKIT data: 

    The BUFKIT program allows us to easily and incredibly quickly access model forecast data. Let's walk through the kwargs that will get us model-forecast data for the Pilger event in 2014. 
    
    ```.py
    run_year   = '2014'
    run_month  = '06'
    run_day    = '16'
    run_hour   = '18'
    fcst_hr    = 9
    ```
    The next thing we need is location. To get BUFKIT data, we must use specific BUFKIT site locations. We will use the BUFKIT site 'KBVN' which is Albion, NE.
    
    ```.py
    site_id = 'KBVN'
    ```

    Finally, lets pick the model we want to access. For this example, let's try the HRRR.

    ```.py
    model = 'HRRR'
    ```

    Now we can use the get_bufkit_data() function, which takes these keyword arguments:
    + model: the model we want to access
    + site_id: the BUFKIT site ID
    + fcst_hr: model forecast hour  
    + the run_year, run_month, run_day, and run_hour we defined above. 
    
    *Note that BUFKIT data already comes 'cleaned'!*
    ```.py
    clean_data = spy.get_bufkit_data(model=model, site_id=site_id, fcst_hr=fcst_hr, run_year=run_year, run_month=run_month, run_day=run_day, run_hour=run_hour)
    ```