# Discovery Cluster

* [Overview](#overview)
* [Main Topics](#main-topics)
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

* Running [Python](python) on the Discovery cluster.
* Running [Spark](spark) on the Discovery cluster.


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