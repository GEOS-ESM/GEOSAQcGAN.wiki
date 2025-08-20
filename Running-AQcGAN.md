We describe here the steps users need to follow to run the `AQcGAN` tool.

## Install the tool

Here, we repeat the instructions provided in the `README.md` file.

__Obtain the code__

```shell
git clone git@github.com:GEOS-ESM/GEOSAQcGAN.git
```

__Get the dependencies__

```shell
cd GEOSAQcGAN
mepo clone
``
__Build the tool__

```shell
./cmake_it
cd build
make -j6 install
```

If everything goes well, all the necessary files will be in the `../install` folder that
will have the directory structure:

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

## Create the experiment directory

## Run the `SLURM` job script

## Check the results


