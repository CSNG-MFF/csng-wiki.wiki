# Introduction

This page describes how to access computer cluster Wintermute and how to use there our job-scheduler Slurm.

# Table of Contents
1. [Introduction](#introduction)
2. [Wintermute usage guide](#wintermute-usage-guide)
     - [Setting-up an account on Wintermute](#setting-up-an-account-on-wintermute)
     - [Logging to Wintermute](#logging-to-wintermute)
3. [Slurm usage guide](#slurm-usage-guide)
     - [Running a job on Slurm](#running-a-job-on-slurm)
     - [Running a Jupyter notebook](#running-a-jupyter-notebook)
4. [Using VSCode (and other IDEs)](#using-vscode)
5. [Best usage practices](#best-usage-practices)

# Wintermute usage guide

Wintermute is the CSNG group computer cluster. It is currently composed by 17 nodes, with the following specs:

| Nodes       | CPU                          | Cores Number | L3 Cache | RAM    |
|-------------|------------------------------|--------------|----------|--------|
| head        | Intel(R) Xeon(R) Silver 4114 | 4            | 16 MB    | 2 GB   |
| w1-4        | 2 × AMD EPYC 7302            | 2 × 16       | 128 MB   | 126 GB |
| w5-10,12    | 2 × AMD EPYC 7302            | 2 × 16       | 128 MB   | 512 GB |
| w11         | 2 × AMD EPYC 7302            | 2 × 16       | 128 MB   | 320 GB |
| w13-15      | 2 × AMD EPYC 9384X           | 2 × 32       | 768 MB   | 1536 GB|
| w16-17      | 2 × AMD EPYC 9384X           | 2 × 32       | 768 MB   | 768 GB |

## Setting-up an account on Wintermute

To set up an account on Wintermute, contact the IT admin (admin@ksvi.mff.cuni.cz), put Jan Antolik in cc, and send him your RSA public key after running `ssh-keygen` (https://man7.org/linux/man-pages/man1/ssh-keygen.1.html). The key should be located in the $HOME/.ssh/id_rsa.pub` file.

## Logging to Wintermute

Once your public key added to Wintermute, you can log in by running the following command with your appropriate username:
`ssh username@wintermute.ms.mff.cuni.cz`
Your terminal should display: `username@wintermute:~$`

To log into a specific node, you can use ssh forwarding the following way:
 - Open a terminal and run `ssh -L portNumber:nodeName:22 username@wintermute.ms.mff.cuni.cz`, where nodeName is the name of the node you want to log in to (for example `w1`) and portNumber defines the local port through which you want to connect (for example `18000`).
 - Open a second terminal window and run with your appropriate username `ssh username@localhost -p portNumber`
   This terminal window should now display: `username@nodeName:~$`

# Slurm usage guide

Slurm (Simple Linux Utility for Resource Management) is an open-source job scheduler used to manage and allocate resources in high-performance computing (HPC) environments. It helps users submit, schedule, and monitor jobs on computing clusters. When running a command, a simulation, or a script on Wintermute, the task runs on the head-node, which has only a very limited amount of RAM. Every heavy job should be submitted on worker nodes through Slurm. Slurm documentation can be found [here](https://slurm.schedmd.com/).

## Running a job on Slurm

One can allocate ressources on Slurm for executing a job using the following commands:
 
* `srun`: Executes a command or script on allocated resources, often used interactively to run a job directly on compute nodes.

* `salloc`: Requests a set of resources interactively, allocating them for subsequent commands or scripts executed within that session.

For these 2 commands, one can use the following command line options (more exhaustive list [here](https://slurm.schedmd.com/pdfs/summary.pdf)):

| Options                         | Description                                                                                |
|---------------------------------|--------------------------------------------------------------------------------------------|
| `-N, --nodes=<min[-max]>`       | Specifies the minimum (and optionally maximum) number of nodes required for a job.         |
| `-n, --ntasks=<number>`         | Sets the total number of tasks (processes) to be executed.                                 |
| `-c, --cpus-per-task=<number>`  | Number of CPU cores to allocate per task.                                                  |
| `-w, --nodelist=<nodes>`        | Specifies a comma-separated list of nodes to run the job on.                               |
| `-x, --exclude=<nodes>`         | Specifies a comma-separated list of nodes to exclude from the job.                         |
| `-J, --job-name=<name>`         | Assigns a custom name to the job for easier identification in the job queue.               |
| `--mem=<size>`                  | Requests a specific amount of memory per node, e.g., `4G` for 4 GB.                        |
| `--mem-per-cpu=<size>`          | Specifies the amount of memory required per CPU, e.g., `2G` for 2 GB.                      |
| `-t, --time=<time>`             | Sets a time limit for the job in the format `DD-HH:MM:SS` (days-hours:minutes:seconds).    |
| `--hint=nomultithread`          | Disables hyperthreading, allocating only physical cores for the job.                       |
| `--exclusive`                   | Requests exclusive access to nodes, preventing other jobs from running on the same nodes.  |
| `--mpi=pmix_v3`                 | Only with `srun`, sets up MPI integration with Slurm.                                      |

For example, to run a python script `script.py` with the name `Script` on 4 threads and one process, disabling hyperthreading:

`srun -c 4 -n 1 -J Script --hint=nomultithread python script.py`

One can also create a batch script to run a job in the background with the following command:

* `sbatch`: Submits a job script to the scheduler to run as a batch job, allowing tasks to execute in the background without user interaction. 

Example of a batch script file to run the same python script in the background:

    #!/bin/bash
    #SBATCH -c 4
    #SBATCH -n 1
    #SBATCH -J Script 
    #SBATCH --hint=nomultithread
    source /PATH_TO_ENVIRONMENT/bin/activate
    srun python script.py

It can be run in the follwing way: `sbatch batch_file.sh`

The following slurm commands are also useful to manage jobs or get information on the statuse of the worker nodes:

* `scancel`: Cancels a running or queued job based on its job ID, allowing users to stop tasks that are no longer needed or to correct mistakes in submitted jobs. `scancel -u username` cancels every job submitter by a given user. `scancel {first_ID..last_ID}` cancels every jobs with ID within the [first_ID,last_ID] interval.

* `squeue`: Displays the current queue of jobs, showing details about running, pending, and completed jobs in the cluster.

* `sinfo`: Provides an overview of the cluster's status, including available nodes, their state, and resource information.

## Running a Jupyter notebook

Connect to a specific node through ssh forwarding with the appropriate username and port numbers (for example 18000 and 1234):

`ssh -L portLocal:nodeName:portDistant username@wintermute.ms.mff.cuni.cz`

Run a Jupyter notebook on that node with srun:

`srun --pty -w nodeName jupyter notebook --no-browser --port PortDistant --ip 0.0.0.0`

Access the jupyter session through a web page using the following link after replacing it with the suitable port number: http://localhost:portLocal/

In certain situations you might be asked for a token/password, which you will find in the console output of the srun command you executed on the wintermute node that will look like this (note that the token, IP address and port will be different):

`[I 2024-11-28 16:47:58.076 ServerApp]     http://127.0.0.1:22222/tree?token=84d6e08c3f55d87cc156038e250d69100e2c73145f694a21`

# Using VSCode
Current agreement and **best practice** is that everyone **runs IDEs locally** on their machines and access files through `sshfs` running on their local machine using:

```sshfs username@wintermute.ms.mff.cuni.cz:[remote_directory] path/to/mountpoint -o uid=$(id -u),gid=$(id -g)```

Note: VSCode (and other IDEs) have the option to connect directly to wintermute. Over time, that turned out to be **bad practice**. IDEs log to the head node and flood it with processes in the background, this sometimes leads to freezing the cluster for everyone! (Note that the [head node](#wintermute-usage-guide) only has 2GB of RAM!)


# Best usage practices

If you have any issue or question regarding Wintermute or slurm that is not solved internally in the group, write a message to the IT admin (admin@ksvi.mff.cuni.cz).

If you want to specify several nodes for a batch of jobs to run on, don't use the `-w` slurm option but rather the `-x` option to exclude all the other nodes.
Use the `--hint=nomultithread` slurm option to avoid hyperthreading, and the `-N 1-1` option to avoid having a single MPI job running on multiple node which tends to considerably slow down its running time.

The head node of the cluster have very little RAM, so you should run any heavy job through Slurm. 
If you plan to run jobs on many nodes of the cluster, please synchronize with the other users on the #Wintermute channel in Slack to make sure no one else needs to run simulations on these nodes. Don't run your jobs on nodes with high RAM if you don't need to. If your job gets killed without any further error message, it is likely that it is because it needed more RAM than what was available on the current node. If this is the case you can try running the job with the `--exclusive` Slurm option to make sure no other job is running on that node, or to run the job on a node with higher RAM.

The storage memory is shared with other groups of the faculty. Be careful to delete the recordings you don't need anymore and to not overflow the storage memory as no one can use the cluster if the memory is full. For storing large amount of data one can use `/projects` and `/CSNG` partitions. When the storage memory is full, the jobs that were currently running at the time tend to 'freeze' even though Slurm tries to rerun them. Check for any frozen job and cancel it with `scancel` as otherwise it would still take space on the node on which it was running.


