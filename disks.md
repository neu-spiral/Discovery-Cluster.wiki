# Disk Storage

* [Home directories](#home-directories)
* [Scratch](#scratch)
* [Temporary Folder](#temporary-folder)
* [Additional Information](#additional-information)

## Home Directory

Each account is associated with a `/home` directory. The `/home` directories are intended for storing executables and small persistent files (e.g. general config files, source code, etc). These directories under `/home` are backed up, so that their contents can be recovered in case of hardware failure. On account of this, they are (a) slow to access and (b) their use is limited to a quota 100Gb per user. NEVER launch a job from your `/home` directory. In accordance with cluster policies, jobs launched from `/home` will be terminated without notice.

## Scratch Directories
Always launch submitted jobs from `/scratch`. `/scratch` is a 1+ PB parallel file server which is globally accessible from all machines. Every user should create a subdirectory on `/scratch` and direct the output of your programs to this directory. To create a `/scratch` directory, you may use the command: 
```
mkdir /scratch/`whoami`
```
For example, if your login name is john, then your `/scratch` directory would be named `/scratch/john`. 

`/scratch` directory has the following properties:
* It is for high-speed temporary file access. So, it is also a good location to store large datasets and less likely to suffer from failures on delays compared to your `/home` directory.
* It is NOT backed up. So, after running your jobs, transfer your data from `/scratch` to another resource (e.g. personal/group file server) as soon as possible. 
* While there is no limit on the amount of data you may store temporarily on `/scratch`, data removal may be required if the system reaches critically-full levels. RCC has approved the implementation of purge policies for `/scratch`. Once implemented, old files (approximately older than 3 months) will be removed automatically. Prior notice will be provided. 

Note that access to `/scratch` is sometimes lost when accessed from the gateway (`login.discovery`). The recommended thing to do is (a) reserve a node in [interactive mode](interactive-mode), and (b) then access anything in `/scratch`.

## Temporary Folder

For even faster I/O, you can also use the `/tmp/` folder in each compute node. This is local: it is not accessible from other compute nodes other than the machine that you are presently logged into. It is also about  400-500GB, and cannot be used to store larger datasets. 


## Additional information

More information on hard disk I/O and on different storage options on the discovery cluster can be found [here](http://www.northeastern.edu/rc/?page_id=22). Information on how to use the `/tmp/` folder can be found [here](http://www.northeastern.edu/rc/?page_id=18#serialjobs).
