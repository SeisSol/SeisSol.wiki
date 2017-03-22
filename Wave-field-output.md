# Introduction

The wavefield can be written in a hdf5 file, in order to visualize it in paraview. To speed-up the process, it is recommanded to dedicate a few nodes to the writing tasks (see [asynchronous output](https://github.com/SeisSol/SeisSol/wiki/Environment-Variables#asynchronous-output)).

# Refinement

Using the default configuration, the average values of the unknown on each cell are outputted. Higher order information can be visualized using the refinement parameter. If refinement=1 each element in subdivided in 4 subcells. 

# iOutputMask

iOutputMask allow visualizing only part of the unknown. The stress tensor (6), the velocities (3), the plastic strain tensor (6) and the accumulated plastic strain eta, can be switched off or on by changing the corresponding bit in the iOutputMask array.


# OutputRegionBounds

Using the OutputRegionBounds parameter, under the &Output heading, in the parameter.par file the user can define the region for which the output is to be written. This region is provided in the following format:  

`OutputRegionBounds = xMin xMax yMin yMax zMin zMax`  

# Example

Here is an example of wavefield output parametrisation:  
`&Output`  
`OutputFile = '/output/prefix'`  
`iOutputMask = 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1`  
`OutputRegionBounds = -5e3 5e3 -10e3 10e3 -8e3 0e0`  
`Format = 6                          ! Format (6=hdf5, 10= no output)`  
`TimeInterval = 5.0                  ! Index of printed info at time`  
`printIntervalCriterion = 2          ! Criterion for index of printed info: 1=timesteps,2=time,3=timesteps+time`  
`refinement = 1`  
`/`  