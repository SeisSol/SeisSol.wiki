# General Information
The parameter file in SeisSol is based on the Fortran NAMELIST format. The file is divided into the different sections described below. Each section has a set of configuration parameters that influences the execution of SeisSol. Each configuration parameter can be one of the following:
* **Integer**
* **Float**
* **String**
* **Path** A path references a file or a directory and is given as a string in the parameter file with additional restrictions. Paths might be an absolute or relative to the starting directory of the execution. If the path is used for an output file, the user has to make sure that the directory exists. (E.g. If the path is set to "output/wavefield", then the directory "output" must exist.)
* **Path prefix** Path prefixes are similar to paths. However, SeisSol will automatically append a filename extension or other suffixes (e.g. "-fault").

# Sections

## Output
### Checkpoints
Checkpoints are also configured in the output section.
* **checkPointInterval**: The checkpoint interval is a non-negative floating point number and gives the interval in _simulated time_ for checkpoints. If the interval is set to zero, no checkpoints will be generated (Default: 0)
* **checkPointFile**: This parameter is a _path prefix_ to the location of the checkpoint(s).
* **checkPointBackend**: The checkpoint backend is specified via a string. Currently, the following backends are supported: _posix_, _hdf5_, _mpio_, _mpio_async_, _sionlib_, _none_. If _none_ is specified, checkpoints are disabled. To use the HDF5 or MPI-IO backends you need to compile SeisSol with HDF5 support or MPI respectively. (Default: 'none')  
**Warning**: When using an asynchronous backend (_mpio_async_), you might lose **2 * checkPointInterval** of your computation.

You cannot explicitly specify to load a checkpoint. If the active checkpoint backend finds a valid checkpoint during the initialization, it will load it automatically.

The parallel checkpoint backends (HDF5, MPI-IO) support several tuning environment variables:
* _TODO_

**Hint:** Currently only the output of the wave field is designed to work with checkpoints. Other outputs such as receivers and fault output might require an additional post-processing when SeisSol is restarted from a checkpoint.