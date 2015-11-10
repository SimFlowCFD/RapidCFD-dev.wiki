RapidCFD can be compiled using standard OpenFOAM build system. So far the build process was tested using _gcc 4.8_ and _CUDA 6.5_.

For multi-GPU simulations _OpenMPI 1.8.4_ compiled with _--with-cuda_ option is required. Following OpenFOAM convention it should be located in _ThirdParty-dev_ directory.

All source files of RapidCFD are compiled using nvcc, therefore the build process takes extremally long compared to the standard build. To enable parallel compilation set **WM_NCOMPPROCS** environment variable to the number of parallel processes you want to use for the build process.