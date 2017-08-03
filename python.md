### Include Python Module
When you login in the discover cluster, the command 
```
module list
``` 
will show you the currently loaded module files, if there is no python module, you can execute:
```
module load python-2.7.5
```
If you use the command as below:
```
module avail
```
You can find all the available modules, we can find there are three python modules:

```
python-2.7.5
python-3.3.2
python-3.5.2
``` 
are available, you can choose one module to load.
You can also do the setting as in [bashrc](Bashrc-spark-localmode) file

### Launch the python interpreter and run python script
 you can launch python interpreter by typing “python” run a python script by typing "python myprogram.py" for example:
```
python main.py
```

The scheduler on Discovery Cluster is SLURM. Please do not run anything on the login nodes (discovery2.neu.edu and discovery4.neu.edu) other than rsync (preferred) or sftp. It is against usage policy that you agreed to when you obtained the cluster account. For all other work get interactive nodes or submit batch jobs.
I will explain how to submit an interactive job
### Interactive jobs
First reserve an interactive node 
```
salloc -N 1 -p ser-par-10g-4
#-N, --nodes=N     number of nodes on which to run (N = min[-max])
 #-p, --partition=partition   partition requested

```
```
squeue -u guo.yu(Username)
2848961 ser-par-1     bash   guo.yu  R      18:02      1 compute-0-156
```
```
ssh compute-0-156
[guo.yu@compute-0-156 ~]$
```
Now you can cd to the folder path and use the command
```
python main.py     #main.py is a python file
```
 to run the python script

### Batch Jobs
if you want to submit batch jobs, first you should load the module 
```
module load slurm-14.11.8
```
If you want to know more examples about how to submit batch jobs, please refer **[batch mode](batch-mode)**

* Python Resources:
   * http: //https://docs.python.org/2.0/tut/tut.html
 
