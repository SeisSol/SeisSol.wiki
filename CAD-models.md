# Useful scripts
 https://github.com/SeisSol/SeisSol/tree/master/preprocessing/meshing/GocadRelatedScripts  
These python scripts are useful for creating the surfaces used in the CAD model. They are documented (try -h option).

# A simple tutorial
[[generating a CAD model using GOCAD: basic tutorial]]

# remeshing a CAD surface
Nowadays, high resolution topographic and bathymetric data are most of the time available. Processing this large amount of data can really be a challenge. For example in Gocad, intersecting such surface with other surfaces can be time consuming and error prone. To overcome these kind of difficulties, an idea is to coarsen the meshed topography where a fine resolution is not necessary. For further details: [[Remeshing the topography]]. The same procedure can be also useful when the intersection between 2 surfaces fails in gocad. In fact, remeshing one of the surfaces can make easier the intersection in Gocad.

# Complementary information
createGOCADTSurf.py allows creating surfaces based on structured grid of points. The lines (resp. the colums) of the point cloud should share constant ordinates (resp. abscissa). The number of nodes on a line (resp. on a column) should not necessary be constant, contrary to createGOCADTSurf_NXNY.py. This script is used for creating the Sumatra fault in the EGU Sumatra setup.
