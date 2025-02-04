# Download latest WRF

Latest WRF in official github repository:
``` bash
ssh scylla
cd ~/Code
git clone https://github.com/wrf-model/WRF.git WRF
```
# Compilation and testing
The compilation Scylla specific flags are 

```bash
          CPP      = /usr/bin/cpp
          COMPILER = -DIFORT
          CC       = mpiicx
          CXX      = mpicpx
          FC       = mpiifx
#         DEBFLGS  = #-check all
          OPT      = -O3 -qno-openmp-simd #-fp-model precise #-init=zero -init=arrays -ftrapuv
          CLIB     =
          CFLAGS   =
 ```
A good starting point for learning about WRF, code structure and how to use it is 
` https://www2.mmm.ucar.edu/wrf/OnLineTutorial/Introduction/start.php `
And a compilation tutorial can be found in 
`https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compilation_tutorial.php`

When in Scylla, load the appropriate modules for Fortra + C code. 
```bash
module use /scyllapfs/sw/modulefiles/{apps,libs,toolchains,mpi,compilers,utils}
module load libfabric
module load oneapi/2024.1
module load netcdf/4.9.2-oneapi-2024.1
module load hdf5/1.14.5-oneapi-2024.1
```
## Pre compilation tests
I ran the tests in the compilation tutorial and all were passed except for the CSH test. 

