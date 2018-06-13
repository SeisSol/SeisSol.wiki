The software package [ASAGI](https://github.com/TUM-I5/ASAGI) can be used to map gridded material properties of the domain to the mesh used for a SeisSol simulation. <br>
As input a netcdf file with x-y-z coordinates and corresponding material properties ($\rho, \mu, \lambda$) is required. By using [asagiconv](https://github.com/SeisSol/SeisSol/tree/master/preprocessing/science/asagiconv) in a pre-processing step it is also possible to create a netcdf file containing the velocity model directly from the Community Velocity Model (CVM-H).

# Basic installation/configuration

## Compiling the library
example on SuperMuc:  
`git clone https://github.com/TUM-I5/ASAGI.git`  
`module load netcdf/mpi cmake`  
`export FC=mpif90`  
`export CXX=mpiCC`  
`export CC=mpicc`  
`mkdir build`  
`CMAKE_PREFIX_PATH=<path_to_netcdf>`  
`cd build`  
`cmake ../ -DCMAKE_INSTALL_PREFIX=$HOME/<folder-to-ASAGI>/build/`  
`make`  
`make install`

## building SeisSol with ASAGI support
simply add in the scons parameter file:  
`asagi=yes`  
`zlibDir=<path_to_ASAGI>/build/lib/`  

# generating the netcdf input file

##  using asagiconv
Asagiconv (Located [here](https://github.com/SeisSol/SeisSol/tree/master/preprocessing/science/asagiconv)) allow querying data, vizualising and exporting to netcdf data from the 3D Velocity Model for Southern California. For more detail, see [ASAGI docu](http://www.seissol.org/sites/default/files/asagi.pdf).
 

## velocity models given as structured grids 

Asagi expects a 3d structured grid netcdf file. Such a file can be generated from an ASCII file using the command:  `ncgen -b asagi_example.txt`   
Here is a typical example for the ASCII file:  

    netcdf asagi_example {
    types:
      compound material {
        float rho ;
        float mu ;
        float lambda ;
      }; // material
    dimensions:
        x = 3 ; // Number of points in x-direction
        y = 2 ; // Number of points in y-direction
        z = 1 ; // Number of points in z-direction
    variables:
        float x(x) ;
        float y(y) ;
        float z(z);
        material data(z, y, x) ;
    data:
      x = 2, 2.5, 3 ; // Grid points in x-direction (must have the same spacing)
      y = -1, 0 ; // Grid points in y-direction (must have the same spacing)
      z = 0 ; // Grid points in z-direction (must have the same spacing)

      data =
      {1, -1, 10}, // rho,mu,lambda for x0, y0, z0
      {2, -2, 11}, // rho,mu,lambda for x1, y0, z0
      {3, -3, 12}, // rho,mu,lambda for x2, y0, z0
      {4, -4, 13}, // rho,mu,lambda for x0, y1, z0
      {5, -5, 14}, // rho,mu,lambda for x1, y1, z0
      {6, -6, 15} ; // rho,mu,lambda for x2, y1, z0
    }

Additionally, the netcdf file can be directly created using matlab or python.

# SeisSol parameter file

## without easi

Simply add to the namelist equation:  
`MaterialType = 101`  
`MaterialFileName= Path to the netCDF file`  


## with easi

A simple example file setting the elastic properties using EASI can be found [here](https://github.com/SeisSol/easi/blob/master/examples/101_asagi.yaml).  
Such a file would be called adding in the namelist equation:  
`MaterialFileName = 101_asagi.yaml`  


# Further information

For further information, the use of asagiconv and asagi and its compilation, please see: <br>
[ASAGI docu](http://www.seissol.org/sites/default/files/asagi.pdf).