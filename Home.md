# Discovery Cluster

* [Overview](#overview)
* [Main Topics](#main-topics)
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