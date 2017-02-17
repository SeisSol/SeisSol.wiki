# Input files
The input files used in this tutorial are in the folder:  
https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts/ExampleFiles  
and the python scripts used are in the folder:  
https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts  

Two dat files contain the structured point clouds representing the topographic layer and the fault.
The pl file (Gocad ASCII File format) describes 2 manually set curves used for defining the model extend.

# Triangulating structured point clouds
First, we construct triangulated surfaces from the structured point clouds using createGOCADTSurfNXNY.py  
`python createGOCADTSurfNXNY.py --NX 161 topography.dat topography.ts`  
If the points of the cloud share the same coordinates along a row or a column, then the -NX option can be ommited  
`python createGOCADTSurfNXNY.py ScecRoughFault.dat fault.ts`  

#CAD model generation in GOCAD
Now let's combine all these data into a CAD model using GOCAD.  
Launch Gocad and create a new project. Use the default modules. Change Depth to meters, and Depth axis to Upwards.
Don't specify the coordinates system. We prefer to projected our CAD model (if necessary) just before inputing it to the mesher (using convertDxf2Stl.py).  
File/Import/Gocad Objects and select the two surfaces (fault.ts and topography.ts) and the pl file.  
![objects in gocad](https://www.geophysik.uni-muenchen.de/~ulrich/gocadtuto1.png)

## Creating the bottom and sides surfaces  
Surface/New/Closed Curved , choose an name, uncheck 'Dissociate vertices' in advance (always do that), Click on apply and Click on the curve 'bottom'.  
Surface/New/Builts in Forms/Tube, choose an name, curve 'bottom', dir expension along z 80e3, number of level 8(for example), uncheck 'Dissociate vertices'.

![objects in gocad](https://www.geophysik.uni-muenchen.de/~ulrich/gocadtuto2.png)  

## Mutual intersections
Tools/cut/mutual cut among surfaces/ select side surface, fault and topography.
Tools/Part/delete selection : click on the portion of the fault surface higher than the topography. Then on the part of the side surface  higher than the topography.

# Exporting and converting to stl
Now the triangulation of all surfaces of the CAD model is conforming, and we can export the CAD surface in a DXF format.

File/ Export/ Surface/ DXF choose a filename (example test.dxf).  
Now let's convert the DXF file to stl using convertDxf2Stl.py:  
`convertDxf2Stl.py --isolate test.dxf test.stl`  
The --isolate option allows isolating each Gocad surface into a different stl 'solid'. Each surface will then be viewed as an different entity by SimModeler.  

# Sanity check
We can now quickly check that the CAD model is correct, by loading it into SimModeler.  
File/ Import Discrete Data/ select file and click on OK.  
In Model list, we have a single region and no singled-out surfaces.  
We can then verify that the model can be meshed using Meshing/ Generate mesh. We can finally inspect the mesh:
onglet display, check Mesh Stats, then check Aspect Ratio, and see if the maximum aspect ratio has a reasonable value (~20). 
![final mesh](https://www.geophysik.uni-muenchen.de/~ulrich/gocadtuto3.png)

