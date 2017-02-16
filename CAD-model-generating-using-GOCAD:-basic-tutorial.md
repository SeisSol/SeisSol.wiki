The input files used in this tutorial are in the folder:  
https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts/ExampleFiles  
and the python scripts used are in the folder:  
https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts  

Two dat files describe structured point clouds representing the topographic layer and the fault.
The pl file (Gocad ASCII File format) describes 2 manually set curves used for defining the model extend.

First, we construct the a triangulated surface from the structured point cloud using createGOCADTSurfNXNY.py:  
`python createGOCADTSurfNXNY.py --NX 161 topography.dat topography.ts`  
If the points of the cloud share the same coordinates along a row or a column, then the -NX option can be ommited:  
`python createGOCADTSurfNXNY.py ScecRoughFault.dat fault.ts`  

Now lets combine all these data into a CAD model using GOCAD.  
Launch Gocad and create a new project. Use the default modules. Change Depth to meters, and Depth axis to Upwards.
Don't specify the coordinates system. We prefer to projected our CAD model (if necessary) just before inputing it to the mesher.

