SeisSol can be tuned with several environment variables:

# Output

The wave field and fault output use the [XdmfWriter](https://github.com/TUM-I5/XdmfWriter). Tuning variables for the [XdmfWriter](https://github.com/TUM-I5/XdmfWriter) are listed in the corresponding [wiki](https://github.com/TUM-I5/XdmfWriter/wiki).

# Checkpointing

* **SEISSOL_CHECKPOINT_BLOCK_SIZE** Optimize the checkpoints for a specific file system block size. Set to 1 to disable the optimization. (default: 1, MPI-IO and HDF5 back-end only)
* **SEISSOL_CHECKPOINT_ROMIO_CB_READ** If set, the ``romio_cb_read`` in the MPI info object when opening the file. (default: no value, MPI-IO and HDF5 back-end only)
* **SEISSOL_CHECKPOINT_ROMIO_CB_WRITE** See _SEISSOL_CHECKPOINT_ROMIO_CB_READ_