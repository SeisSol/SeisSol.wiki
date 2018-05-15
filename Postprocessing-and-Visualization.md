To visualize the output of SeisSol, you can use ParaView with parallel rendering servers to distribute the workload.
This chapter documents how to achieve this on the SuperMUC cluster. For other clusters, the approach might be similar.

# A. Connect to the VPN network of LRZ
If you are a student or scientific researcher at TUM you should already have access to the LRZ VPN. See https://www.lrz.de/services/netz/mobil/vpn/ for details on how to establish a VPN connection from your device.

# B. Connect to one of the computer pools of the chair Informatics 5
In order to get a static IP address you should login to one of the computers of the chair via ssh:
```
ssh -l username hpcsccs5.sccs.ws.lrz.de
 ```
Of course you must have access to it, so please contact one of the employees at the chair if this isn't the case.

# C. Login to SuperMUC
Everything is now setup to connect to the SuperMUC via
```
ssh -Y hw.supermuc.lrz.de -l username
```
Again, if you don't have access please see https://www.lrz.de/services/compute/supermuc/access_and_login/ for support.

D. Start a Job to run several pvserver threads
To start the pvserver processes on the cluster use a jobscript to specify all the parameters. Here is an example how this can look like (save as start_paraview.sh):
```
#!/bin/bash
##
## optional: energy policy tags
##
# DO NOT USE environment = COPY_ALL
#@ job_type = MPICH
#@ class = test
#@ node = 2
### schedule the job to exactly 1 island 
#########(more than one will fail)
#@ island_count=1
#@ tasks_per_node = 28
#@ wall_clock_limit = 0:30:00
#@ job_name = paraview
#@ network.MPI = sn_all,not_shared,us
#@ initialdir = $(home)/viz
#@ output = job.$(schedd_host).$(jobid).out
#@ error =  job.$(schedd_host).$(jobid).err
#@ queue
. /etc/profile
. /etc/profile.d/modules.sh
#setup of environment
module unload mpi.ibm
module load mpi.intel paraview/5.2.0_mesa
mpiexec -n 56 pvserver --use-offscreen-rendering
```
Important is to use a paraview version that has been built with MPI and MESA support, because usually the compute nodes in the cluster don't have a graphics hardware and we want to use it in parallel. See https://www.paraview.org/Wiki/Setting_up_a_ParaView_Server for more information.

The script can be submitted via
```
llsubmit start_paraview.sh
```
You then have to wait a moment and check for the pvservers to be ready to connect.
```
tail -f job.srv23ib.831086.out
```
Please replace the job name by the one you got when you submitted the job.

If you can see something like
```
Waiting for client...
Connection URL: cs://i20r01c02s09:11111
Accepting connection(s): i20r01c02s09:11111
```
your pvserver is up and running and ready to connect.
Check your running job with `llu``to get the complete ID of the leading compute node your job is running on, e.g. `i20r01c02s09ib`.

# D. Setup remote visualization
If you have already used remote visualization of LRZ you can find a file `.vis_job.ll` in your home directory. Open it and modify it to use Intel MPI. It should look like this:
```
#!/bin/bash
#### job_type = parallel
#@ job_type = MPICH
#@ class = vis
#@ node = 1
#@ tasks_per_node=28
#@ wall_clock_limit = 2:00:00
#@ network.MPI = sn_all,not_shared,us
#@ notification=never
#@ node_usage = not_shared
#@ island_count=1,1
#@ node_topology=island
#@ initialdir = .
#@ output = vncjob.$(schedd_host).$(jobid).out
#@ error = vncjob.$(schedd_host).$(jobid).err
#@ energy_policy_tag = testtag
#@ minimize_time_to_solution = yes
#@ notification=never
#@ node_resources = ConsumableMemory(16GB)
#@ queue
. /etc/profile . /etc/profile.d/modules.sh
hostname
/opt/TurboVNC/bin/vncserver -geometry 1280x900 
sleep 48h
```
Submit the job with `llsubmit .vis_job.ll`.
Open a new terminal, connect to the computer of the chair like in section B but use X-forwarding and data compression:
```
ssh -X -C -l username hpcsccs5.sccs.ws.lrz.de 
```

Use `cat vncjob.srv23ib.831117.err` and look for something like this:
```
Desktop 'TurboVNC: vis01:2 (username)' started on display vis01:2
```
This tells you which node and which display you have to use for connecting with your VNC viewer. Start the VNC viewer with 
```
vncviewer -via username@hw.supermuc.lrz.de vis01:2
```
Now you have a nice GUI on the visualization node. Open a Terminal and load the right modules:
```
module rm poe mpi.ibm
module load mpi.intel paraview/5.2.0
unset I_MPI_DEVICE
```
Start the paraview client with `vglrun paraview`.
Klick on `connect` and enter a new server. The host must be the leading compute node from above, in this example it is `i20r01c02s09ib`. The port is `11111`. When you hit the connect button in the menu, you should have access to all the resources you asked you in your job script and are ready to open your data.


