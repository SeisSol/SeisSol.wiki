# Useful scripts
 https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts  
These python scripts are useful for creating the surfaces used in the CAD model. They are documented (try -h option).

# A simple tutorial
[[generating a CAD model using GOCAD: basic tutorial]]

# Complementary information
createGOCADTSurf.py allows creating surfaces based on structured grid of points. The lines (resp. the colums) of the point cloud should share constant ordinates (resp. abscissa). The number of nodes on a line (resp. on a column) should not necessary be constant, contrary to createGOCADTSurf_NXNY.py. This script is used for creating the Sumatra fault in the EGU Sumatra setup.
