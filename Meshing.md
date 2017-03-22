# meshing with SimModeler
The meshing workflow is presented through a simple example, by meshing the CAD model obtained on this page:  
https://github.com/SeisSol/SeisSol/wiki/Generating-a-CAD-model-using-GOCAD:-basic-tutorial.  
In particular, the way of importing the CAD model in SimModeler is described in the aforementioned tutorial.

## Prerequisite
To be able to properly define the boundary conditions and to be able to export the mesh in the proper format, SimModeler have to be SeisSol customized. In particular your simModeler path should contains the folders attDefs/simSeisSol, attDefs/seisSol.adi, simSeisSol and /export/simSeisSol/. 

## SimModeler version
We have used so far 3 main versions of SimModeler (3, 4 and 5). Sometimes, quality meshes can be obtained on older version of SimModeler whereas the latest version of SimModeler is not able to get quality meshes (in that case the support of SimModeler is very reactive and helpful). It is then important to notice that smd file created in older versions of SimModeler can be read in all SimModeler versions. On the other hand, smd file from the latest simModeler releases are not backward compatible. Anyway, in most cases, we strongly recommend using the latest version of SimModeler.


## Analysis tab
tab Analysis > Click twice on "New Case" on the Analysis Attributes panel. give a name. If your SimModeler is set for SeisSol, the solver seisSol should appear in the drop down menu.  
Select the top surface (several surfaces can be selected by holding Shift), click on the + sign > Boundary conditions > Free Surface. And then on Apply-close (no need to enter a name).  
Process similarly for the Absorbing and Dynamic rupture boundary conditions. 

## Meshing tab
The default Surface Meshing and Volume meshing attributes are initially set. Their default attributes can be changed by clicking on them in the mesh attribute tab. In particular, the Smoothing algorithm can be changed from Laplacian to gradient (quoting SimModeler manual, "This algorithm will generally produce better results, but at some performance cost"). The Smoothing level can also be changed (max 1 for Volume meshing and 4 for Surface meshing according to the manual). Finally, the Discrete Face Rotation Angle Limit is also a parameter to consider, for knowing to which extend the CAD model have to be matched.  

\+ > Mesh Size > Absolute > e.g. 5000 will define a maximum mesh size in the model.  
\+ > Gradation > Rate > e.g. 0.15 will define the coarsening rate within the mesh. The smaller the value, the slower the coarsening within the mesh.  
Click on the fault then \+ > Mesh Size > Absolute > e.g. 250 to define the on-fault size.  
Click on the fault then \+ > Mesh Size Propagation > propagation distance: e.g. 1000, scaling Factor e.g. 2. This allow the mesh to remain fine in a box bounding the fault. For example here, the mesh is coarsened away from the fault according to the gradation rate set, with a maximum value of 2*250m = 500m within this box. 


 \+ > Surface Shape Metric > Aspect Ratio > e.g. 3 and  
 \+ > Volume Shape Metric > Aspect Ratio > e.g. 6 will define quality level that the mesher will try to enforce. The mesher will not necessarily create a mesh which passes all the Shape Metric set. From our experience, setting additional shape metrics do not help improving the mesh. An easy mesh can reach AR < 10. For more complex meshes, AR < 40 should be expected.

## Generating the mesh
Meshing tab > Generate Mesh

## Checking mesh quality
Display tab > Mesh Stats > check Aspect Ratio > look at extreme value and results spreads.  
Display tab > Region Select > change the Aspect Ratio range and visualize where are the badly shaped elements. If they are related to some geometric features of the CAD model (e.g. narrow layers, shallow dipping fault) then the CAD model should be modified to allow meshes of better quality.

## exporting the mesh
File > Export Analysis > e.g. test.neu  
In case of a large mesh (several million cells), it is probably quicker to mesh using Pumgen. In this case, before meshing save the model file before meshing, and run the mesher using Pumgen.

# Using PUMgen

PUMgen (https://github.com/TUM-I5/PUML/wiki) is a tool written by S. Rettenberger allowing to mesh, partition and export the mesh file in an efficient netcdf format. We recommand using PUMgen, in particular for large meshes. The meshing is done through SimModeler libraries and the partition through Metis.
Here is a meshing and partitioning example using PUMgen:  
`pumgen -s simmodsuite -l SimModelerLib.lic --mesh "Mesh case 1" --analysis "Analysis case 1" test.smd 20 test.20.nc`  
The Analysis and meshing attributes of the model file test.smd have been first defined using the GUI of SimModeler, as previously presented. In particular, the --mesh and --analysis attributes are set according to the mesh attributes and analysis attributes defined in the mesh and analysis tabs (SimModeler GUI). 20 is the number of partition required. Note it can be convenient to also write the number of partitions in the file name.
The "Minimum insphere found" output by PUMgen allow you checking the quality of the mesh. Basically, the minimum insphere should be of about 1/10 or more of the minimum mesh size specified. Smaller values will directly impact your time step, and then your simulation time.  
PUMgen can be used to partition a *.neu file:  
`pumgen test.neu 2 test.2.nc`  
or to repartion a netcdf file:  
`pumgen -s netcdf test.4.nc 20 test.20.nc`  
Mpirun can be use to speed up the process:  
`mpirun -n 4 pumgen -s netcdf planar.4.nc 20 planar.20.nc`  
Note that version < 10 of Simulation Modeling Suite do not support parallel volume meshing.

## Partionning with PUMgen for LTS  
When using Local time stepping, the partition has to take into account that there are different time steps, i.e. small elements are more expensive than big elements. When using ClusteredLTS=2, an adapted partition is obtained using the -v 2 option of PUMgen (compiled from the lts_weights branch). Example:  
`pumgen -v 2 test.neu 2 test.2.nc`  
The dynamic rupture cells are more expensive than the normal cells. This can be accounted for using option '--dr-to-cell-ratio 1'.  
Finally, the cell time step depends on its material properties. Then, if the medium is heterogeneous, the partitioning can me improved by taking the velocity model into account. The [following commit](https://github.com/TUM-I5/PUML/commit/ecf51964eb81ee7d721bbb2e89b88f9a85493104) gives a good example for inserting a custom velocity model into PUMgen. The velocity-model can then be invoked in pumgen using the velocity-model option:  
`poe pumgen --dr-to-cell-ratio 1 -v 2 --velocity-model sumatra1223 -s netcdf test.32.nc 32 newmesh.32.nc`
