SeisSol can be tuned with several environment variables:

# Output

The wave field and fault output use the [XdmfWriter](https://github.com/TUM-I5/XdmfWriter). Tuning variables for the [XdmfWriter](https://github.com/TUM-I5/XdmfWriter) are listed in the corresponding [wiki](https://github.com/TUM-I5/XdmfWriter/wiki).

## Asynchronous Output
In addition to the variables in SeisSol, the [ASYNC](https://github.com/TUM-I5/ASYNC) library provides some tuning variables listed in the [wiki](https://github.com/TUM-I5/ASYNC/wiki).

# Checkpointing

* **SEISSOL_CHECKPOINT_BLOCK_SIZE** Optimize the checkpoints for a specific file system block size. Set to 1 to disable the optimization. Set to -1 for auto-detection with the SIONlib back-end. (default: 1 (MPI-IO, HDF5) or -1 (SIONlib), MPI-IO, HDF5, SIONlib back-end only)
* **SEISSOL_CHECKPOINT_ROMIO_CB_READ** If set, the ``romio_cb_read`` in the MPI info object when opening the file. (default: no value, MPI-IO and HDF5 back-end only)
* **SEISSOL_CHECKPOINT_ROMIO_CB_WRITE** See _SEISSOL_CHECKPOINT_ROMIO_CB_READ_
* **SEISSOL_CHECKPOINT_CB_NODES** See _SEISSOL_CHECKPOINT_ROMIO_CB_READ_
* **SEISSOL_CHECKPOINT_ROMIO_DS_READ** See _SEISSOL_CHECKPOINT_ROMIO_CB_READ_
* **SEISSOL_CHECKPOINT_ROMIO_DS_WRITE** See _SEISSOL_CHECKPOINT_ROMIO_CB_READ_
* **SEISSOL_CHECKPOINT_SION_BACKEND** The SIONlib back-end that should be used. Should be either _ansi_ or _posix_. (default: 'ansi', SIONlib back-end only)
* **SEISSOL_CHECKPOINT_SION_NUM_FILES** Number of SIONlib files. (default: 1, SIONlib back-end only)
* **SEISSOL_CHECKPOINT_SION_COLL_SIZE** The collective size in SIONlib. Set to 0 for disabling collective operations. See [SIONlib documentation](https://apps.fz-juelich.de/jsc/sionlib/docu/collective_page.html) for more details. (default: 0, SIONlib back-end only)
* **SEISSOL_CHECKPOINT_SION_COLL_MODE** The collective mode for SIONlib. Should be either _merge_ or _normal_. See [SIONlib documentation](https://apps.fz-juelich.de/jsc/sionlib/docu/collective_page.html) for more details. (default: 'merge', SIONlib back-end only)


# Optimal environment variables on SuperMuc

## phase 2
Add the following lines prior to invoking SeisSol in your batch file:  

export MP_SINGLE_THREAD=no  
export OMP_NUM_THREADS=54  
export KMP_AFFINITY=compact,granularity=thread  
export MP_PE_AFFINITY=no  

There are 28 CPU on 1 core, but we use hyperthreading. 2 threads are used for communications. SeisSol has to be compiled with commThread ='yes'.

## phase 1
Add the following lines prior to invoking SeisSol in your batch file:  
export MP_SINGLE_THREAD=no  
export OMP_NUM_THREADS=16  
export MP_TASK_AFFINITY=core:$OMP_NUM_THREADS  

Hyperthreading is not efficient on this machine. SeisSol has to be compiled without commThread ='yes'.

