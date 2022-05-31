# Alluxio Intro
Alluxio is an open-source virtual distributed file system (VDFS). It started as a research project "Tachyon" at UC Berkeley's AMPLab as Haoyuan Li's Ph.D. Thesis. Alluxio sits between computation and storage in the big data analytics stack. It provides a *data abstraction layer for computation frameworks, enabling applications to connect to numerous storage systems through a common interface*. Alluxio serves as a high performance Cache for the large data to the computation frameworks.

The software is published under the Apache License. At the time of this writing, it's stable version is 2.8.0.

In a nutshell, Alluxio is World’s first cloud native, hybrid, Data Orchestration and Caching Service compatible with many clouds and many storages. Alluxio is a clustered system, with the master managing the API interface, and the workers pooling in memory. The total memory available for all data is equal to the sum of RAM exposed to Alluxio by all the workers combined.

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

![image](https://user-images.githubusercontent.com/105383186/171272488-c8cb42b7-efc1-4ddf-989f-2163d8921752.png)

Alluxio can be deployed on-premise, in the cloud (e.g. [Microsoft Azure](https://en.wikipedia.org/wiki/Microsoft_Azure), [AWS](https://en.wikipedia.org/wiki/Amazon_Web_Services), [Google Compute Engine](https://en.wikipedia.org/wiki/Google_Compute_Engine)), or a hybrid cloud environment. It can run on bare-metal or in a containerized environments such as [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes), [Docker](https://en.wikipedia.org/wiki/Docker_(software)), [Apache Mesos](https://en.wikipedia.org/wiki/Apache_Mesos).

More information can be found [here](https://escholarship.org/uc/item/4n80320w).

## Who Uses Alluxio
Alluxio is used in production to manage Petabytes of data in many leading companies, with the largest deployment exceeding 3,000 nodes. You can find more use cases at [Powered by Alluxio](https://www.alluxio.io/powered-by-alluxio) or visit our first community conference ([Data Orchestration Summit](https://www.alluxio.io/data-orchestration-summit-2019/)) to learn from other community members!

## Who Owns and Manages Alluxio Project
Alluxio Open Source Foundation is the owner of Alluxio project. Project operation is done by Alluxio Project Management Committee (PMC). You can checkout more details in its structure and how to join Alluxio PMC [here](https://github.com/Alluxio/alluxio/wiki/Alluxio-Project-Management-Committee-(PMC)).

# How To Installation Alluxio Cluster
## Downloads

Prebuilt binaries are available to download at [https://www.alluxio.io/download](https://www.alluxio.io/download).

## Docker

Download and start an Alluxio master and a worker. More details can be found in [documentation](https://docs.alluxio.io/os/user/stable/en/deploy/Running-Alluxio-On-Docker.html).

`# Create a network for connecting Alluxio containers
$ docker network create alluxio_nw
# Create a volume for storing ufs data
$ docker volume create ufs
# Launch the Alluxio master
$ docker run -d --net=alluxio_nw \
    -p 19999:19999 \
    --name=alluxio-master \
    -v ufs:/opt/alluxio/underFSStorage \
    alluxio/alluxio master
# Launch the Alluxio worker
$ export ALLUXIO_WORKER_RAMDISK_SIZE=1G
$ docker run -d --net=alluxio_nw \
    --shm-size=${ALLUXIO_WORKER_RAMDISK_SIZE} \
    --name=alluxio-worker \
    -v ufs:/opt/alluxio/underFSStorage \
    -e ALLUXIO_JAVA_OPTS="-Dalluxio.worker.ramdisk.size=${ALLUXIO_WORKER_RAMDISK_SIZE} -Dalluxio.master.hostname=alluxio-master" \
    alluxio/alluxio worker
`

## MacOS Homebrew
`$ brew install alluxio`

## Cloning & Building Code From Github

`
git clone 

Please note that Alluxio can be deployed using all of the below methods. An in-depth description is beyond the scope of this page, but the user is encouraged to follow these links -
1. [Single Node Local Experimental Deployment](https://docs.alluxio.io/ee/user/stable/en/deploy/Running-Alluxio-Locally.html)
1. [Running on a Bare-metal Cluster](https://docs.alluxio.io/ee/user/stable/en/deploy/Running-Alluxio-On-a-Cluster.html)
1. [Deploying on Kubernetes](https://docs.alluxio.io/ee/user/stable/en/deploy/Running-Alluxio-On-Kubernetes.html)
1. [Deploying a Cluster With HA](https://docs.alluxio.io/ee/user/stable/en/deploy/Running-Alluxio-On-a-HA-Cluster.html)

# Performance Tests
## Alluxio Cluster / Test Setup

Feel free to checkout the web interface of our Alluxio Cluster at [Alluxio Cluster Overview](http://10.145.41.28:19999/overview). This interface is provisioned by the Master. The interface allows monitoring of the workers, an overview of the cluster usage, the ability to view various worker and master logs and a live view and control of the metrics and configurations, respectively.

Our current cluster consists of a single master node at IP address 10.145.41.28, i.e., node v2r2-dfx8, serving port 19999 and below set of workers:

<html>
<body>
<!--StartFragment--><h5 style="box-sizing: border-box; margin-bottom: 0.5rem; font-weight: 500; line-height: 1.2; font-size: 1.17188rem; margin-top: 0px; color: rgb(255, 255, 255); font-family: Lato, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 34, 34); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Live Workers</h5>

Node Name | Last Heartbeat | State | Block Count | Workers Capacity | Space Used | Space Usage
-- | -- | -- | -- | -- | -- | --
10.145.41.35 | 0 | In Service | 24676 | 62.51GB | 7.93GB | 88% Free12% Used
10.145.41.36 | 0 | In Service | 24679 | 62.51GB | 7.91GB | 88% Free12% Used
10.145.41.37 | 0 | In Service | 24922 | 62.51GB | 8.07GB | 88% Free12% Used
blue4 | 0 | In Service | 24680 | 100.00GB | 7.97GB | 93% Free7% Used
titan34 | 0 | In Service | 31129 | 100.00GB | 10.98GB | 90% Free10% Used

<!--EndFragment-->
</body>
</html>

## Test Results

|                 | Read (dd 512K 512) | Write(dd 512K 512) | Read Cifar10 dataset | Read XXX |
|-----------------|--------------------|--------------------|----------------------|----------|
| alluxio         |                    |                    |                      |          |
| local disk(HDD) |                    |                    |                      |          |
| NFS disk (HDD)  |                    |                    |                      |          |

# Notes
1. root user or non-root user access ...
2. node discovery through host name ...
Live Workers
Node Name	Last Heartbeat	State	Block Count	Workers Capacity	Space Used	Space Usage
[10.145.41.35](http://10.145.41.35:30000/)	0	In Service	24676	62.51GB	7.93GB	
88% Free
12% Used
[10.145.41.36](http://10.145.41.36:30000/)	0	In Service	24679	62.51GB	7.91GB	
88% Free
12% Used
[10.145.41.37](http://10.145.41.37:30000/)	0	In Service	24922	62.51GB	8.07GB	
88% Free
12% Used
[blue4](http://blue4:30000/)	0	In Service	24680	100.00GB	7.97GB	
93% Free
7% Used
[titan34](http://titan34:30000/)	0	In Service	31129	100.00GB	10.98GB	
90% Free
10% Used