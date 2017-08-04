# Discovery Cluster

* [Overview](#overview)
* [Main Topics](#main-topics)
* [Getting an Account](#getting-an-account)
* [Connecting Remotely](#connecting-remotely)
* [Available Software Modules](#available-software-modules)
* [Running Jobs](#running-jobs)
* [Partitions](#partitions)
* [Special Topics](#special-topics)
* [Best Practices](#best-practices)
* [Additional Resources](#additional-resources)

## Overview

The Discovery Cluster is a cluster of machines managed by the [NEU Information Technology Services](http://nuweb12.neu.edu/rc/). The cluster is physically located at the Massachusetts Green High Performance Computing Center ([MGHPCC](http://www.mghpcc.org/)), a state-of-the art computing facility in Holyoke, MA. This document gives an overview of how to obtain an account on the cluster and run jobs on it.

## Main Topics

* [Getting Started](getting-started)
* [Using the Discovery Cluster](using-discovery)
* [Cluster Partitions](partitions)
* [Best Practices](best-practices)

## Special Topics

* [Python](python)
* [Spark](spark)

## Getting an Account

To get an account on the discovery cluster, you need to fill out the form provided [here](http://nuweb12.neu.edu/rc/?page_id=20). If you are a student, give your advisor/course instructor as a sponsor. If your advisor's group owns a partition on this cluster, you can also use this form to request access to it.

## Connecting Remotely

Once you have gotten an account, you can connect to the discovery cluster using `ssh` from a Linux-like environment, e.g., by executing the command: 

```
ssh myNEUid@discovery2.neu.edu 
```

where `myNEUid` is your myNEU id (not your ECE id). This will connect you to gateway `discovery2`. An other gateway you can use is `discovery4`. 

The secure shell `ssh` comes preinstalled with all Unix-like and Mac systems. If you are using a Windows machine, you can use an `ssh` client like [MobaXterm](http://mobaxterm.mobatek.net/) or [putty](http://www.putty.org/). Another solution is to install [Cygwin](https://www.cygwin.com/): this ports to Windows a lot of software and tools found on a Linux distribution, including `ssh`.

To transfer files to and from the cluster you can use `scp` or `rsync`. Type `man scp` and `man rsync` for command usage. Additional examples can be found below in the [resources](#additional-resources) section.  For more advanced login instructions see [here](http://nuweb12.neu.edu/rc/?page_id=75). For more information on `ssh`, see [here](http://www.openssh.com/manual.html). 



The operating system on the cluster is Linux. If you are unfamiliar with Unix-like systems, spend some time looking at the resources at the end of this document, especially this [tutorial](http://www.tutorialspoint.com/unix/index.htm).



## Available Software Modules

Software on the Discovery cluster comes in modules. For example, to use the python module you can execute: 

```
module load python-2.7.5 
```

and python will be available from the command prompt. To see all modules available, type: 

```
module avail 
```

Use `man module`, as well as the information [here](http://nuweb12.neu.edu/rc/?page_id=16) to see information about specific modules.

You can also install programs directly to your home directory in a gateway server (e.g., you can install your own `python` or `spark` distribution if you want). These home directories are shared with compute servers, and any software or data you have stored there will be immediately be available to an interactive job.

If there are some programs that you use often, it makes sense to pre-load the corresponding modules every time you log in to the cluster. You can make this happen by adding these lines to your `.bashrc` file; an example can be found [here](bashrc-spark-localmode).  

## Running Jobs

You should **never run jobs** on the gateways (`discovery2`,`discovery4`). All jobs you run must be executed on one of Discovery's *compute nodes*. To use these machines, you need to first *reserve* them.

Machine reservation and job submission to compute nodes is managed by the Simple Linux Utility for Resource Management (a.k.a. [SLURM](http://slurm.schedmd.com/)). In short, jobs you submit to the cluster can (and must) reserve available resources-in particular, CPU cores-from specific compute nodes. These resources are taken from cluster [partitions](#partitions), namely, groups of machines with similar hardware. 


There are two main ways for submitting jobs to the discovery cluster:
* In **[interactive mode](interactive-mode)**, and 
* in **[batch mode](batch-mode)**. 

Each of these are described in detail in the above links. In [interactive-mode](interactive-mode), you can reserve a compute node, connect to it, and run your jobs interactively, by typing appropriate commands. [Batch mode](batch-mode) allows you to submit and execute scripts non interactively, without logging in to machines first.

A few useful commands:
* `sinfo`: shows the partitions in the cluster and their usage. This is particularly useful to find compute nodes that are idle, and can therefore be used to run your jobs.
* `salloc`: allocates a machine to run jobs in interactive mode, described in detail [here](interactive-mode).
* `sbatch`: runs a slurm script in [batch mode](batch-mode).
* `scancel`: kills running jobs.
* `squeue`: shows all jobs running in the cluster. 


> **Tip** use `squeue -u $USER` where `$USER` is 
> your user id to see only your own jobs. You can use 
> this to find which compute nodes you have currently reserved.


> **Tip.** Useful short names (i.e., aliases) for several of the above SLURM commands are provided in the 
> default  [`.bashrc`](bashrc-spark-localmode) file.

Type, e.g., `man scancel`, `man squeue`, etc., to see more options and usage guidelines. An overview of SLURM can be found [here](http://slurm.schedmd.com/). A detailed description can also be found in the Discovery cluster [website](http://nuweb12.neu.edu/rc/?page_id=18); many computing centers use SLURM as a manager, and also maintain websites containing information on how to use SLURM; though tailored to their own clusters, these can also be useful (see a list in the [resources](#resources) section below. A two-page cheatsheet can be found [here](http://slurm.schedmd.com/pdfs/summary.pdf).

## Partitions

Information on Discovery Cluster partitions can be found [here](http://nuweb12.neu.edu/rc/?page_id=14). Current usage and node availability can be displayed by typing `sinfo`. A summary of a few commonly used partitions is below:



|  **Partition Name**          |   **Machines** |  **Name Range**   |  **IP Range**  | **CPUs per Machine** |  **RAM**  | **CPU** |  
| :------ | :------: | :--------: | :------:|:---:|:---:|:------|
| *ser-par-10g* | 59|`compute-0-001` to `compute-0-003` and `compute-0-008` to `compute-0-063` | 10.100.8.41-10.100.8.43 and 10.100.8.48-10.100.8.103|? | 128GB |?|
|  *ser-par-10g-2* |  29 | `compute-0-066` to `compute-0-095`| 10.100.8.234-10.100.9.29 | 40| 64GB| Intel Xeon CPU E5-2680 2.8GHz|
| *ser-par-10g-3*|48| `compute-0-096` to `compute-0-143`|10.100.9.53-10.100.9.100|40|128GB|Intel Xeon CPU E5-2680 2.8GHz|
| *ser-par-10g-4*|184| `compute-0-144` to `compute-0-327`|10.100.10.47-10.100.10.230|48|128GB|Intel Xeon CPU E5-2690 v3 2.6GHz|

Several partitions are owned by ECE faculty, and access to them is restricted: their use is permitted only after obtaining explicit access from the respective owners. Information on these partitions can be found below:

|  **Partition Name**          |   **Machines** |  **Name Range**   |  **IP Range**  | **CPUs per Machine** |  **RAM**  | **CPU** |  
| :------ | :------: | :-------- | :------|:---:|:---:|:------|
|  *ioannidis* |  8 | `compute-3-096` to `compute-3-103` |10.100.9.162-10.100.9.169  | 40| 128GB| Intel Xeon CPU E5-2680 2.8GHz |
| *ioannidis2*| 8 | `compute-3-120` to `compute-3-127`|10.100.9.77-10.100.9.84| 56| 500GB| Intel Xeon CPU E5-2680 2.8GHz|
| *danabrooks*| 1 | `compute-4-021` | 10.100.9.182| 96| 256GB| Intel Xeon CPU E7-4830 2.1 GHz|
## Special Topics

* Running [Python](python) on the Discovery cluster.
* Running [Spark](spark) on the Discovery cluster.

## Best Practices

### Do not run jobs on the gateways!!!

 **Never** run jobs on the gateways (`discovery2`,`discovery4`). Always either reserve an interactive node, or submit your jobs through batch scripts, as described below.

### Home directories and alternatives

 Home directories under `/home/` are backed up, so that their contents can be recovered in case of hardware failure. On account of this, they are (a) slow to access and (b) their use is limited to a quota 20GBytes per user. If you are running jobs with heavy disk I/O, you may experience delays or even failures when reading and writing to your home directories. 

A better alternative is to use the `/gss_gpfs_scratch/` folder: this is globally accessible from all machines, does not have a quota limit, and is much faster than home directories. It is less likely to suffer from failures on delays if you are running jobs with high disk I/O. To use this, create a folder under  `/gss_gpfs_scratch/` named after your user name (`$USER`), and direct the output of your programs to this directory. This is also a good location to store large datasets that do not fit in your home directory.

For even faster I/O, you can also use the `/tmp/` folder in each compute node. This is local: it is not accessible from other compute nodes other than the machine that you are presently logged into. It is also about  400-500GB, and cannot be used to store larger datasets. 

More information on hard disk I/O and on different storage options on the discovery cluster can be found [here](http://nuweb12.neu.edu/rc/?page_id=22). Information on how to use the `/tmp/` folder can be found [here](http://nuweb12.neu.edu/rc/?page_id=18#serialjobs).

### Aliases

You'll soon realize you need to write the same commands over and over while using discovery cluster. Defining aliases for such commands can speed up your workflow. You need to define aliases in your `~/.bashrc` file. Structure looks like this:
```bash
alias aliasname='commands'
```
So whenever you call `aliasname`, `commands` will be executed. Some useful examples are:
```bash
alias sq="squeue -l -u ($username)"
alias si="sinfo -Nle"
```   
More examples of useful aliases can be found in the [.bashrc file example](bashrc-spark-localmode) . 

## Additional Resources 

* Discovery Cluster [main page](http://nuweb12.neu.edu/rc/?page_id=27)
* [Unix Tutorial](https://www.tutorialspoint.com/unix/): A good tutorial for Unix/Linux beginners.
* [Linux Tutorial](http://nuweb12.neu.edu/rc/wp-content/uploads/2013/08/LinuxTutorial.pdf): A more detailed tutorial for Linux.
* [SSH](http://www.openssh.com/manual.html) manual.
* [SCP](http://www.hypexr.org/linux_scp_help.php) examples, [SCP](https://en.wikipedia.org/wiki/Secure_copy) and [RSYNC](https://en.wikipedia.org/wiki/Rsync) overview.
* [WGET](https://en.wikipedia.org/wiki/Wget) can be used to download a file from the internet directly to the cluster.
* Rather than using `scp` or `rsync` commands, if you plan on maintaining a large piece of code that you write on your machine but execute on the cluster, it is better to use a version control system like [`git`](https://git-scm.com/) to synchronize your two code repositories.
* SLURM [main website](http://slurm.schedmd.com/). See also:
   * [Harvard Odyssey Cluster](https://rc.fas.harvard.edu/resources/documentation/convenient-slurm-commands/)
   * [CECI Cluster](http://www.ceci-hpc.be/slurm_tutorial.html)
   * [HPC2N Cluster](https://www.hpc2n.umu.se/documentation/guides/quick-start)
* Bash and Bash scripts: 
   * http://www.shellscript.sh/ 
   * http://www.tldp.org/LDP/Bash-Beginners-Guide/html/
* Python Resources:
   * http: //https://docs.python.org/2.0/tut/tut.html