# Known Issues

## Installation

* **The SCons configuration step fails, although all dependencies are installed and all variables are correct.**  
  SCons maintains a cache in the root directory. When you build different version of SeisSol or your environment changes (e.g. compiler update), the cache might not be evicted correctly. You can use the option `--config=force` in when running SCons or delete the hidden cache folder `.sconf_temp` in SeisSol root directory.