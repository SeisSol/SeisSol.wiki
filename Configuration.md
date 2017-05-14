To set up a SeisSol run, you need to do the following steps (assuming, your are in the root directory of the code repository):

1. Create the launch directory:

        mkdir launch_SeisSol

2. Copy all executables to the launch directory:

        cp build/SeisSol* launch_SeisSol/

3. Write path to the Maple directory to a file called `DGPATH`:

        echo $PWD/Maple/ > launch_SeisSol/DGPATH

4. Copy the Matrix description files to the launch directory (only required for the generated kernels version):

        cp preprocessing/matrices/*.xml launch_SeisSol/

5. Create your [[parameter file]]
6. Copy any additional input files referenced in the parameter file (for example file with receiver coordinates) to your launch directory
7. Create symbolic links (ln -s) to the mesh file(s) in your launch directory
8. Make sure output and checkpoint directories exist
9. Optional: set [[environment variables]] for tuning

## Checklist for required files

###Necessary files
* SeisSol executable (compiled on the system where the job will run)
* DGPATH as described in 3.
* matrices as described in 4.
* Parameterfile as described in


###Optional files depending on settings in the parameter file
* receiver files in *.dat format (if nRecordPoints >0 in the parameter file)
* fault receiver files in *dat format (in the parameter file)