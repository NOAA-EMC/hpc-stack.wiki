Official installations of hpc-stack can be found on NOAA HPC platforms. 

hpc-stack uses a hierarchical module structure that starts with a generic `hpc` metamodule that then reveal specific compilers, MPI builds, and libraries.


For any particular stack you start with 

1. `module use \<location of stack listed below\>`

2. `module avail` 

This will then show you hpc/1.0.0

3. `module load hpc/1.0.0`

4. `module avail` 

This will show you the compiler options that this stack has been built with

5. Now you proceed to load the modules that you need for your system

Note that the libraries that have been built using MPI will be shown when you load the MPI stack.


## Hera
```
module use /scratch2/NCEPDEV/nwprod/hpc-stack/libs/modulefiles/stack
```

## Orion
```
module use /apps/contrib/NCEP/libs/modulefiles/stack
```