We describe here the steps users need to follow to run the `AQcGAN` tool.

## 🚦 Install the tool

Here, we repeat the instructions provided in the `README.md` file.

__Load GEOS internal modules__

```shell
module use -a /discover/swdev/gmao_SIteam/modulefiles-SLES15
module load GEOSenv
```

__Obtain the code__

```shell
git clone git@github.com:GEOS-ESM/GEOSAQcGAN.git
```

__Get the dependencies__

```shell
cd GEOSAQcGAN
mepo clone
```

__Build the tool__

```shell
./cmake_it
cd build
make -j6 install
```

If everything goes well, all the necessary files will be in the `../install` folder that
will have the directory structure:

<details>

<summary><b>Directory structure</b></summary>

```text
```
|____bin
| |____tests
| | |____validate
| | |____forecast
| |____NASA_AQcGAN
|____etc
| |____NASA_AQcGAN
| | |____configs
|____lib
| |____Python
| | |____NASA_AQcGAN
| | | |____inference
| | | |____shared
| | | |____scripts
| | | | |____geos_cf
| | |____AQcGAN
| | | |____datasets
| | | |____utils
| | | |____models

```
</details>


## 🚦 Create the experiment directory

Go to the `install/bin` folder where you will find:

```
forecast_run_discover.j  g5_modules.sh  tests
forecast_run_prism.j     NASA_AQcGAN    validation_run_discover.j
g5_modules               run_setup.py   validation_run_prism.j
```

To create the experiment directory, run the `run_setup.py` script:

```shell
./run_setup.py
```

You will be asked to provide:

- An experiment name (in one word), say `my_new_exp`
- Your group id (run the `getsponsor` command to get the list of available ids)

The folder `my_new_exp` will be created at the same level of the `GEOSAQcGAN` folder. 
It will contain at least (assuming that we are using `discover`):

```
config: folder containing YAML configuration files 
        for forecasting and validation. 
forecast_run_discover.j: SLURM scrip for forecasting.  
geos_cf_preproc_collections.yaml: YAML configuration file that
         is used to set the start and end dates.  
validation_run_discover.j: SLURM script for validation.
```


## 🚦 Run the `SLURM` job script

If needed, you can edit the `forecast_run_discover.j` and `validation_run_discover.j` 
files to change the SLURM settings (top of the files).

 
To run the forecast, issue the command:

```shell
sbatch forecast_run_discover.j
```

For the validation:

```shell
sbatch validation_run_discover.j
``` 


## 🚦 Check the results


