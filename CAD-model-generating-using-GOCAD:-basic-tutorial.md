The input files used in this tutorial are in the folder:
https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts/ExampleFiles
The python script used are in the folder:
https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts

Basically, the 2 dat files are describing structured point clouds representing the topographic layer and the fault.
The pl file (Gocad ASCII File format) describes 2 manually set curves used for defining the model extend.

First, we construct the a triangulated surface from the structured point cloud using createGOCADTSurfNXNY.py:
`python createGOCADTSurfNXNY.py --NX 161 topography.dat topography.ts`
If the points of the cloud share the same coordinates along a row or a column, then the -NX option can be ommited: 
`python createGOCADTSurfNXNY.py ScecRoughFault.dat fault.ts`

