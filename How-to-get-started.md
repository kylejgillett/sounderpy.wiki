## How to use SounderPy:
1. Make sure your environment has the required dependencies:
   - cdsapi>=0.6.1
   - matplotlib>=3.3.0, <=3.7.1
   - metpy>=1.5.1
   - netcdf4>=1.6.4
   - numpy>=1.20.0
   - pandas>=1.2.0
   - siphon>=0.9
   - scipy>= 1.10.1
   - xarray>=0.18.0

*note: you can download `requirements.txt` and run `pip install -r /your-file-path/requirements.txt` in your conda environment to make sure you have the correct dependencies, its available here: [SounderPy Requirements](https://github.com/kylejgillett/sounderpy/blob/main/requirements.txt)*

2. ```
   pip install sounderpy
   ```
   Find it at https://pypi.org/project/sounderpy/1.0.0/
3. ```
   import sounderpy as spy
   ```