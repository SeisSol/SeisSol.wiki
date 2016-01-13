To set up a SeisSol run, you need to do the following steps (assuming, your are in the root directory of the code repository):

* Create the launch directory:

        mkdir launch_SeisSol

* Copy all executables to the launch directory:

        cp build/SeisSol* launch_SeisSol/

* Write path to the Maple directory to a file called `DGPATH`:

        echo $PWD/Maple/ > launch_SeisSol/DGPATH

* Copy the Matrix directory to the launch directory:

        cp preprocessing/matrices/*.xml launch_SeisSol/

* Create your [[parameter file]]
* Copy any additional input files referenced in the parameter file to your launch directory
* Create symbolic links to the mesh file(s) in your launch directory
* Make sure output and checkpoint directories exist