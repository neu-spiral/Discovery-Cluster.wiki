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
debug         up      20:00    559   idle c[0096-0098,0110-0115,0117-0125,0129-0140,0144-0155,0172-0175,0177,0183-0188,0194-0195,0210-0217,0220-0229,0231-0240,0242-0248,0250-0256,0259-0269,0287,0289-0294,0298,0301-0311,0318-0327,0380-0386,0397-0402,0410-0493,0495-0605,0607-0711,0728-0759,1064-1075,1078-1094,1096-1097,1100,1102-1106,1108-1111,1113,1116-1122],d[0004,0029-0040,0044-0051,0059,0077,0081,0093,0101,0104,0118]
express       up    1:00:00    559   idle c[0096-0098,0110-0115,0117-0125,0129-0140,0144-0155,0172-0175,0177,0183-0188,0194-0195,0210-0217,0220-0229,0231-0240,0242-0248,0250-0256,0259-0269,0287,0289-0294,0298,0301-0311,0318-0327,0380-0386,0397-0402,0410-0493,0495-0605,0607-0711,0728-0759,1064-1075,1078-1094,1096-1097,1100,1102-1106,1108-1111,1113,1116-1122],d[0004,0029-0040,0044-0051,0059,0077,0081,0093,0101,0104,0118]
short*        up 1-00:00:00    517   idle c[0172-0175,0177,0183-0188,0194-0195,0210-0217,0220-0229,0231-0240,0242-0248,0250-0256,0259-0269,0287,0289-0294,0298,0301-0311,0318-0327,0380-0386,0397-0402,0410-0493,0495-0605,0607-0711,0728-0759,1064-1075,1078-1094,1096-1097,1100,1102-1106,1108-1111,1113,1116-1122],d[0004,0029-0040,0044-0051,0059,0077,0081,0093,0101,0104,0118]
long          up 5-00:00:00    255   idle c[0565-0605,0607-0711,0728-0759,1064-1075,1078-1094,1096-1097,1100,1102-1106,1108-1111,1113,1116-1122],d[0004,0029-0040,0044-0051,0059,0077,0081,0093,0101,0104,0118]
large         up    6:00:00    456   idle c[0265-0269,0287,0289-0294,0298,0301-0311,0318-0327,0380-0386,0397-0402,0410-0493,0495-0605,0607-0711,0728-0759,1064-1075,1078-1094,1096-1097,1100,1102-1106,1108-1111,1113,1116-1122],d[0004,0029-0040,0044-0051,0059,0077,0081,0093,0101,0104,0118]
gpu           up    8:00:00     27   idle c[2181-2187,2191-2192,2195],d[1001-1002,1004-1005,1007-1008,1010-1017,1022-1024]
multigpu      up 1-00:00:00     27   idle c[2181-2187,2191-2192,2195],d[1001-1002,1004-1005,1007-1008,1010-1017,1022-1024]
(...)
```
This indicates that, e.g., the partition `short` contains 517 idle machines. 

### Step 2: Reserving and Connecting to a Compute Node

Once you know a partition that contains idle machines,  you can connect to one of these machines by typing
```
srun --pty --export=ALL --partition short --tasks-per-node 1 --nodes 1 --mem=10Gb --time=00:30:00 /bin/bash

```
This command would allocate 1 core on 1 node from the `short` partition, reserving 10Gb of memory, and the reservation would be held for 30 minutes. Given that there is indeed an idle machine in this cluster, your command prompt should look like:
```
[username@c0091 ~]
```
This indicates that you are connected to machine `c0091`. If you do not specify a partition, `short` will be used by default. 

You can also confirm that this allocation has occurred via `squeue`. To see the machine that has been given to you, type 
```
squeue -u $USER
 ```
which should give you something like:
```
1401619   short     bash sioannid  R       4:02      1 c0091
```
This indicates that the machine allocated to you is `c0139`, which is indeed one of the machines in partition `short`.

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
srun --pty --export=ALL --partition short --nodes 1 --exclusive --mem=10Gb --time=00:30:00 /bin/bash

```
** You should avoid doing this. ** If you intend to use all CPUs in a node, you are probably trying to do something that is better done in [batch-mode](batch-mode).

If you wish to login to a specific node, you can use the `--nodelist` or `-w` command line argument (you still need to specify a partition when doing so).

Most command line arguments used in [sbatch](batch-mode) also work on `srun` and vice-versa, so `srun` can be further customized as necessary.