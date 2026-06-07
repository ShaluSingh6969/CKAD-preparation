## Pod Creation

### Create a simple pod
```
kubectl run nginx --image=nginx
```
### Create a pod in specific namespace
```
kubectl run nginx --image=nginx -n dev
```
### Create a pod and expose a port
```
kubectl run nginx --image=nginx --port=80
```
### Generate yaml without creating
```
kubectl run nginx --image=nginx --dry-run=client \
-o yaml

# Save directly
kubectl run nginx --image=nginx --dry-run=client \
-o yaml > pod.yaml
```
### Create from YAML
```
kubectl apply -f pod.yaml
```

## Viewing Pods
### List pods
```
kubectl get pods or kubectl get po
```
### wide output
```
kubectl get pods -o wide 
# Shows Pod IP, Node, internal IP information
```
### Watch changes
```
kubectl get pods -w
or
watch kubectl get pods (watch is linux utility not kubernetes).
```
### show labels
```
kubectl get pods --show-labels
```
### show pods under custome namespace
```
kubectl get pods -n <namespace-name>
```

## Inspecting Pods
### Describing pod
```
kubect describe pod <pod_name>

# Shows events, scheduling, image pulls, container state, volumes, Resource limits
```
### Get pod YAML
```
kubectl get pod <pod-name> -o yaml
```
### Get pod json
```
kubect get pod nginx -o json
```

## Logs
### view logs
```
kubectl logs pod-name
```
### Follow logs
```
kubectl logs -f pod-name
```
### previous container logs
```
kubectl logs pod-name --previous
```
### Multi-container pod
```
kubectl logs pod-name -c container-name
```

## Execute inside pods
### Open shell
```
kubectl exec -it pod -- sh
or
kubectl exec -it pod -- bash
```
### Run one command
```
kubectl exec pod -- ls /
```
### Environment variables
```
kubectl exec nginx -- env
```

## Debuggins pods
### Events
```
kubectl get events
or for osrted
kubectl get events --sort-by=.metadata.creationTimestamp
```
### check pod status
```
kubectl get pod pod-name
# Common states - Running, pending, completed, error, CrashLoopBackoff, ImagePullBackOff
```
### Resource usage
```
# Requires Metrics Server
kubectl top pod
# for specific pod
kubectl top pod nginx
```
## Editing Pods
### Edit live object
```
kubectl edit pod pod-name
# Most pod fields are immutable, in practice we'll usually recreate the pod.
```
### Delete pod
```
kubectl delete pod nginx
```
### force delete
```
kubectl delete pod nginx --force --grace-period=0
```

## Labels
### Add label
```
kubectl label pod nginx app=web
```
### Overwrite label
```
kubectl labe pod nginx app=web1 --overwrite
```
###
Query by label
```
kubectl get pods -l app=web
```

## Port Forwarding
### Forward local port
```
kubect port-forward pod/nginx 8000:80
Access: http://localhost:8000
```

## Copy Files
### copy local to pod
```
kubectl cp file.txt nginx:/tmp/file.txt
```
### copy pod to local
```
kubectl cp nginx:/tmp/file.txt .
```

## to get speicific field in a pod
```
kubectl get pod podname -o jsonpat
h='{.spec.containers[*].name}'
```

## Storage in Pods

Pods can mount different volume types:

- emptyDir
- ConfigMap
- Secret
- PersistentVolumeClaim

See:
- ../05-configurations
- ../06-storage

## Probes in Pods

**Startup:** “Are you ready to begin life?”

**Readiness:** “Are you ready to serve users?”

**Liveness:** “Are you still alive?”

### Liveness Probe
**Purpose**: Detect a hung or dead process

**Example** A web server is running but stuck in an infinite loop.

**When it fails**
- kubelet kills the container.
- Container is restarted automatically.

**Common mistake**:: Using a liveness probe for a slow-starting application. The app gets killed repeatedly before it finishes starting.

### Readiness Probe
**Purpose** : Determine whether the Pod should receive traffic.

**Example**: An app is running

### Startup Probe

**Purpose:** Give slow applications extra time to start.

While the startup probe is running:

Liveness probe is ignored.

Readiness probe is ignored.

Once startup succeeds, Kubernetes begins running liveness and readiness probes normally.

**Example**

Use when

Applications take a long time to initialize.

You want to avoid CrashLoopBackOff during startup.




