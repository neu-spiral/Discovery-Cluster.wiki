# Getting Started

* [Getting an Account](#getting-an-account)
* [Connecting Remotely](#connecting-remotely)
* [Operating System](#operating-system)
* [Using Scratch](#using-scratch)
* [Transferring Files](#transferring-files)
* [Mailing Lists](#mailing-lists)

## Getting an Account

To get an account on the discovery cluster, you need to fill out the form provided [here](https://service.northeastern.edu/tech?id=sc_cat_item&sys_id=0ae24596db535fc075892f17d496199c). If you are a student, give your advisor/course instructor as a sponsor. If your advisor's group owns a partition on this cluster, you can also use this form to request access to it.

## Connecting Remotely




Once you have gotten an account, you can connect to the discovery cluster using `ssh` from a Linux-like environment, e.g., by executing the command: 

```
ssh myNEUid@login.discovery.neu.edu
```

where `myNEUid` is your myNEU id (not your ECE id). Detailed instructions on how to connect to the cluster from different operating systems can be found [here](https://rc-docs.northeastern.edu/en/latest/gettingstarted/connectingtocluster/index.html). Alternatively, you can also use [Open OnDemand (OOD)](https://rc-docs.northeastern.edu/en/latest/using-ood/introduction.html#using-ood). This will allow you to launch a terminal within your web browser.

Note that the secure shell `ssh` comes preinstalled with all Unix-like and Mac systems. If you are using a Windows machine, you can use an `ssh` client like [MobaXterm](http://mobaxterm.mobatek.net/) or [putty](http://www.putty.org/). Another Windows solution is to install [Cygwin](https://www.cygwin.com/): this ports to Windows a lot of software and tools found on a Linux distribution, including `ssh`, or use [OOD](https://rc-docs.northeastern.edu/en/latest/using-ood/introduction.html#using-ood), which works with all operating systems. 

You can set up a password-less connection using a public SSH key. Instructions on how to do so from a Unix-like system (including a Mac) can be found [here](https://linuxize.com/post/how-to-setup-passwordless-ssh-login/); see also  [this](best-practices#advanced-ssh-login) for additional advanced login instructions, including creating hostname aliases.

Additional resources:
* [SSH](http://www.openssh.com/manual.html) manual.
* Connection instructions from [Research Computing](https://rc-docs.northeastern.edu/en/latest/gettingstarted/connectingtocluster/index.html), that include password-less login.
* [Open OnDemand (OOD)](https://rc-docs.northeastern.edu/en/latest/using-ood/introduction.html#using-ood) through Research Computing.


## Operating System

The operating system on the cluster is Linux. If you are unfamiliar with Unix-like systems, spend some time looking at these resources:
* [Single-Page Cheatsheet](https://files.fosswire.com/2007/08/fwunixref.pdf)
* Unix Bootcamps: [UCDavis](http://korflab.ucdavis.edu/bootcamp.html), [CMU](http://www.cs.cmu.edu/afs/cs/academic/class/15213-s16/www/recitations/linux_boot_camp_f15.pdf).
* [Unix Tutorial](https://www.tutorialspoint.com/unix/): A good tutorial for Unix/Linux beginners.
* [Code Academy: Learn the Command Line](https://www.codecademy.com/learn/learn-the-command-line)
 
## Using Scratch

Make sure that a [`/scratch` directory](disks#scratch) has been created under your name. You should be using this, rather than your home directory, as your main workspace. If a directory has not been created on `/scratch` for you, reach out to the research computing staff via [email or the service portal](getting-help#service-portal) and ask them to create one for you ASAP.

## Transferring Files

Detailed instructions on how to transfer files to and from the cluster can be found [here](https://rc-docs.northeastern.edu/en/latest/datamanagement/transferringdata.html). In short, you can use command-line programs from Mac/Linux-like environments, GUIs on Windows machines, but also the file system interface on [OOD](https://rc-docs.northeastern.edu/en/latest/using-ood/introduction.html#using-ood).

To transfer files to and from the cluster from a Mac/Linux-like environment you can use `scp` or `rsync`. Type `man scp` and `man rsync` for command usage. 

Use `xfer.discovery.neu.edu` as the destination machine for copying files. For example to copy a file called `testfile` to your `scratch` directory, type:
```
scp testfile <username>@xfer.discovery.neu.edu:/scratch/<username> 
```
To synch a local directory with a remote copy on discovery, type:
```
rsync -auv <local directory> <username>@xfer.discovery.neu.edu:<remote directory>
```

A few useful links on tools for transferring files:
* File transfer instructions from [Research Computing](https://rc-docs.northeastern.edu/en/latest/datamanagement/transferringdata.html).
* [SCP](http://www.hypexr.org/linux_scp_help.php) examples, [SCP](https://en.wikipedia.org/wiki/Secure_copy) and [RSYNC](https://en.wikipedia.org/wiki/Rsync) overview.
* [SFTP](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol) is also an alternative. Popular graphical interfaces for sftp include, e.g., [Filezilla](https://filezilla-project.org/) and [WinSCP](https://winscp.net/). Most ssh clients, including [MobaXterm](http://mobaxterm.mobatek.net/) or [putty](http://www.putty.org/) come with some version of SFTP or SCP, with a graphical interface included. An SFTP graphical interface is also included in some IDEs, like [PyCharm](python#editing-files-remotely-using-pycharm).
* [WGET](https://en.wikipedia.org/wiki/Wget) can be used to download a file from the internet directly to the cluster.
* Rather than using `scp`, `sftp`, and `rsync` commands, if you plan on maintaining a large piece of code that you write on your machine but execute on the cluster, it is better to use a version control system like [`git`](https://git-scm.com/) to synchronize your two code repositories.

## Mailing Lists

You may want to subscribe to the following mailing lists:
* **[Discovery User Forum](https://listserv.neu.edu/cgi-bin/wa?A0=DISCOVERY-USER-FORUM)**: This is a community-managed mailing list for discovery cluster users.
* **[Discovery Mailing List](https://listserv.neu.edu/cgi-bin/wa?A0=DISCOVERY)**: This is managed by the Discovery cluster system administrators; you should be added to it by default when getting an account.


