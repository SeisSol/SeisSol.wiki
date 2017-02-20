A parameter file for SeisSol with all possible input parameters, its default values and a short description of these values can be found in the [parameter file ] (https://github.com/SeisSol/parameter-file/blob/master/parameters.par).
For detailed information about each section, please see below.

# General Information
The parameter file in SeisSol is based on the Fortran NAMELIST format. The file is divided into the different sections described below. Each section has a set of configuration parameters that influences the execution of SeisSol. Each configuration parameter can be one of the following:
* **Integer**
* **Float**
* **Array** Arrays can contain integers or floats and have a fixed size. The elements are separated by spaces (`1 2 3 4`)
* **String**
* **Path** A path references a file or a directory and is given as a string in the parameter file with additional restrictions. Paths might be an absolute or relative to the starting directory of the execution. If the path is used for an output file, the user has to make sure that the directory exists. (E.g. If the path is set to "output/wavefield", then the directory "output" must exist.)
* **Path prefix** Path prefixes are similar to paths. However, SeisSol will automatically append a filename extension or other suffixes (e.g. "-fault").

# Sections
Additional, more detailed information on several section are listed here.

## Equations

## DynamicRupture

## Discretization
* **ClusteredLTS**: An integer defining the algorithm used for clustered local time-stepping. `1` means global time-stepping, `2`, `3`, ... defines the multi-rate for the time steps of the clusters. (Default: 0)

## Output
* **OutputRegionBounds**: A floating point array of size 6 that describes the region of the wave field that should be written. The region is specified in the form `xmin xmax ymin ymax zmin zmax`. The default is `0 0 0 0 0 0` and means that the entire domain should be written.

### Checkpoints
Checkpoints are also configured in the output section.
* **checkPointInterval**: The checkpoint interval is a non-negative floating point number and gives the interval in _simulated time_ for checkpoints. If the interval is set to zero, no checkpoints will be generated (Default: 0)
* **checkPointFile**: This parameter is a _path prefix_ to the location of the checkpoint(s).
* **checkPointBackend**: The checkpoint back-end is specified via a string. Currently, the following backends are supported: `posix`, `hdf5`, `mpio`, `mpio_async`, `sionlib`, `none`. If `none` is specified, checkpoints are disabled. To use the HDF5, MPI-IO or SIONlib back-ends you need to compile SeisSol with HDF5, MPI or SIONlib respectively. (Default: `none`)  
**Warning**: When using an asynchronous back-end (`mpio_async`), you might lose **2 * checkPointInterval** of your computation.

You cannot explicitly specify to load a checkpoint. If the active checkpoint back-end finds a valid checkpoint during the initialization, it will load it automatically.

The parallel checkpoint back-ends (HDF5, MPI-IO, SIONlib) support several tuning [[environment variables]].

**Hint:** Currently only the output of the wave field is designed to work with checkpoints. Other outputs such as receivers and fault output might require an additional post-processing when SeisSol is restarted from a checkpoint.