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
File > Import > Gocad Objects and select the two surfaces (fault.ts and topography.ts) and the pl file.  
![objects in gocad](https://www.geophysik.uni-muenchen.de/~ulrich/gocadtuto1.png)

## Creating the bottom and sides surfaces  
Surface > New > Closed Curved , choose an name, uncheck 'Dissociate vertices' in advance (always do that), Click on apply and Click on the curve 'bottom'.  
Surface > New > Builds in Forms/Tube, choose an name, curve 'bottom', dir expension along z 80e3, number of level 8(for example), uncheck 'Dissociate vertices'.

![objects in gocad](https://www.geophysik.uni-muenchen.de/~ulrich/gocadtuto2.png)  

## Mutual intersections
Tools > cut > mutual cut among surfaces > select side surface, fault and topography.
Tools > Part > delete selection : click on the portion of the fault surface higher than the topography. Then on the part of the side surface  higher than the topography.

##Alternative way of Creating the side surface  
Sometimes the mutual intersection of Gocad does not work properly (in particular when the intersection curve passes close to triangle edges on both surfaces). Then the surfaces to be intersected have to be manually adjusted, for example by switching triangles (Tools > Triangle > Switch 2 triangles), to allow the intersection to work properly. Alternatively, a different way of generating the surface could be considered. For instance the side surfaces can be generated from the 2 curves bordering the topography and the bottom surface:  
Curve > New > Borders > all, use surface topography to create curve ctopo.
Surface > New > 2 curves parts > select a name, choose a number of level (e.g. 4) and click on both curves.  
Here is the resulting model:
![alternative side](https://www.geophysik.uni-muenchen.de/~ulrich/gocad_alternative.png)

# Exporting and converting to stl
Now the triangulation of all surfaces of the CAD model is conforming, and we can export the CAD surface in a DXF format.

File > Export > Surface > DXF choose a filename (example test.dxf).  
Now let's convert the DXF file to stl using convertDxf2Stl.py:  
`convertDxf2Stl.py --isolate test.dxf test.stl`  
The --isolate option allows isolating each Gocad surface into a different stl 'solid'. Each surface will then be viewed as an different entity by SimModeler.  
The option --proj allows projecting into a new coordinate system (e.g. --proj EPSG:32646).

# Sanity check
We can now quickly check that the CAD model is correct, by loading it into SimModeler.  
File > Import Discrete Data > select file and click on OK.  
In Model list, we have a single region and no singled-out surfaces.  
Model Tab > Remove Small Features: Shortest edge in model should be big in comparison to your smallest mesh size. If not, you can specify a tolerance and have a look at the location of the small features. If they are located in the vicinity of some surface mutual intersection made with Gocad, this stage failed and you have to go back working on your CAD model.  
If everything was fine in the previous checks proposed, we can make a last verification by meshing coarsely the model using  
Meshing > Generate mesh. 
We can finally inspect the mesh:  
Display tab > check Mesh Stats > then check Aspect Ratio, and see if the maximum aspect ratio has a reasonable value (~20). 
![final mesh](https://www.geophysik.uni-muenchen.de/~ulrich/gocadtuto3.png)
