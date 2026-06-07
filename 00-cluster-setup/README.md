# Cluster Setup using kind for learning.

## prerequisits
1. docker is installed
```
docker --version # # to check run this command on cmd/pwsh/gitbash
```
2. kubectl is installed
```
kubectl --version # to check run this command on cmd/pwsh/gitbash
```

## kind installation for windows
```
# you can use winget to do the installation.
winget install kind
```

## kind Cluster creation and other cli commmands
```
kind create cluster --name ckad-cluster --config <config_file_name.yaml>

kubectl cluster-info --context kind-ckad-cluster

# To further debug and diagnose cluster problems
kubectl cluster-info dump
```

### kinc cluster config used
```
apiVersion: kind.x-k8s.io/v1alpha4
kind: Cluster
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```
### multinode cluster fully command line
```
cat <<EOF | kind create cluster --name ckad --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
```

## Cluster infromation commands

### Custer basics
```
kubectl cluster-info
kubectl version
kubectl get nodes -o wide
```

### Node debugging
```
kubectl describe node <node-name>
kubectl top node
kubectl top pod
```

### Namespace info
```
kubectl get ns
kubectl describe ns default
```

### API resources
```
kubectl api-resources
kubectl api-versions
```

### Events (CRITICAL for debugging)
```
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get events -A
```

### Pod debugging
```
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl logs <pod>
kubectl exec -it <pod> -- sh
```

### Service debugging
```
kubectl get svc
kubectl describe svc <svc>
```

### Network debugging
```
kubectl get networkpolicy
kubectl describe networkpolicy <name>
```

## Update cluster

Create a new node container
```
kind create node --name ckad-worker3 --role worker

# or better way to delete the cluster and create a new cluster with updated configuration.

kind delete cluster --name ckad
kind create cluster --name ckad --config <updated-kind-config>
```


