# Disk Storage

* [Home directories](#home-directories)
* [Scratch](#scratch)
* [Temporary Folder](#temporary-folder)
* [Additional Information](#additional-information)

## Home directories 

Each account is associated with a `/home` directory. The home directories are intended for storing executables and small persistent files (e.g. general config files, source code, etc). These directories under `/home/` are backed up, so that their contents can be recovered in case of hardware failure. On account of this, they are (a) slow to access and (b) their use is limited to a quota 100Gb per user. NEVER launch a job from your /home directory. In accordance with cluster policies, jobs launched from /home will be terminated without notice.

## Scratch
For very large files, but also when running jobs with heavy disk I/O,  a better alternative to home directories is to use the `/gss_gpfs_scratch/` directory: this is globally accessible from all machines, does not have a quota limit, and is much faster than home directories. It is less likely to suffer from failures on delays if you are running jobs with high disk I/O. To use this, create a folder under  `/gss_gpfs_scratch/` named after your user name (`$USER`), and direct the output of your programs to this directory. This is also a good location to store large datasets that do not fit in your home directory.

Access to `/gss_gpfs_scratch` is sometimes lost when accessed from a gateway (`discovery2` or `discovery4`). The recommended thing to do is (a) reserve a node in [interactive mode](interactive-mode), and (b) then access anything in `/gss_gpfs_scratch`.


## Temporary Folder

For even faster I/O, you can also use the `/tmp/` folder in each compute node. This is local: it is not accessible from other compute nodes other than the machine that you are presently logged into. It is also about  400-500GB, and cannot be used to store larger datasets. 


## Additional information

More information on hard disk I/O and on different storage options on the discovery cluster can be found [here](http://www.northeastern.edu/rc/?page_id=22). Information on how to use the `/tmp/` folder can be found [here](http://www.northeastern.edu/rc/?page_id=18#serialjobs).
