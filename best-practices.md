# Best Practices

* [Do NOT Run Jobs on the Gateways!!!](#do-not-run-jubs-on-the-gateways---)
* [Storage](#storage)
* [Aliases](#aliases)

## Do NOT Run Jobs on the Gateways!!!

 **Never** run jobs on the gateways (`discovery2`,`discovery4`). Always either reserve an interactive node, or submit your jobs through batch scripts, as described [here](using-discovery#running-jobs).

## Storage

Avoid running disk I/O heavy jobs from your home directory. Additional options can be found in [disk storage](disks).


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
