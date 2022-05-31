# Alluxio Intro
Alluxio is an open-source virtual distributed file system (VDFS). It started as a research project "Tachyon" at UC Berkeley's AMPLab as Haoyuan Li's Ph.D. Thesis. Alluxio sits between computation and storage in the big data analytics stack. It provides a *data abstraction layer for computation frameworks, enabling applications to connect to numerous storage systems through a common interface*. Alluxio serves as a high performance Cache for the large data to the computation frameworks.

The software is published under the Apache License. At the time of this writing, it's stable version is 2.8.0.

In a nutshell, Alluxio is World’s first cloud native, hybrid, Data Orchestration and Caching Service compatible with many clouds and many storages.

## Noteworthy Feature: Lineage and Checkpointing
In additon to providing high performance caching for large datasets, Alluxio also utilizes the concept of Checkpointing, termed as "Lineage". Alluxio allows every job in a DAG of jobs to submit a "lineage" (similar to a dependency) information describing how to produce the ouptut for that particular job from the given input. If the job is lost, the lineage automatically guarantees that Alluxio can recompute by re-executing the lost job. This also makes Alluxio fault-tolerant as long as the scheduled jobs are *deterministic*.

More information can be found [[here] [https://escholarship.org/uc/item/4n80320w]]

# Cluster Installation

# Speed Test
## Alluxio Cluster Spec

## Test Results

|                 | Read (dd 512K 512) | Write(dd 512K 512) | Read Cifar10 dataset | Read XXX |
|-----------------|--------------------|--------------------|----------------------|----------|
| alluxio         |                    |                    |                      |          |
| local disk(HDD) |                    |                    |                      |          |
| NFS disk (HDD)  |                    |                    |                      |          |

# Notes
1. root user or non-root user access ...
2. node discovery through host name ...
