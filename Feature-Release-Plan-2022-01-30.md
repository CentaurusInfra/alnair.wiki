# Improvements
## 1. Unified Training Framework 
Owner: David
* Unified job template for distributed/elastic/simple training jobs
* Dynamic job resize with a centralized GPU allocator
* Unified interface for different framework implementation, clear state transition and control
## 2. GPU Sharing 
Owner: Hao
* Process level GPU memory usage control through intercept CUDA driver API 
* GPU thread usage control, explore different methods and evaluate delay brought by usage control

## 3. Profiler 
Owner: Ziyu
* MongoDB stored fine-grained job execution record, e.g. no of workers, worker resource utilization distribution etc.
* Persist data with local persist volume

## 4. Intelligent GPU Scheduler 
Owner: Yaohui
* New score function, and synthetic device ID management, support Alnair vGPU resources
* Scheduling with forecast (GPU utilization and job completion time)

# New
## 1. Test Framework 
Owner: Zhaobo
* MLPerf benchmark
* Average job completion time benchmark (Group of jobs), cluster resource utilization

## 2. Workload Performance Monitoring 
Owner: Steven
* Track and report Pytorch/Tensorflow/Horovod job execution performance and bottleneck with Nsight and Tensorboard
* Optimize ML Framework and job placement 
