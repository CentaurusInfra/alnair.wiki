## 1. Intelligent GPU allocation
* **Team: Yaohui(owner), David**
* **Goal:** design and implement a GPU allocator, considering the cluster-wise GPU status and historical execution results
* **Functions**
  * Determine gpu counts, type, location(nodes), etc., for each given job
  * Resource allocation, reclaim, dynamic scaling (for already running job, not initialization, to-do in current elastic training framework) 
  * Multi-objective: maximize utilization, minimize fragmentation, mitigate workload interference to cover various allocation scenarios (multiple gpu, single gpu, fraction gpu, gpu+cpu)
  * Refer to historical execution records, using ML to find the better solutions 
  * Over-allocate/recycle/preempt/re-balance, hard/soft limit
  * Be compatible with Kubernetes (or existing elastic training framework)
  * Define metrics to evaluate allocation results
* **Done**
  * Get familiar with scheduling framework, e.g. Yoda scheduler 
  * Interference analysis on sharing GPU (6 workloads, 3 type of GPUs, titanX, k80, RTX2080)
* **To-do**
  * Finalize interference analysis report, maybe packing suggestions, and interference metrics
* **Status**
  * **Investigation & Design (30%)--> Development & Test**
* **Questions**
  * do we extend Kubernetes scheduler? or just modify pod yaml (be simple)
  * Migration (3rd release)
  * GPU resolution (1)
  * Scheduling policy conflicts (e.g. spread v.s. minimize resource fragmentation)

## 2. Workload-oriented profiling
* **Team: Zhaobo(owner), Ziyu**
* **Goal:** 
  1. Collect workload resource utilization data, reflect resource availability of the cluster, for allocator to make decisions based on availability
  2. Collect workload behavior data, infer workload type, completion time, for allocator to make decision based similarity, feedback (previous execution efficiency)  
* **Function**
  * report GPUs attributes and utilization on each node
  * monitor DLT jobs behavior, report resource utilization and workload characteristics on each job, store job execution data (start, complete time, no of GPUs used, etc.)
  * provide dry-run function to elastic horovod jobs and store structured execution results with various configurations
* **Done**
  * Explore metrics collection library (cadvisor, nvml, metrics-server, nvprof, dcgm)
  * Identify metrics that represent workload characteristics (cpu/gpu/memory/memcpy util, disk io, network bandwidth) (cuda API call distribution, input data location/size, model type, weight size)
  * Associate GPU process ID to k8s pod name, and annotate pod with "patch_namespaced_pod" 
  * Patched GPU mem_used to pod, remove annotation after job (GPU processes) is done
* **To-do** 
  * DLT job annotation tagging (multiple components), results storing (Prometheus)
  * Characterize jobs (infer job type, complete time, current iteration, execution stage, performance bottleneck, co-location, interference impact)
  * Dry-run control flow design and implementation
* **Status**
  * **Investigation & Design (30%)--> Development & Test**
* **Questions**
  * dry-run control before scheduling, how much extra time is allowed? (offline, collect training data, or customer choice, optional function, switch on/off)
  * the k8s resource used to run DLT, pod, job, or CRD?
  * do we assume the logs of training jobs are accessible? current step and epoch, current accuracy/loss
## 3. GPU sharing and isolation
* **Team: Hao(owner)**
* **Goal:** Limit memory and threads(computing resources) for container process using CUDA API intercept and MPS two solutions, stretchy goal: a complete Kubernetes device plugin that supports GPU sharing 

* **Functions**
  * CUDA API wrapper to intercept memory allocation/de-allocation and kernel launch functions
  * Utilization monitoring, grant/reject resource requests from processes
  * Compute resources isolation for AI inference workloads, fair share 
  * MPS solution: configure limits, investigate and mitigate interference 
* **To-do**
  * Introduce Gaia and KubeShare two implementation methods/principle
  * Sort out the methods of isolating memory and thread/core at cuda API level
  * Test ML framework response when system/cude reject memory allocation (reach limits), whether training job can keep running with limited memory.
* **Done**
  * Complete smoke test of using LD_PRELOAD, solve segmentation fault caused by symbol missing.
  * Demo cuda api intercept with preloaded .so library in docker container, .so library is mounted from host to container.
* **Status**
  * **Investigation & Design (30%)--> Development & Test**
* **Questions**
  * LD_PRELOAD limitation
  * pytorch and tensorflow(not clear use of cuda runtime lib) cuda call differences
  * if we need to wrap all APIs