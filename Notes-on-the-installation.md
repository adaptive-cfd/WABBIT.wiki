We need to install HDF5 somehow. Can either be done by supercomputing-staff or ourselves

Note: from hdf5 1.10 to 1.14 the folder structure of HDF5 has changed, and this needs to be reflected in the makefile

As of 19/Apr/2023, in the makefile it looks like this:

for HDF5 1.10:

    -L$(HDF_ROOT)/lib
    -I$(HDF_ROOT)/include

for HDF5 1.14:

    -L$(HDF_ROOT)/fortran/src/.libs -L$(HDF_ROOT)/fortran/src
    -I$(HDF_ROOT)/fortran/src 

Note LD_LIBRARY_PATH needs to include:

    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HDF_ROOT/fortran/src:$HDF_ROOT/lib:$HDF_ROOT/fortran/src/.libs/