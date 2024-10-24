# 1. Introduction

This page describes how to access computer cluster Wintermute and how to use there our job-scheduler Slurm.

# Table of Contents
   1. [Introduction](#introduction)
   2. [Wintermute](#wintermute)
      - [Setting-up an account on Wintermute](#setting-up)
      - [Logging to Wintermute](#logging)
   3. [Slurm usage guide](#slurm)
      - [Running a job on Slurm](#job)
      - [Best usage practices](#usage)
      - [Running a Jupyter notebook](#jupyter)
   4. [Using VSCode (TODO LUCA)](#vscode)


# 2. Wintermute

Wintermute is the CSNG group computer cluster. It is currently composed by 17 nodes, with the following specs:

| Nodes       | CPU                | Cores Number | L3 Cache | RAM    |
|-------------|--------------------|--------------|----------|--------|
| w1-8,10,12  | 2 × AMD EPYC 7302  | 2 × 16       | 128 MB   | 126 GB |
| w9          | 2 × AMD EPYC 7302  | 2 × 16       | 128 MB   | 512 GB |
| w11         | 2 × AMD EPYC 7302  | 2 × 16       | 128 MB   | 320 GB |
| w13-15      | 2 × AMD EPYC 9384X | 2 × 32       | 768 MB   | 1536 GB|
| w16-17      | 2 × AMD EPYC 9384X | 2 × 32       | 768 MB   | 768 GB |

## Setting-up an account on Wintermute

To set up an account on Wintermute, contact Martin Mirbauer and send him your RSA public key after running `ssh-keygen` (https://man7.org/linux/man-pages/man1/ssh-keygen.1.html). The key should be located in the `$HOME/.ssh/id_rsa.pub` file.

## Logging into Wintermute

Once your public key added to Wintermute, you can log in by running the following command with your appropriate username:
`ssh username@wintermute.ms.mff.cuni.cz`
Your terminal should display: `username@wintermute:~$`

To log into a specific node, you can use ssh forwarding the following way:
 - Open a terminal and run `ssh -L portNumber:nodeName:22 username@wintermute.ms.mff.cuni.cz`, where nodeName is the name of the node you want to log in to (for example `w1`) and portNumber defines the local port through which you want to connect (for example `18000`).
 - Open a second terminal window and run with your appropriate username `ssh username@localhost -p portNumber`
   This terminal window should now display: `username@nodeName:~$`

# 3. Slurm usage guide

Slurm (Simple Linux Utility for Resource Management) is an open-source job scheduler used to manage and allocate resources in high-performance computing (HPC) environments. It helps users submit, schedule, and monitor jobs on computing clusters.

## Running a job on Slurm

## Best usage practices

## Running a Jupyter notebook

# 4. Using VSCode
