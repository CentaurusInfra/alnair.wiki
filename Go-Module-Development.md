## Basic Steps

### 1. Install Golang
For ubuntu, ```snap install go --classic```
### 2. Pick the module name and create the folder by its name
E.g., module name alnair-profiler, ```mkdir alnair-profiler```
### 3. Create the module
Create a go module [reference](https://go.dev/doc/tutorial/create-module).
```
cd alnair-profiler
go mod init alnair-profiler
```
### 4. Directory structure convention
Create sub-folder pkg for package source code, which can be sorted into multiple packages

Import external package, use ```go mod tidy``` automatically download the package and update the go.mod and go.sum file

Create sub-folder cmd to call the package as the main entry, [reference](https://go.dev/doc/tutorial/call-module-code)
```
alnair-profiler/
---pkg/
---cmd/
---go.mod
---go.sum
```

### 5. Kubernetes client-go example

* Connect to the cluster 1: [in-cluster client configuration](https://github.com/kubernetes/client-go/blob/v0.25.1/examples/in-cluster-client-configuration/main.go)
* Connect to the cluster 2: [out-of-cluster client configuration](https://github.com/kubernetes/client-go/blob/v0.25.1/examples/out-of-cluster-client-configuration/main.go), download the kubeconfig file and provide absolute path to the file.


## Golang Conventions

