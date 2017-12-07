# Introduction

Two types of outputs are available for imaging the rupture. The rupture characteristics can be assessed at a set of location, using ASCII receiver files, or over all the whole fault using files that can be opened in paraview. Threads or nodes can be dedicated to write this latter output (see [[asynchronous output]]), but it is usually not necessary. The type of output to generate is specified in the DynamicRupture namelist:  

> &DynamicRupture  
> OutputPointType = 4  
> / 
 
0 : no output  
3 : ASCII fault receivers  
4 : paraview file  
5 : both  

# Ascii fault receivers

The output is parametrized by the Pickpoint namelist, example:  
> &Pickpoint  
> printtimeinterval = 1  
> OutputMask = 1 1 1 1 1 1 1 1 1 1 1 !described herafter    
> nOutpoints = 24  
> PPFileName = 'fault_receivers.dat'  
> /  

# paraview output
This output is parametrized by the Elementwise namelist, example: 
> &Elementwise  
> printIntervalCriterion = 2  ! 1=iteration, 2=time  
> printtimeinterval_sec = 1.0  
> OutputMask = 1 1 1 1 1 1 1 1 1 1 1 !described herafter    
> refinement_strategy = 2  
> refinement = 1  
> /  


# iOutputMask

iOutputMask allow visualizing only part of the unknown. The unknown can be switched off or on by changing the corresponding bit in the iOutputMask array.
> 1 **SRs** and **SRd**: slip rates in strike and dip direction  
> 2 **T_s**, **T_d**: transient shear stress in strike and dip direction, **P_n**: transient normal stress  
> 3 **U_n**: normal velocity (note that there is no fault opening in SeisSol)  
> 4 **Mud**: current friction, **StV**: state variable in case of RS friction  
> 5  **Ts0**,**Td0**,**Pn0**: total stress, including initial stress  
> 6  **Sls** and **Sld**: slip in strike and dip direction  
> 7  **Vr**: rupture velocity, computed from the spatial derivatives of the rupture time  
> 8 **ASl**: absolute slip  
> 9 **PSR**: peak slip rate  
> 10 **RT**: rupture time  
> 11 **DS**: only with LSW, time at which ASl>D_c  


