# Best Practices

* [Do NOT Run Jobs on the Gateways!!!](#do-not-run-jubs-on-the-gateways!!!)
* [Home Directories and Alternatives](#home-directories-and-alternatives)
* [Aliases](#aliases)

## Do NOT Run Jobs on the Gateways!!!

 **Never** run jobs on the gateways (`discovery2`,`discovery4`). Always either reserve an interactive node, or submit your jobs through batch scripts, as described below.

## Home directories and alternatives

 Home directories under `/home/` are backed up, so that their contents can be recovered in case of hardware failure. On account of this, they are (a) slow to access and (b) their use is limited to a quota 20GBytes per user. If you are running jobs with heavy disk I/O, you may experience delays or even failures when reading and writing to your home directories. 

A better alternative is to use the `/gss_gpfs_scratch/` folder: this is globally accessible from all machines, does not have a quota limit, and is much faster than home directories. It is less likely to suffer from failures on delays if you are running jobs with high disk I/O. To use this, create a folder under  `/gss_gpfs_scratch/` named after your user name (`$USER`), and direct the output of your programs to this directory. This is also a good location to store large datasets that do not fit in your home directory.

For even faster I/O, you can also use the `/tmp/` folder in each compute node. This is local: it is not accessible from other compute nodes other than the machine that you are presently logged into. It is also about  400-500GB, and cannot be used to store larger datasets. 

More information on hard disk I/O and on different storage options on the discovery cluster can be found [here](http://www.northeastern.edu/rc/?page_id=22). Information on how to use the `/tmp/` folder can be found [here](http://www.northeastern.edu/rc/?page_id=18#serialjobs).

## Access to Scratch

Access to `/gss_gpfs_scratch` is sometimes lost when accessed from a gateway (`discovery1` or `discovery2`). The recommended thing to do is (a) reserve a node in [interactive mode](interactive-mode), and (b) then access anything in `/gss_gpfs_scratch`.


## Aliases

You'll soon realize you need to write the same commands over and over while using discovery cluster. Defining aliases for such commands can speed up your workflow. You need to define aliases in your `~/.bashrc` file. Structure looks like this:
```bash
alias aliasname='commands'
```
So whenever you call `aliasname`, `commands` will be executed. Some useful examples are:
```bash
alias sq="squeue -l -u ($username)"
alias si="sinfo -Nle"
```   
More examples of useful aliases can be found in this [.bashrc file example](bashrc-spark-localmode). 
