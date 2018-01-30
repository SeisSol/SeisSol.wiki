This tutorial will guide you through guide you through the steps of your first SeisSol simulation. We will use the [SCEC TPV33 benchmark](http://scecdata.usc.edu/cvws/tpv33docs.html) as an example in this tutorial. 
We assume that you have successfully compiled SeisSol with the options `parallelization=hybrid` and `generatedKernels=yes` (see [[compilation documentation|compilation]]).

# Setup
* Follow the steps 1. - 4. from the [[configuration documentation|configuration]].
* Download the [parameter file and additional setup files](https://syncandshare.lrz.de/dl/fiDpNHEU5ECMkWMbDGYRPfYE/common.zip) and unzip them in your launch directory.
* Download the mesh [binary file](https://syncandshare.lrz.de/getlink/fi72mQiszp6vSs7qN8tdZJf9/tpv33_gmsh) and the associated [xml file](https://syncandshare.lrz.de/getlink/fiEi52Xiwwqkf2sNpTrCHjhw/tpv33_gmsh.xdmf) and store them in `launch_SeisSol`.   
**Optional:** For performance reasons, we suggest that you store the mesh file in a scratch file system (if one is available at your cluster) and create symbolic links in your launch directory (e.g. `ln -s <path/to/tpv33_gmsh> launch_SeisSol/tpv33_gmsh;`). You may not see a huge difference in this small test case but for larger meshes, this is the recommended strategy.
* Copy the parameter template to `launch_SeisSol/parameters.par`: `cp launch_SeisSol/parameters.template launch_SeisSol/parameters.par`
* Edit the parameter file:
  * Replace `MESH_BASE_NAME_TAG` with `'tpv33_gmsh'` (including the quotation marks and assuming that you named the mesh file `tpv33_gmsh.neu`)
  * Replace `MESH_FORMAT_TAG` with `'Gambit3D-fast'` (including the quotation marks)
  * Replace `OUTPUT_FORMAT_TAG` with `10` (this will disable wave field output; receivers will still be written)
* Create the output directory: `mkdir launch_SeisSol/output`. For the output files it might also be beneficial to store them in a scratch file system. In this case, create the output directory in your scratch file system and a symbolic link `launch_SeisSol/output` to this directory.

# Execution
To execute SeisSol, change to the `launch_SeisSol` directory and run `OMP_NUM_THREADS=<threads> mpiexec  -np <n> ./SeisSol_<configuration> parameters.par`. `<configuration>` depends on your compilation setting. `<n>` is the number of processes and should be either 8, 16 or 32 depending on the partition file you are using. `<threads>` is the number of OpenMP threads per process.  
**Hint:** Depending on the system you are using, the MPI launcher might be different from `mpiexec` (e.g. `mpiexec.hydra`).

# Result verification
_Coming soon_