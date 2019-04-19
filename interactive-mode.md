# Interactive Mode

* [Using `srun`](#using-srun)
  *  [Step 1: Finding a Compute Node](#step-1-finding-a-compute-node)
  *  [Step 2: Reserving and Connecting to a Compute Node](#step-2-reserving-and-connecting-to-a-compute-node)
  *  [Step 3: Terminating Your Session](#step-3-terminating-your-session) 
* [Additional Options](#additional-options)

## Using `srun`
If you prefer to run a job interactively, you may request a session on a compute node.  To do this, you need to 
1. **[Step 1](#step-1-finding-a-compute-node):** Find an idle machine.
2.  **[Step 2](#step-2-reserving-and-connecting-to-a-compute-node):** Ask for it to be allocated to you via `srun`.
3. **[Step 3](#step-3-terminating-your-session):** Finally, release it back to the common pool.

Each of these steps are described in detail below.

### Step 1: Finding a Compute Node

To find a machine, you first find a partition (i.e., group of machines) that contains an idle machine by typing

```shell
sinfo | grep idle
```

which will print something like:

```
general*      up 1-00:00:00      2   idle c[0095,0104]
test          up    1:00:00      3   idle c[0096-0097,0139]
infiniband    up 1-00:00:00     61   idle c[1064-1066,1068,1070-1105,1107-1127]
phi           up 1-00:00:00      4   idle c[2196,2200-2201,2203]
ioannidis     up   infinite     15   idle c[3097-3103,3120-3127]
(...)
```
This indicates that, e.g., the partition `test` contains 3 idle machines. 

### Step 2: Reserving and Connecting to a Compute Node

Once you know a partition that contains idle machines,  you can connect to one of these machines by typing
```
srun --pty --export=ALL --partition general --tasks-per-node 1 --nodes 1 --mem=10Gb --time=00:30:00 /bin/bash

```
This command would allocate 1 core on 1 node from the `general` partition, reserving 10Gb of memory, and the reservation would be held for 30 minutes. Given that there is indeed an idle machine in this cluster, your command prompt should look like:
```
[username@c0091 ~]
```
This indicates that you are connected to machine `c0091`. If you do not specify a partition, `general` will be used by default. 

You can also confirm that this allocation has occurred via `squeue`. To see the machine that has been given to you, type 
```
squeue -u $USER
 ```
which should give you something like:
```
1401619   general     bash sioannid  R       4:02      1 c0091
```
This indicates that the machine allocated to you is `c0139`, which is indeed one of the machines in partition `general`.

> **Tip.** You can connect to a specific machine (e.g., `c0100`) by adding 
> `--nodelist=c0100` or `-w c0100` to your `srun` call. 

### Step 3: Terminating Your Session
Once you are done, you can  exit by typing  `exit` or pressing `Ctr-D`. After exiting you should no longer see the allocated bash job when you type `squeue`, and your prompt should revert to something like:

```
[username@login-01 ~]
```


> **Tip.** At any time, you can see all compute nodes you have reserved by typing:
> `squeue -u $USER`. 



> **Tip.** Short names (i.e., aliases) for the above `scancel` and  `squeue` commands are provided in the 
> default `.bashrc` file, provided [here](bashrc-spark-localmode). Installing this file will allow you to call these 
> commands faster (e.g., `scancel` is the same as `sc`).

## Additional Options

Use the `--nodes 1 --exclusive` option if you want to reserve an entire machine interactively. 
```
srun --pty --export=ALL --partition general --nodes 1 --exclusive --mem=10Gb --time=00:30:00 /bin/bash

```
** You should avoid doing this. ** If you intend to use all CPUs in a node, you are probably trying to do something that is better done in [batch-mode](batch-mode).

If you wish to login to a specific node, you can use the `--nodelist` or `-w` command line argument (you still need to specify a partition when doing so).

Most command line arguments used in [sbatch](batch-mode) also work on `srun` and vice-versa, so `srun` can be further customized as necessary.