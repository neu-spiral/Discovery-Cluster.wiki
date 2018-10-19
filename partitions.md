# Discovery Cluster Partitions 

* [General Purpose Partitions](#general-purpose-partitions)
* [Dedicated Access Partitions](#dedicated-access-partitions) 
* [All Node Information](#all-node-information)
* [Use Specific Nodes in Batch Mode](#use-specific-nodes-in-batch-mode) 

## General Purpose Partitions

Information on Discovery Cluster partitions can be found [here](https://its.northeastern.edu/researchcomputing/). Current usage and node availability can be displayed by typing `sinfo`. We can find the name range in the Nodelist. A summary of a few commonly used partitions is below:



|  **Partition Name**          |   **Old Name** | 
| :------ | :------: | 
| *general* | ser-par-10g-2,  ser-par-10g-3, ser-par-10g-4,  ht-10g, largemem-10g, interactive-10g|

Current Node Configurations Available:

|  **CPU**       |   **Frequency** |  **Core Number**    | **Memory Available** |  
| :------ | :------: | :--------: |:------|
| *Dual Intel Xeon E5-2650* | 2.00GHz | 16 | 128GB|
| *Dual Intel Xeon E5-2680 v2* | 2.80GHz | 20 | 128GB|
| *Dual Intel Xeon E5-2690 v3* | 2.60GHz | 24 | 128GB|




## Dedicated Access Partitions

Several partitions are owned by ECE faculty, and access to them is restricted: their use is permitted only after obtaining explicit access from the respective owners. Information on these partitions can be found below:

|  **Partition Name**          |   **Machines** |  **Name Range**   |  **Old Name**  | **CPUs per Machine** |  **RAM**  | **CPU** |  
| :------ | :------: | :-------- | :------|:---:|:---:|:------|
|  *ioannidis* |  8 | `c[3096-3103]` |ioannidis1  | 40| 128GB| Intel Xeon CPU E5-2680v2 2.8GHz |
| | 8 | `c[3120-3127]`|ioannidis2 | 56| 500GB| Intel Xeon CPU E5-2680v4 2.8GHz|
|  *danabrooks* |  1 | `c[4021]` |10.100.9.162-10.100.9.169  | 96| 256GB| Intel Xeon CPU E7-4830v3 2.8GHz |

## All Node Information
```
grep Feature /shared/centos7/etc/slurm/nodes.conf 
```
  
This command will returns all the nodes cpu information.

## Use Specific Nodes in Batch Mode

There are many different CPU configurations in a partition, The following command is an example for how to use a specific kind of nodes:

If you want to use old ioannidis1 node, you can do:
```
#SBATCH --partition=ioannidis
#SBATCH --constraint=E5-2680v2@2.80GHz
```