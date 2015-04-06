RapidCFD can be compiled using standard OpenFOAM build system. So far the build process was tested using _gcc 4.8_ and _CUDA 6.5_. However in CUDA headers there is a name clash between 
`Foam` and `std` math functions. Temporary remedy is to modify CUDA _math_functions.h_ header to explicitly call `std` math functions. Modifications for _CUDA 6.5_ are available [here](https://sim-flow.com/rapidcfd/CUDA-math-functions.patch).

RapidCFD by default uses **CUSP** library for texture memory binding. CUSP should be placed in _nvcc_ include path. To disable texture memory and CUSP dependency, remove _-DCUSP_USE_TEXTURE_MEMORY_ flag from _wmake/rules/linux64Nvcc/c++_.

For multi-GPU simulations _OpenMPI 1.8.4_ compiled with _--with-cuda_ option is required. Following OpenFOAM convention it should be located in _ThirdParty-dev_ directory.

All source files of RapidCFD are compiled using nvcc, therefore the build process takes extremally long compared to the standard build. To enable parallel compilation set **WM_NCOMPPROCS** environment variable to the number of parallel processes you want to use for the build process.