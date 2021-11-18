# Improvements
## 1. Unified Training Framework 
Owner: David
* Unified job template for distributed/elastic/simple training jobs
* Dynamic job resize with a centralized GPU allocator

## 2. GPU Sharing 
Owner: Hao
* Process level GPU memory usage control through intercept CUDA driver API 
* GPU thread usage control

## 3. Profiler 
Owner: Ziyu
* MongoDB stored fine-grained job execution record, e.g. no of workers, worker resource utilization distribution etc.

## 4. Intelligent GPU Scheduler 
Owner: Yaohui
* New score function, support Alnair vGPU resources
* Scheduling with forecast (GPU utilization and job completion time)

# New
## 1. Test Framework 
Owner: Zhaobo
* MLPerf benchmark
* Distributed training benchmark
* Average job completion time benchmark (Group of jobs)
## 2. Workload Performance Monitoring 
Owner: Steven
* Track and report Pytorch/Tensorflow/Horovod job execution performance and bottleneck
* Optimize ML Framework and job placement 
