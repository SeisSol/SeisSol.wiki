The software package [ASAGI](https://github.com/TUM-I5/ASAGI) can be used to map gridded material properties of the domain to the mesh used for a SeisSol simulation. <br>
As input a netcdf file with x-y-z coordinates and corresponding material properties ($\rho, \mu, \lambda$) is required. By using [asagiconv](https://github.com/SeisSol/SeisSol/tree/master/preprocessing/science/asagiconv) in a pre-processing step it is also possible to create a netcdf file containing the velocity model directly from the Community Velocity Model (CVM-H).

For further information, the use of asagiconv and asagi and its compilation, please see: <br>
[ASAGI docu](http://www.seissol.org/sites/default/files/asagi.pdf).