Compilation of the parallel version of the `canopy_vox` tool will require a machine with an Open MPI C++ wrapped compiler, which is typically available with the 'libopenmpi-dev' package on Linux systems. 

If you're planning on running the MPI parallel version, you will almost certainly be performing the installation and build on a high performance cluster (HPC), so the system administrator should be able to install the packages necessary to perform the build.

The python tools, on the other hand, only require a working Python3 installation.

# Cloning from github

The main repository resides on GitHub.  If you're building and running on a HPC you will need to SSH into the machine and perform the work there.  

    $ git clone http://github.com/mattj23/canopy_vox.git

If you `cd` into the `canopy_vox` directory you'll find the following three folders:

1. `source` - where the C++ source code is 
2. `sample_data` - contains sample configuration files
3. `tools` - contains python tools to aid in configuration and postprocessing

# Building from source

If you have all of the required dependencies, building from source is straightforward.  Create a directory `bin` for the compiled files, then use the makefile to build.

    $ cd canopy_vox 
    $ mkdir bin 
    $ make

