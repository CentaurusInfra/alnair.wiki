# Install a vanilla Kubernetes cluster
1. Prepare two linux nodes (at least one gpu node as worker), install [docker](https://docs.docker.com/engine/install/ubuntu/)
2. On the master node, install with [kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/), and then [create cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
3. On the master node, Install network plugin [flannel](https://github.com/flannel-io/flannel)
4. On the worker node, disable memory swap on the worker nodes ```swapoff -a```
5. On the worker node, install ```nvidia-docker2``` and set nvidia docker runtime as default runtime
6. On the worker node, join the worker nodes to the master
7. On the master, Install [nvidia device plugin](https://github.com/NVIDIA/k8s-device-plugin)

# Install Alnair components
1. Install Alnair profiler
2. Install CRD and Controller for Elastic Horovod
3. Install CRD and Controller for Torch Elastic
4. Install vGPU device plugin
5. Install vGPU scheduler