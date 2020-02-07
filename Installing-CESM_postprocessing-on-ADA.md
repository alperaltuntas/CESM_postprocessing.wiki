## 0. Load all necessary modules
```
module purge
ml NCL/6.6.2-foss-2018b
ml NCO/4.7.9-foss-2018b
ml netCDF/4.6.1-foss-2018b-cdf5
ml Python/2.7.15-foss-2018b
```
## 1. Clone CESM_postprocessing
```
git clone https://github.com/alperaltuntas/CESM_postprocessing.git
cd CESM_postprocessing
git checkout ada_cdf5
```

## 2. Install virtual environment:
```
./create_python_env -machine ada
```
## 3. Activate virtual environment:
```
source cesm-env2/bin/activate
```
## 4. Install pynio:
```
export HAS_NETCDF4=1
export NETCDF4_PREFIX="/sw/eb/software/netCDF/4.6.1-foss-2018b-cdf5/"
export HAS_HDF5=1
export HDF5_PREFIX="/sw/eb/software/HDF5/1.10.2-foss-2018b/"
export F2CLIBS=gfortran
export F2CLIBS_PREFIX="/software/easybuild/software/GCCcore/6.3.0/bin/gfortran"

git clone https://github.com/NCAR/pynio.git
cd pynio/
git checkout 1.5.3

export PYTHONPATH=`pwd`/site-packages:$PYTHONPATH
export PYNIOPATH=`pwd`/site-packages/PyNIO

python setup.py build
python setup.py install
```

## 5. Update PYNIO and PYTHONPATH directories:

- cd to ```CESM_postprocessing``` directory:
```
cd ..
```

- Open ```./Machines/ada_modules/```. Uncomment lines 13-17, and replace all occurences of `[YOUR-CESM-PP-DIR]` with the actual directory of your CESM_postprocessing copy.

## 6. Check if installation is successful:

Finally, while your virtualenv is active, run the following script to see if any vital Python library is missing:
```
python /scratch/user/altuntas/check_diags_libs.py
```

