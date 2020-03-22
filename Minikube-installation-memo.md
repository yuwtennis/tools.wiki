# INSTRUCTION

## Minikube setup on fedora using kvm2 driver

Tested on fedora 31

```
[ywatanabe@fedora-desktop ~]$ cat /etc/fedora-release 
Fedora release 31 (Thirty One)
```

### 1. Setup hypervisor

https://minikube.sigs.k8s.io/docs/start/linux/

cgroup v1 will be required to pass all items on `virt-host-validate` .

### 2. Install minikube

Fedora/Red Hat(rpm)

https://kubernetes.io/docs/tasks/tools/install-minikube/

### 3. Start cluster
```
minikube config set driver kvm2
minikube start --driver=kvm2 
```