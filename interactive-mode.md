# Interactive Mode



## Using `srun`
If you prefer to run a job interactively, you may request a session on a compute node.  To do this, you need to 
1. **[Step 1](#step-1):** Find an idle machine.
2.  **[Step 2](#step-2):** Ask for it to be allocated to you via `srun`.
3. **[Step 3](#step-3):** Finally, release it back to the common pool.

Each of these steps are described in detail below.

### Step 1

To find a machine, you first find a partition (i.e., group of machines) that contains an idle machine by typing

```shell
sinfo | grep idle
```

which will print something like:

```
test          up    1:00:00      3   idle c[0096-0097,0139]
infiniband    up 1-00:00:00     61   idle c[1064-1066,1068,1070-1105,1107-1127]
phi           up 1-00:00:00      4   idle c[2196,2200-2201,2203]
ioannidis     up   infinite     15   idle c[3097-3103,3120-3127]
(...)
```
This indicates that, e.g., the partition `test` contains 3 idle machines. 

### Step 2

Once you know a partition contains idle machines,  you can reserve one by typing
```
srun --pty --export=ALL --tasks-per-node 1 --nodes 1 --mem=10Gb --time=00:30:00 /bin/bash

```
This command would allocate 1 core on 1 node, 10Gb of memory, and the reservation would be held for 30 minutes. Given that there is indeed an idle machine in this cluster, you should see something like
  
```
srun: job 1401592 has been allocated resources
```
where the number identifies the job allocated to you.  To see the machine that has been given to you, type 
```
squeue -u $USER
 ```
which should give you something like:
```
1401592      test     bash used_id  R       2:40      1 c0139
```
This indicates that the machine allocated to you is `c0139`, which is indeed one of the machines in partition `test`.

**Note: srun automatically logs you on to the compute node. There is **_no_** need to additionally ssh to the node.**

**Note: Since it is very easy to misuse salloc, it is now recommended that all users launch interactive sessions using `srun`.**



### Step 3
Once you are done, you can  exit by typing  `exit` or pressing `Ctr-D`. After exiting you should no longer see the allocated bash job. 


> **Tip.** At any time, you can see all compute nodes you have reserved by typing:
> `squeue -u $USER`. 



> **Tip.** Short names (i.e., aliases) for the above `scancel` and  `squeue` commands are provided in the 
> default `.bashrc` file, provided [here](bashrc-spark-localmode). Installing this file will allow you to call these 
> commands faster (e.g., `scancel` is the same as `sc`).

