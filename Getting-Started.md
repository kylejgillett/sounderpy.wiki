## How to use SounderPy:
1. ### sounderpy is available through pip!


   Find it on PyPi here: https://pypi.org/project/sounderpy/
   ```
   pip install sounderpy
   ```
2. Make sure your environment has the required dependencies:

   - cdsapi>=0.6.1
   - ecape>=0.1.1
   - matplotlib>=3.3.0, <=3.7.1
   - metpy>=1.5.1
   - netcdf4>=1.6.4
   - numpy>=1.20.0
   - pandas>=1.2.0
   - siphon>=0.9
   - scipy>= 1.10.1
   - xarray>=0.18.0

   *Note: these dependencies should load on their own. If not, then you can `pip install -r /your-file-path/requirements.txt` with this [requirements.txt file](https://github.com/kylejgillett/sounderpy/blob/main/src/requirements.txt).*

3. Finally, its fun to run: 

```
import sounderpy as spy
```