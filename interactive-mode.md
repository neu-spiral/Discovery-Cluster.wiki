# Interactive Mode

* [Using `salloc`](#using-salloc)
* [Using `srun`](#using-srun)

## Using `salloc`
To use the discovery cluster in interactive mode, you must reserve a machine exclusively to your own use. To do this, you need to 
1. **[Step 1](#step-1):** Find an idle machine.
2.  **[Step 2](#step-2):** Ask for it to be allocated to you.
3. **[Step 3](#step-3):** Connect to it and use it, and
4. **[Step 4](#step-4):** Finally, release it back to the common pool.

Each of these steps are described in detail below.

### Step 1

To find a machine, you first find a partition (i.e., group of machines) that contains an idle machine by typing

```shell
sinfo | grep idle
```

which will print something like:

```
ser-par-10g*       up 1-00:00:00     56   idle compute-0-[008-063]
parallel-ib        up 1-00:00:00     64   idle compute-1-[064-127]
ser-par-10g-2      up 1-00:00:00     15   idle compute-0-[066,068-070,072,076,087-095]
(...)
```
This indicates that, e.g., the partition `ser-par-10g-2` contains 15 idle machines. 

### Step 2

Once you know a partition contains idle machines,  you can reserve one by typing
```
salloc -N 1 --exclusive -p ser-par-10g-2
```
This command indicates that you are asking SLURM to allocate (`salloc`) 1 machine (`-N 1`) for exclusive use (`--exclusive`) in partition `ser-par-10g-2` (`-p ser-par-10g-2`). Given that there is indeed an idle machine in this cluster, you should see something like
  
```
salloc: Granted job allocation 217744
```
where the number identifies the job allocated to you.  To see the machine that has been given to you, type 
```
squeue -u $USER
 ```
which should give you something like:
```
217744 ser-par-1     bash your_id  R       1:07      1 compute-0-066
```
This indicates that the machine allocated to you is `compute-0-066`, which is indeed one of the machines in partition `ser-par-10g-2`.

> **Tip.**  You can allocate a specific machine directly (provided that it is idle) by using the `-w` command line option.  For example, to directly allocate
> `compute-0-066` you can type:  
```
salloc -N 1 --exclusive -p ser-par-10g-2 -w compute-0-066 
```


### Step 3
From this point on, you can start using this machine for your exclusive use. To do so, connect to it first through `ssh`, i.e., by typing:
```
ssh compute-0-066
```

You can then run jobs you would like to execute on this machine.

### Step 4
Once you are done, you can  exit by typing  `exit` or pressing `Ctr-D`. Finally, you **must** release this machine back to the common pool by typing

```scancel job_id```

Where the `job_id` is the job-id that was provided to you by `salloc` (`217744` in the above example). You can use `squeue` to confirm that the allocation has indeed been cancelled.


> **Tip.** At any time, you can see all compute nodes you have reserved by typing:
> `squeue -u $USER`. 



> **Tip.** Short names (i.e., aliases) for the above  `salloc`, `scancel`, and  `squeue` commands are provided in the 
> default `.bashrc` file, provided [here](bashrc-spark-localmode). Installing this file will allow you to call these 
> commands faster (e.g., `salloc -N 1 --exclusive` is the same as `sa`).

## Using `srun`

An alternative way for reserving an interactive node is via `srun`. This consists of the following three steps

1. Find an idle machine using `sinfo`, as in [Step 1](#step-1) above.
2. Reserve the machine and run an interactive shell on it by typing:
```
srun -N 1 --exclusive -p PARTITION -w WORKER  --pty bash
```
where `PARTITION` is the partition and `WORKER` is the machine (e.g., `compute-3-098`) you wish to reserve.

3. If the allocation succeeds, you should see a new prompt indicating you have connected to the machine you requested. You should also see the allocation by typing `squeue`. Typing `ctrl-D` will terminate the bash session, and also simultaneously release the allocation (no need to use `scancel`).
