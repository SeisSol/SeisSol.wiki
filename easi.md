# Introduction

easi is a library for the Easy Initialization of model parameters in three (or less) dimensional domains.
For compiling it with SeisSol switch to the easi branch (git checkout easi) and make sure that you have the latest version of all submodules (git submodule update).
The compilation requires cmake and gcc (for example on supermuc:module load cmake gcc)

# Easi Documentation

A general description of easi can be found on the README:  
https://github.com/SeisSol/easi

A detailed description of all easi component can be found in the wiki:  
https://github.com/SeisSol/easi/wiki


# Debugging easi script

Most easi components return easy to track error, for example  
`test.yaml: yaml-cpp: error at line 6, column 9: illegal map value`  
Yet implajit function map are more complex to debug. The following example:  
`27.1: syntax error, unexpected '}', expecting ;`  
indicates that an error occur in the 27th line of the function, but does not indicate which file and which function.  
Hopefully this will be improved in the future.
