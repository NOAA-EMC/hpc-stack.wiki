Official installations of hpc-stack can be found on NOAA HPC platforms. 

hpc-stack uses a hierarchical module structure that starts with a generic `hpc` metamodule that then reveal specific compilers, MPI builds, and libraries.

Any particular stack starts with:

1. `module use \<location of stack listed below\>`

2. `module avail` 

This will then show `hpc/x.y.z`

3. `module load hpc/1.0.0`

4. `module avail` 

This will show the compiler/version combinations that this stack has been built with

5. Pick a compiler/version combination such as `module load hpc-intel/18.0.5.274`

This will load the respective compiler module and reveal libraries built with that compiler (including MPI)

6. Load any necessary modules

Note that the libraries that have been built using MPI will be shown when the MPI stack is loaded.


## Hera
```
module use /scratch2/NCEPDEV/nwprod/hpc-stack/libs/hpc-stack/v1.0.0-beta1/modulefiles/stack
```

## Orion
```
module use /apps/contrib/NCEP/libs/hpc-stack/v1.0.0-beta1/modulefiles/stack
```

## WCOSS-dell
```
module use /usrx/local/nceplibs/dev/hpc-stack/libs/hpc-stack/v1.0.0-beta1/modulefiles/stack
```

## Jet
```
module use /lfs4/HFIP/hfv3gfs/nwprod/hpc-stack/libs/v1.0.0-beta1/modulefiles/stack
```