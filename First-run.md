This tutorial will guide you through guide you through the steps of your first SeisSol simulation. We will use the [SCEC TPV16 benchmark](http://scecdata.usc.edu/cvws/tpv16_17docs.html) as an example in this tutorial. We assume that you have successfully compiled SeisSol with the options `parallelization=hybrid` and `generatedKernels=yes`.

# Setup
* Follow the steps 1. - 4. from the [[configuration documentation|configuration]].
* Download the [parameter file and additional setup files](https://syncandshare.lrz.de/dl/fi14PgsKkBoMwWr6LfJTY78R/common.zip) and unzip them in your launch directory.
* Download the [mesh file](coming soon). For performance reasons, we suggest that you store the mesh in a scratch file system (if one is available at your cluster) and create a symbolic link in your launch directory (`ln -s <path/to/mesh.neu> launch_SeisSol/mesh.neu`). You may not see a huge difference in this small test case but for larger meshes, this is the recommended strategy.
* Copy the parameter template to `launch_SeisSol/parameters.par`: `cp launch_SeisSol/parameters.template launch_SeisSol/parameters.par`
* Edit the parameter file:
  * TODO
* Create the output directory: `mkdir launch_SeisSol/output`. For the output files it might also be beneficial to store them in a scratch file system. In this case, create the output directory in your scratch file system and a symbolic link `launch_SeisSol/output` to this directory.

# Execution
# Result verification