# Discovery Cluster Partitions 

* [General Purpose Partitions](#general-purpose-partitions)
* [Dedicated Access Partitions](#dedicated-access-partitions) 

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

|  **Partition Name**          |   **Machines** |  **Name Range**   |  **IP Range**  | **CPUs per Machine** |  **RAM**  | **CPU** |  
| :------ | :------: | :-------- | :------|:---:|:---:|:------|
|  *ioannidis* |  8 | `c[3096-3103]` |10.100.9.162-10.100.9.169  | 40| 128GB| Intel Xeon CPU E5-2680v2 2.8GHz |
| | 8 | `c[3120-3127]`|10.100.9.77-10.100.9.84| 56| 500GB| Intel Xeon CPU E5-2680v4 2.8GHz|
|  *danabrooks* |  1 | `c[4021]` |10.100.9.162-10.100.9.169  | 96| 256GB| Intel Xeon CPU E7-4830v3 2.8GHz |