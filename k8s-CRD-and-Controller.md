## Popular tools
1. kubeBuilder
2. operator SDK

## Steps with operator SDK
0. Install [operator sdk](https://sdk.operatorframework.io/docs/installation/)
1. ```mkdir alnair-pod && cd alnair-pod```
2. ```operator-sdk init --domain=centaurus.io --repo=alnair-pod``` repo can be a github link e.g., ```--repo=github.com/CentaurusInfra/alnair/alnair-pod```
3. ``` operator-sdk create api --group alnair --version=v1alpha1 --kind=AlnairPod --controller=true --resource=true```. Auto generated files and folders include ```api/  bin/  config/  controllers/  Dockerfile  go.mod  go.sum  hack/  main.go  Makefile  PROJECT  README.md```
5. Fill up the controller logic in controller/alnairpod_controller.go. Refer to [an example](https://kubernetes.io/blog/2021/06/21/writing-a-controller-for-pod-labels/) on Reconcile and SetupWithManager functions. The ```Reconcile``` method is called whenever the AlnairPod is created, updated, or deleted. The ```SetupWithManager``` method is called when the operator starts. It serves to tell the operator framework what types our reconciler needs to watch.


## Reference
1. [10 things to know before writing controller](https://medium.com/@gallettilance/10-things-you-should-know-before-writing-a-kubernetes-controller-83de8f86d659)
