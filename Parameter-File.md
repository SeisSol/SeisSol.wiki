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

## IniCondition

## Boundaries

## DynamicRupture
### FL
Friction constitutive law.
2: linear slip-weakening

### Reference point

`XRef,YRef, ZRef` and `refPointMethod` allow defining the normal orientation for the fault output (two possible orientations), from which the positive strike and dip coordinates are derived. 
* If `refPointMethod = 0`, the normal orientation is defined using the distance to a reference point P_Ref (XRef,YRef,ZRef). The normal points away from the nearest tetrahedron (distance to the centre of the element) to P_Ref.
* If `refPointMethod = 1`, the normal is the one whose scalar product with the reference vector V_Ref (XRef,YRef,ZRef) is positive.

For a dipping fault, if `refPointMethod = 1` and (XRef,YRef,ZRef)=(0,0,-1), SeisSol convention is "dip vector pointing up" and "positive strike if right-lateral fault slip". A more typical convention is "dip pointing up and positive strike if left-lateral fault slip". Such more standard convention can be achieved by multiplying all strike variable by -1. Inverting the direction of n (by changing XRef, YRef and ZRef) invert the positive direction of dip.  
The reference point only affects the fault output. That is, a wrongly set reference points does not affect the polarity of the ground motions and deformations. 

## Elementwise

## Pickpoint

## SourceType
SeisSol support point source (Type=50) and standard rupture format (Type=42). FileName: input file.

## MeshNML
SeisSol supports three mesh format: Gambit3D-fast, Netcdf and PUML

## Discretization
* **ClusteredLTS**: An integer defining the algorithm used for clustered local time-stepping. `1` means global time-stepping, `2`, `3`, ... defines the multi-rate for the time steps of the clusters. (Default: 0)

## SpongeLayer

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

## AbortCriteria
EndTime = 10.0

## Analysis

## Debugging
