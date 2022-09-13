# Install a vanilla Kubernetes cluster
1. Prepare two linux nodes (at least one gpu node as worker)
2. Install with [Kubeadm] on the master(https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
3. Install network plugin [flannel](https://github.com/flannel-io/flannel)
4. Disable memory swap on the worker nodes ```swapoff -a```
5. Install nvidia docker2 and set nvidia docker runtime as default runtime
6. Join the worker nodes to the master
7. Install [nvidia device plugin](https://github.com/NVIDIA/k8s-device-plugin)

# Install Alnair components
1. Install Alnair profiler
2. Install CRD and Controller for Elastic Horovod
3. Install CRD and Controller for Torch Elastic
4. Install vGPU device plugin
5. Install vGPU scheduler