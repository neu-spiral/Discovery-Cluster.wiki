# Getting Started

* [Getting an Account](#getting-an-account)
* [Connecting Remotely](#connecting-remotely)
* [Operating System](#Operating-System)
* [Transferring Files](#Transferring-Files)

## Getting an Account

To get an account on the discovery cluster, you need to fill out the form provided [here](http://nuweb12.neu.edu/rc/?page_id=20). If you are a student, give your advisor/course instructor as a sponsor. If your advisor's group owns a partition on this cluster, you can also use this form to request access to it.

## Connecting Remotely

Once you have gotten an account, you can connect to the discovery cluster using `ssh` from a Linux-like environment, e.g., by executing the command: 

```
ssh myNEUid@discovery2.neu.edu 
```

where `myNEUid` is your myNEU id (not your ECE id). This will connect you to gateway `discovery2`. An other gateway you can use is `discovery4`. 

The secure shell `ssh` comes preinstalled with all Unix-like and Mac systems. If you are using a Windows machine, you can use an `ssh` client like [MobaXterm](http://mobaxterm.mobatek.net/) or [putty](http://www.putty.org/). Another solution is to install [Cygwin](https://www.cygwin.com/): this ports to Windows a lot of software and tools found on a Linux distribution, including `ssh`.

# Operating System

The operating system on the cluster is Linux. If you are unfamiliar with Unix-like systems, spend some time looking at the [additional resources](additional-resources), especially this [tutorial](http://www.tutorialspoint.com/unix/index.htm).

# Transferring Files
To transfer files to and from the cluster you can use `scp` or `rsync`. Type `man scp` and `man rsync` for command usage. Additional examples can be found below in the [resources](#additional-resources) section.  For more advanced login instructions see [here](http://nuweb12.neu.edu/rc/?page_id=75). For more information on `ssh`, see [here](http://www.openssh.com/manual.html). 





