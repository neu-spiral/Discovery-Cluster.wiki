# Disk Storage

* [Home Directory](#home-directories)
* [Scratch Directory](#scratch-directory)
  *  [Creating a Directory](#creating-a-directory)
  *  [Scratch Properties](#scratch-properties)
* [Temporary Folder](#temporary-folder)

## Home Directory

Each account is associated with a `/home` directory. The `/home` directory is intended for storing executables and small persistent files (e.g. general config files, source code, etc.). The directories under `/home` are backed up, so that their contents can be recovered in case of hardware failure. On account of this, they are (a) slow to access and (b) their use is limited to a quota 100Gb per user. **NEVER launch a job from your `/home` directory. In accordance with cluster policies, jobs launched from `/home` will be terminated without notice.**

## Scratch Directory
ALWAYS launch submitted jobs from `/scratch`: **all disk I/O your jobs execute should be on `/scratch`, not your home folder.** `/scratch` is a 1+ PB parallel file server which is globally accessible from all machines. Every user should create a subdirectory on `/scratch` and direct the output of their programs to this directory. 

### Creating A Directory
A `/scratch` directory should have been created for you when your account was created. For example, if your login name is `john`, then your `/scratch` directory would be named `/scratch/john`. You can accessing by typing
```
cd /scratch/`whoami`
```
Note that `whoami` is a command that returns your user id. 

If a directory has not been automatically created on `/scratch` for you, reach out to the research computing staff via [email or the service portal](getting-help#service-portal) and ask them to create one for you ASAP.

### Scratch Properties
`/scratch` directory has the following properties:
* It is for high-speed temporary file access. So, compared to your `/home` directory, it is a better location to store large datasets and less likely to suffer from failures on delays.
* It is NOT backed up. So, after running your jobs, transfer your data from `/scratch` to another resource (e.g. personal/group file server) as soon as possible. 
* While there is no limit on the amount of data you may store temporarily on `/scratch`, data removal may be required if the system reaches critically-full levels. RCC has approved the implementation of purge policies for `/scratch`. Once implemented, old files (approximately older than 3 months) will be removed automatically. Prior notice will be provided. 

Note that access to `/scratch` is sometimes lost when accessed from the gateway (`login.discovery`). The recommended thing to do is (a) reserve a node in [interactive mode](interactive-mode), and (b) then access anything in `/scratch`.

## Temporary Folder

For even faster I/O, you can also use the `/tmp/` folder in each compute node. This is local: it is not accessible from compute nodes other than the machine that you are presently logged into. It is also about 400-500GB, and cannot be used to store larger datasets. 
