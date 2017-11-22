# Discovery Cluster Partitions 

* [General Purpose Partitions](#general-purpose-partitions)
* [Dedicated Access Partitions](#dedicated-access-partitions) 

## General Purpose Partitions

Information on Discovery Cluster partitions can be found [here](http://www.northestern.edu/rc/?page_id=14). Current usage and node availability can be displayed by typing `sinfo`. A summary of a few commonly used partitions is below:



|  **Partition Name**          |   **Machines** |  **Name Range**   |  **IP Range**  | **CPUs per Machine** |  **RAM**  | **CPU** |  
| :------ | :------: | :--------: | :------:|:---:|:---:|:------|
| *ser-par-10g* | 59|`compute-0-001` to `compute-0-003` and `compute-0-008` to `compute-0-063` | 10.100.8.41-10.100.8.43 and 10.100.8.48-10.100.8.103|? | 128GB |?|
|  *ser-par-10g-2* |  29 | `compute-0-066` to `compute-0-095`| 10.100.8.234-10.100.9.29 | 40| 64GB| Intel Xeon CPU E5-2680 2.8GHz|
| *ser-par-10g-3*|48| `compute-0-096` to `compute-0-143`|10.100.9.53-10.100.9.100|40|128GB|Intel Xeon CPU E5-2680 2.8GHz|
| *ser-par-10g-4*|184| `compute-0-144` to `compute-0-327`|10.100.10.47-10.100.10.230|48|128GB|Intel Xeon CPU E5-2690 v3 2.6GHz|

## Dedicated Access Partitions

Several partitions are owned by ECE faculty, and access to them is restricted: their use is permitted only after obtaining explicit access from the respective owners. Information on these partitions can be found below:

|  **Partition Name**          |   **Machines** |  **Name Range**   |  **IP Range**  | **CPUs per Machine** |  **RAM**  | **CPU** |  
| :------ | :------: | :-------- | :------|:---:|:---:|:------|
|  *ioannidis* |  8 | `compute-3-096` to `compute-3-103` |10.100.9.162-10.100.9.169  | 40| 128GB| Intel Xeon CPU E5-2680 2.8GHz |
| *ioannidis2*| 8 | `compute-3-120` to `compute-3-127`|10.100.9.77-10.100.9.84| 56| 500GB| Intel Xeon CPU E5-2680 2.8GHz|
| *danabrooks*| 1 | `compute-4-021` | 10.100.9.182| 96| 256GB| Intel Xeon CPU E7-4830 2.1 GHz|