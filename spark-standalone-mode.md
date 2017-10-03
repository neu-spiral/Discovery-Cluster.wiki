# Launching a Standalone Cluster in Discovery

* [Overview](#overview)
* [Configuration](#configuration)
* [Launching a Cluster](#launching-a-cluster)
  * [Launching a master node](#launching-a-master-node)
  * [Adding workers to your cluster](#adding-workers-to-your-cluster)
  * [Monitoring and terminating your cluster](#monitoring-and-terminating-your-cluster)
* [Submitting Jobs](#submitting-jobs)
  * [Running the `pyspark` shell](#running-the-pyspark-shell)
  * [Running a program with `spark-submit`](#running-a-program-with-spark-submit)  
  * [Running a program using `python`](#running-a-program-using-python)  
* [Additional Resources`](#additional-resources)

## Overview

By launching a standalone cluster, you can run your jobs over multiple machines simultaneously, taking full advantage of the parallelizability of spark. However, the configuration of a standalone cluster requires a bit more effort than in local mode: local mode runs practically "out-of-the-box" in Discovery, while launching a standalone cluster requires installing a few extra scripts. 

The text below describes how to configure your environment in Discovery to launch a cluster, how to launch the cluster, and how to run jobs on it. As in the case of running spark on local mode, please familiarize yourself first with how to reserve a machine through SLURM in **[interactive mode](interactive-mode)** and log in to it. 

> **Tip** In what follows, `$USER` is an environment variable containing your username. Wherever this appears, you may replace this 
> with your username, but you *do not have to do this* (you can cut-and-paste commands that contain it as-is).

> **Tip.** Configuring spark to launch a cluster involving multiple machines is also compatible with running spark in local mode 
> (i.e., you will be able to run spark **both** in local **and** cluster mode if you follow the instructions below).


> **Tip.** You can ssh to discovery and launch a cluster from home, but the master's graphical user interface (GUI) is only accessible when you 
> are logged within Northeastern's university network. If you want to access the web interface from home, 
> you can do so by connecting to NEU through a VPN. Instructions on how to do so 
>can be found [here](vpn).


## Configuration

To be able to launch a standalone cluster on Discovery, you fist need to complete the following preparation steps. It is best to do all three from an [interactive node](interactive-mode) (i.e., after reserving a machine and logging into it), rather than from a gateway. Make sure that you have followed these steps below before you attempt to launch a cluster.

### Create a personal folder under your username in `/gss_gpfs_scratch`.

The first step is to create an empty folder named the same way as your username in `/gss_gpfs_scratch`. You can do so by typing:
```
mkdir /gss_gpfs_scratch/$USER
```
on the command prompt. To confirm that this worked, type
```
ls /gss_gpfs_scratch/
```
You should see a list of folders, including one named after you.

### Copy configuration files and scripts

The second step is to copy the configuration files from '/gss_gpfs_scratch/spark' to your newly created directory. You can do this by typing
```
 cp -r /gss_gpfs_scratch/spark /gss_gpfs_scratch/$USER
```
on the command prompt. To confirm that this worked, type 
```
ls /gss_gpfs_scratch/$USER
```
You should see a directory called `spark`.

### Modify your `.bashrc` file

After your have completed the above two steps, you need to modify your `.bashrc` file. In particular:
* Make sure your `.bashrc` file contains all the commands necessary to run spark in local mode: the corresponding `.bashrc` file can be found [here](https://gitlab.com/DNAL/Computing-Resources/wikis/bashrc-spark-localmode)
* Uncomment the following line in this example `.bashrc` file, right below the line `source spark-config.sh`:
```
source /gss_gpfs_scratch/$USER/spark/conf/spark-env.sh
``` 


## Launching a Cluster

Launching a cluster consists of two steps: launching a master node, and launching workers that connect to this master node. All of the instructions below should be done from an interactive node (i.e., reserve a node in [interactive mode](interactive-mode), `ssh` to it, and launch your master and workers from there).

### Launching a master node

To launch a master node, go to your `spark` directory on `/gss_gpfs_scratch` :
```
cd /gss_gpfs_scratch/$USER/spark/
```
and then type the following command:
```
sbatch spark-master.slurm
```
This will launch a new master node in partition `ser-par-1`. To confirm this, type `squeue -u $USER`; this should show you something like:

|  JOBID   | PARTITION |  NAME   |    USER    |   ST   |    TIME    | NODES| NODELIST(REASON)            |
| :------: | :------: | :------: | :-----:  |  :---: |  :---: | :---:| :---:  |
| 843438 |ser-par-1|      master | userid |  R |      3:16 |     1   |          compute-0-012|

The last column indicates the compute node to which the master has been launched. To further confirm that the master is running, type:
```
traceroute compute-0-012
```
which should show you something like:
```
traceroute to compute-0-012 (10.100.8.52), 30 hops max, 60 byte packets
 1  compute-0-012 (10.100.8.52)  0.190 ms  0.198 ms  0.186 ms
```
The parentheses next to the node name contain the node's IP address. If you within the northeastern network, you can paste the IP address (here, `10.100.8.52`) to your browser along with the port number 8080-that is, paste `10.100.8.52:8080` to the URL field of your browser, with `10.100.8.52` replaced by the IP address of the machine on which you launched the master. If you are within Northeastern's network, you should be able to see something like the image below indicating that the master is ready to receive workers. If you are off-campus, you should use a [VPN](vpn).

---
![master](https://gitlab.com/DNAL/Computing-Resources/uploads/e0ae1ae96b65fe3f591b9c04d605e8c1/master.png)
---


> **Tip.** You can find the ip address of any compute node by typing `traceroute COMPUTE_NODE_NAME`.
 

> **Tip.** You can launch the master on a specific machine (provided it is idle) by typing
> ` sbatch -p PARTITION -w COMPUTE_NODE_NAME spark-master.slurm`, where
> `PARTITION` is the partiton of the machine (e.g., `ser-par-10g-3`), and `COMPUTE_NODE_NAME` is 
> the node's name (e.g., `compute-0-098`). Beware that the web interface may be blocked from some 
> partitions, so it is better to use the default partition (`ser-par-10g`) for master nodes.



> **Tip.** If you are unable to `cd` to your `spark` directory, and are getting a "stale file handle" message, 
> this is happening because you are trying to launch the cluster from a gateway.
> Please reserve a node in [interactive mode](interactive-mode) and launch your cluster from there.


### Adding workers to your cluster

To add workers to your cluster, type (from your `spark` directory):
```
sbatch -N NUM -p PARTITION spark-workers.slurm spark://IPADDRESS:7077
``` 
where:
* `NUM` is the number of workers you want to add, 
* `PARTITION` is the Discovery partition from which compute nodes are to be taken, and
* `IPADDRESS` is the IP address of the master node to which the worker nodes are to attach.

For example, to launch 2 workers from the default partition and to the master node at `compute-0-012`, which has  `10.100.8.52`, run:
```
sbatch -N 2 spark-workers.slurm spark://10.100.8.52:7077
```
You can confirm this succeeded by typing `squeue -u $USER` as above, but also by going to the web interface of the master at  ``10.100.8.52:8080`, which will now look like this:

---
![master_with_two_workers](https://gitlab.com/DNAL/Computing-Resources/uploads/7c716a04b855557bab376fd9734cf57f/master_with_two_workers.png)
---

To add another 9 nodes from partition `ser-par-10g-3` you can type:
```
sbatch -N 9 -p ser-par-10g-3 spark-workers.slurm spark://10.100.8.52:7077
```
which will make the master interface look like this:

---
![master_with_11_workers](https://gitlab.com/DNAL/Computing-Resources/uploads/470d6dd528e39215fefea673a83b2ece/master_with_11_workers.png)
---


> **Tip.** You can see idle compute nodes in different partitions by typing `sinfo`. 
> There is an upper limit (usually 10) of nodes per partition you can use at a time. 


> **Tip.** Not using the default partition for *worker* nodes is generally a good idea. Machines in other partitions are more powerful 
> (have more cores, memory, and faster CPUs). The specifications of different partitions can be found [here](http://nuweb12.neu.edu/rc/?page_id=14).
 

### Monitoring and terminating your cluster

At any point in time, you should be able to see the master  and worker nodes you are running by typing `squeue -q $USER`, which will show you something like this:

|  JOBID   | PARTITION |  NAME   |    USER    |   ST   |    TIME    | NODES| NODELIST(REASON)            |
| :------: | :------: | :------: | :-----:  |  :---: |  :---: | :---:| :---:  |
|  843444  | ser-par-1    |workers   |username  |  R     |     9:39    |   9         |  compute-0-[098,100-107]    |
|  843441  | ser-par-1    |workers   |username  |  R     |    19:15   |  2         |   compute-0-[020-021]           |
|  843438  | ser-par-1    |master     |username  |  R     |     37:57  |   1        |      compute-0-012                 |

The row with name `master` indicates the master node, while rows with name `workers` indicate the compute nodes used as workers. The same information can be found by accessing the web interface of the master, which in this case looks like this:

---
![master_with_11_workers](https://gitlab.com/DNAL/Computing-Resources/uploads/470d6dd528e39215fefea673a83b2ece/master_with_11_workers.png)
---

Again, the IP address of the master can be found through traceroute; the web interface is, by default, at port 8080.

To terminate a cluster, use `scancel`. In particular, in the above example, you would terminate the worker jobs first and then the master job by typing:
```
scancel 843444
scancel 843441
scancel 843438
```
The numbers next to the `scancel` commands are the SLURM job ids, listed in `sinfo`. It would be good to confirm on the web interface that the workers have been terminated before terminating the master.

**WARNING: IT IS EXTREMELY IMPORTANT THAT YOU TERMINATE THE CLUSTER WHEN YOU NO LONGER NEED IT. Compute nodes are a scarce resource; please be responsible and considerate of your colleagues that also need to use the system!!!**










## Submitting Jobs

As in [local mode](spark-local-mode), there are three ways of running Spark jobs on a standalone cluster: either through the `pyspark` interpreter, through `spark-submit`, or directly through `python`. In all three cases, the `master` parameter needs to be set to the master of your standalone cluster. No information on workers needs to be provided. Using `spark-submit` rather than `python` is preferable, as it makes your code more easily portable.

> **Tip.** There is a 24-hour limit on all jobs submitted on discovery. After this limit, all your jobs (as well as the SLURM jobs running
> your master and worker nodes) will automatically terminate.

To run spark as described below you should first (a) reserve a machine in [interactive mode](interactive-mode) and connect to it (b) launch a [master node](#launching-a-master-node)  and connect [worker nodes](#add-workers-to-your-cluster) to it, as described above. The steps below describe how run a *spark client* and connect it to the master node of your cluster. **Never** run spark in local *or* standalone mode from a gateway. All instructions below presume that you have completed first steps (a) and (b). In all cases, the client you run will have its own [GUI](spark#spark-gui), which you can use to monitor the progress of the task. 


### Running  the `pyspark` shell

To run the `pyspark` interpreter and connect it to a standalone cluster that you have launched, type
```
pyspark --master spark://MASTER_IP:7077
```
where `MASTER_IP` is the IP address of the master node. As in local mode, this will create a `SparkContext` called  `sc` that you can evoke in the interpreter.  You can exit the interpreter by typing `Ctrl-D`.


### Running a program with `spark-submit`

To run a program with `spark-submit`, from an [interactive node](interactive-mode), type
```
spark-submit --master spark://MASTER_IP:7077 myprogram.py [arguments]
``` 
where `MASTER_IP` is the IP address of the master node, and `[arguments]` are any arguments that you wish to pass to `myprogram.py`. 
Program `myprogram.py` must import `pyspark` and create a `SparkContext` to use spark functionalities, but *does not need to specify a master when doing so*.

For example, consider program `WordCounter.py`:
```python
import sys
from pyspark import SparkContext

if __name__ == '__main__':
    sc = SparkContext(appName='WordCount')
    lines = sc.textFile(sys.argv[1])
  
    lines.flatMap(lambda s: s.split()) \
         .map(lambda word: (word, 1)) \
         .reduceByKey(lambda x, y: x + y) \
                .sortBy(lambda (x,y):y, ascending=False) \
         .saveAsTextFile(sys.argv[2])                     
``` 
To run it on a cluster whose master has IP address  10.100.8.52, with input the file `WarAndPeace.txt`  and output the file `output.txt`,  we can type (on an interactive node):
```
spark-submit --master spark://10.100.8.52:7077   WordCounter.py WarAndPeace.txt ouput.txt
``` 
The *exact same program* can be run in [local mode](spark-local-mode), using 10 processors, by typing:
```
spark-submit --master local[10]   WordCounter.py WarAndPeace.txt ouput.txt
``` 

### Running a program using `python`

Finally, as in [local mode](spark-local-mode), you can run a program as if it were a regular python program by (a) importing the `pyspark` module in your code, and (b) creating a spark context with the appropriate `master` parameter set to `spark://MASTER_IP:7077`, where `MASTER_IP` is the IP address of your cluster's master. This can either be "hardcoded" in your program, or you can pass it as a command line argument. If you intend to alternate between the local and cluster modes, however, which is often the case when you debug your code, it is preferable to use `spark-submit` instead. 



## Additional Resources

* [Cluster Mode Overview](http://spark.apache.org/docs/latest/cluster-overview.html)
* [Glossary](http://spark.apache.org/docs/latest/cluster-overview.html#glossary) (workers, driver, master, etc., explained) 
* [Spark Standalone Mode](http://spark.apache.org/docs/latest/spark-standalone.html)
* [Application Submission Guide](http://spark.apache.org/docs/latest/submitting-applications.html)
* [Additional information](http://spark.apache.org/docs/latest/programming-guide.html#using-the-shell) on the `pyspark` shell 
* Reserving a node in [interactive mode](interactive-mode) on Discovery
* Running Spark in [local mode](spark-local-mode) on Discovery


## Links
[Back](spark) to the Spark page
