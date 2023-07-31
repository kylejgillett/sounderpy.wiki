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
- #### take a quick look of the docs:
    ```
    spy.get_docs()
    ```
-----

## 2. Getting Model Data:
### This is where SounderPy makes its mark: getting sounding data easily. 
- #### Let's get some ERA5 data: 
   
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
    + method: the model you want to access. ('rap-ruc', 'era5')
    + latlon: the lat/lon point list we made above
    + the year, month, day, and hour we defined above. 
    

    ```.py
    raw_data = spy.get_model_data(method='era5', latlon=latlon, year=year, month=month, day=day, hour=hour)
    ```
-----

## 3. Cleaning up the data for use
### Above we loaded raw data, let's get it cleaned up and ready for use. 
- #### Cleaning data is easy! 
    Above we created the `raw_data` variable which contains raw and tough-to-use model data. Now we can use the `parse_data()` function to "clean it up". This function takes one argument, which is `raw_data`!

    *NOTE: This is only needed for **model data**, observed data will come "clean".*

    ```.py
    clean_data = spy.parse_data(raw_data)
    ```

    if you want to use a one-liner for both functions, use this: 
    ```
    clean_data = spy.parse_data(spy.get_model_data('rap-ruc', spy.raob_latlon('OAX'), '2014', '06', '16', '18'))
    ```
-----

## 4. Getting Observed Data:
### This is where SounderPy makes its mark: getting sounding data easily. 
- #### Let's get some RAOB data: 

    We only need a few user-defined variables here, the first will be some dates! Add a year, month, day, and hour (in UTC time) as strings. Let's look at Pilger, 2014.
    
    ```.py
    year   = '2014'
    month  = '06'
    day    = '16'
    hour   = '18'
    ```
    The next thing we need is location, which for observed data, must be the station id.
    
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