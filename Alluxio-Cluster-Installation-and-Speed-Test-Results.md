# Alluxio Intro
Alluxio is an open-source virtual distributed file system (VDFS). It started as a research project "Tachyon" at UC Berkeley's AMPLab as Haoyuan Li's Ph.D. Thesis. Alluxio sits between computation and storage in the big data analytics stack. It provides a *data abstraction layer for computation frameworks, enabling applications to connect to numerous storage systems through a common interface*. Alluxio serves as a high performance Cache for the large data to the computation frameworks.

The software is published under the Apache License. At the time of this writing, it's stable version is 2.8.0.

In a nutshell, Alluxio is World’s first cloud native, hybrid, Data Orchestration and Caching Service compatible with many clouds and many storages.

## The Challenge Being Addressed By Data orchestration Layer
The increasing complexity in the stack creates challenges in multi-fold. Data is siloed in various storage systems, making it difficult for users and applications to find and access the data efficiently. For example, for system developers, it requires more work to integrate a new compute or storage component as a building block to work with the existing ecosystem. For data application developers, understanding and managing the correct way to access different data stores becomes more complex. For end users, accessing data from various and often remote data stores often results in performance penalty and semantics mismatch. For system admins, adding, removing, or upgrading an existing compute or data store or migrating data from one store to another can be arduous if the physical storage has been deeply coupled with all applications.
To address these challenges, this dissertation proposes an architecture to have a Virtual Distributed File System (VDFS) as a new layer between the compute layer and the storage layer. Adding VDFS into the stack brings many benefits.
1. Improved Data Read Performance
1. Improved Data Write Performance
1. No silos - stay with _your preferred_ big-data system

People have been trying to solve the above challenges by taking the following two approaches: a) create a better (faster, cheaper, or easier to use) storage system, which becomes yet another data silo, or b) create a better (faster, easier to program, or more generic) computation framework, which is either and try to convince the ecosystem that a single framework can address all workloads. However, over the past four decades, we have seen that neither of the two approaches have worked.

## Noteworthy Feature: Lineage and Checkpointing
In addition to providing high performance caching for large datasets, Alluxio also utilizes the concept of Checkpointing, termed as "Lineage". Alluxio allows every job in a DAG of jobs to submit a "lineage" (similar to a dependency) information describing how to produce the ouptut for that particular job from the given input. If the job is lost, the lineage automatically guarantees that Alluxio can recompute by re-executing the lost job. This also makes Alluxio fault-tolerant as long as the scheduled jobs are *deterministic*.

The Alluxio provides a FUSE (File System in User Space) POSIX interface and POSIX API, which is a generic solution for the many storage systems supported by Alluxio. Data orchestration and caching features from Alluxio speed up I/O access to frequently used data.

More information can be found [here](https://escholarship.org/uc/item/4n80320w).

# Cluster Installation
Alluxio is a clustered system, with the master managing the API interface, and the workers pooling in memory. The total memory available for all data is equal to the sum of RAM exposed to Alluxio by all the workers combined.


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
