# Features
## 1. Intelligent GPU allocation
* **Team: Yaohui(owner), David**
* **Goal:** design and implement a GPU allocator, considering the cluster-wise GPU status and historical execution results
* **Functions**
  * Determine gpu counts, type, location(nodes), etc., for each given job
  * Resource allocation, reclaim, dynamic scaling (to-do in current elastic training framework) 
  * Maximize utilization, minimize fragmentation, mitigate Workloads interference 
  * Cover multiple gpu, single gpu, fraction gpu, gpu+cpu allocation scenarios considering different objectives
  * Refer to historical execution records, using ML to find the better solutions 
  * Over-allocate/recycle/preempt/re-balance, hard/soft limit
  * Be compatible with Kubernetes (or existing elastic training framework)
* **Status**
  * **Investigation & Design (30%)--> Development & Test**
* **Questions**
  * do we extend Kubernetes scheduler? or just modify pod yaml (be simple)

## 2. Workload-oriented profiling
* **Team: Zhaobo(owner), (Ziyu?)**
* **Goal:** collect data reflects the execution efficiency of workloads/pods on different resource configuration
* **Functions**
  * pod monitoring, pod <-> process mapping (cgroup?), pod annotation
  * workload features: computation node count, weight scale, input data size, weight movement via pcie/nvlink/ethernet, compute flop count, memory access volume
  * performance bottleneck: GPU computing, GDDR/HBM, PCI/Ethernet/NVlink, CPU(framework overheads)
  * dry-run control (?)
  * metrics store
* **Status**
  * **Investigation & Design (30%)--> Development & Test**

## 3. GPU sharing and isolation
* **Team: Hao(owner), Kaijun**
* **Goal:** figure out how to limit memory and threads(computing resources) for container process, CUDA API and MPS two solutions, stretchy goal a complete GPU device plugin for Kubernetes 

* **Functions**
  * two resources (memory and compute) limits setup
  * CUDA API wrapper to intercept memory allocation and deallocation functions
  * MPS solution, limitation set up
  
* **Status**
  * **Investigation & Design (30%)--> Development & Test**
* **Questions**
  * LD_PRELOAD limitation
  * pytorch and tensorflow(not clear use of cuda runtime lib) cuda call differences
  * if we need to wrap all APIs