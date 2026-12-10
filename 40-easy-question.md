# Kubernetes Pod Troubleshooting – Interview Q&A

A practical, interview-style collection of 40 Kubernetes troubleshooting questions and concise answers.

## 1. Pod and Container Troubleshooting

### 1. What is your first command when a pod is broken?

My first command would be:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

I would check the **Events section** at the bottom to identify any errors or warnings. Then I would check the **container logs** using `kubectl logs` to understand what went wrong.

### 2. What does **CrashLoopBackOff** mean?

It means the container starts, exits, and keeps getting restarted by Kubernetes. With every failed restart, Kubernetes increases the waiting time using an **exponential backoff** mechanism, up to approximately 5 minutes.

### 3. How do you see logs of a crashed container?

I would use:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

This shows the logs from the previously terminated container instance, rather than the current container instance.

### 4. What are the common causes of **CrashLoopBackOff**?

The common causes are application errors, missing configurations or **Secrets**, an incorrect startup command, failing liveness probes, or an unavailable dependency such as a database or external API.

### 5. What does **OOMKilled** mean?

It means the container consumed more memory than its configured **memory limit**, so the Linux kernel killed the process. It is commonly associated with exit code 137.

### 6. How do you fix **OOMKilled**?

First, I would check the actual **memory usage** using:

```bash
kubectl top pod <pod-name> -n <namespace>
```

Then I would check the configured memory **limits**. Based on the findings, I would either increase the **memory limit** or fix the application's memory consumption. For Java applications, I would also ensure the **JVM heap size** stays below the container **memory limit**, leaving enough room for other memory overhead.

### 7. What do exit codes 1, 137, and 143 mean?

- **Exit code 1:** Application error. The application exited because of a failure.
- **Exit code 137:** **SIGKILL**. The process was forcefully terminated, often due to **OOMKilled**.
- **Exit code 143:** **SIGTERM**. The process received a termination signal, commonly during a graceful Kubernetes shutdown.

### 8. What is **ImagePullBackOff**?

It means Kubernetes is unable to pull the container image from the registry and is backing off between retry attempts.

### 9. What are the common causes of **ImagePullBackOff**?

The common causes are an incorrect image name or tag, a private registry without the required `**imagePullSecret**`, **registry rate limits**, or **network connectivity** issues preventing access to the container registry.

### 10. Why is a pod stuck in **Pending**?

It means the Kubernetes **scheduler** cannot find a suitable node to schedule the pod. Common reasons include **insufficient CPU** or memory, **node taints**, **node selectors**, **affinity rules**, or an **unbound** **PersistentVolumeClaim** (**PVC**).

### 11. How do you check why a pod is **Pending**?

I would run:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Then I would check the **Events section** for messages such as `**FailedScheduling**`, `**Insufficient cpu**`, `**Insufficient memory**`, or `**unbound** PersistentVolumeClaims`.

### 12. What is the difference between **requests** and **limits** when troubleshooting?

**Requests** define the resources a container is expected to need. The Kubernetes scheduler uses CPU and memory requests to determine whether a node has sufficient allocatable resources to schedule the pod.

**Limits** define the maximum resources a container can consume.

**CPU limit**: Can cause CPU throttling when the container reaches its limit.

**Memory limit**: Exceeding the limit can result in OOMKilled.

**Remember**: Requests influence scheduling, CPU limits cause throttling, and memory limits can cause OOMKilled.

### 13. Why is my application slow even when CPU usage looks low?

One possible reason is **CPU throttling** due to a low **CPU limit**. Average CPU usage might look low, but the container could still be hitting its CPU quota. I would check **CPU throttling** metrics rather than looking only at average CPU usage.

### 14. What is **CreateContainerConfigError**?

It usually means Kubernetes cannot create the container because a referenced **ConfigMap** or Secret, or one of its required keys, is missing or incorrectly configured.

### 15. Why is a pod stuck in **ContainerCreating**?

ContainerCreating means the pod has been scheduled to a node, but Kubernetes is still preparing the container before starting it.

The common reasons are volume attachment or mount failures, slow image pulls, or CNI networking issues such as IP address exhaustion.

I would start with `kubectl describe pod` and check the Events section to identify whether the problem is related to storage, image pulling, or networking. Then I would troubleshoot the specific component responsible.

Important distinction:
- **Pending** → Pod has not yet been successfully scheduled or is waiting for other prerequisites.
- **ContainerCreating** → Pod is scheduled, but its container setup is still in progress.

### 16. Why is a pod Running but not Ready?

It means the container is running, but its **readiness probe** is failing. As a result, the pod is not considered ready and does not receive traffic through a Kubernetes **Service**.

### 17. What is the difference between liveness, readiness, and startup probes?

- **Liveness probe:** Checks whether the container is alive. If it fails repeatedly, Kubernetes restarts the container.
- **Readiness probe:** Checks whether the application is ready to receive traffic. If it fails, the pod is removed from **Service endpoints**.
- **Startup probe:** Protects applications that take longer to start. Liveness and readiness checks are held back until the **startup probe** succeeds.

### 18. What is a classic mistake when configuring probes?

A common mistake is configuring a **liveness probe** that checks an external dependency such as a database or another **service**, or setting an overly short timeout.

If that dependency becomes slow, Kubernetes may unnecessarily restart healthy application containers. I would keep liveness checks focused on the application's own health and use readiness checks for dependency availability where appropriate.

## 2. Services, Networking and Ingress

### 19. A **Service** is not receiving traffic. What would you check first?

I would first check the **EndpointSlices**:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=<service-name> -n <namespace>
```

If there are no ready endpoints, I would verify whether the **Service selector** labels match the **pod labels** and whether the pods are Ready.

### 20. How do you test a **Service** from inside the Kubernetes cluster?

I would start a temporary pod and test the **Service** using `wget` or `nslookup`.

```bash
kubectl run tmp --rm -it --image=busybox --restart=Never -- sh
```

Once inside the pod, I would run:

```bash
wget -O- http://<service-name>.<namespace>.svc.cluster.local:<port>
```

Or:

```bash
nslookup <service-name>.<namespace>.svc.cluster.local
```

This helps verify **Service** connectivity and **DNS resolution** from inside the cluster.

### 21. How do you troubleshoot DNS problems in Kubernetes?

First, I would test **DNS resolution** using:

```bash
nslookup <service-name>
```

Then I would check whether **CoreDNS** pods are running properly and inspect their logs.

```bash
kubectl get pods -n kube-system
kubectl logs -n kube-system <coredns-pod-name>
```

I would also check the DNS configuration inside the application pod:

```bash
cat /etc/resolv.conf
```

This helps identify whether the issue is related to **CoreDNS**, DNS configuration, or **Service** name resolution.

### 22. What is the full DNS name of a Kubernetes **Service**?

The full DNS name of a **Service** follows this format:

```text
<service-name>.<namespace>.svc.cluster.local
```

For example:

```text
my-svc.my-namespace.svc.cluster.local
```

When accessing a **Service** from another namespace, I can use at least `**service**-name.namespace` to resolve it.

### 23. What do HTTP 502, 503, and 504 errors from Ingress mean?

I would investigate the backend application and **Service** configuration.

- **502 Bad Gateway:** The **Ingress controller** received an invalid response from the backend.
- **503 **Service** Unavailable:** No available **backend endpoints** or the backend **Service** is unavailable.
- **504 Gateway Timeout:** The backend took too long to respond.

I would check whether backend pods are Ready, verify the **Service** port and `**targetPort**`, and investigate **Ingress controller** timeout settings.

### 24. What does kubectl port-forward help with?

It allows me to access a pod or **Service** directly from my local machine without going through the **Ingress controller** or external LoadBalancer.

For example:

```bash
kubectl port-forward pod/<pod-name> 8080:80 -n <namespace>
```

I can then access the application at `http://localhost:8080`.

## 3. Node and Resource Troubleshooting

### 25. What is kubectl debug?

It allows me to troubleshoot running workloads or nodes using debugging containers.

For example, I can attach an **ephemeral debug container** to an existing pod or start a **privileged debugging pod** on a node.

```bash
kubectl debug -it <pod-name> --image=busybox --target=<container-name> -n <namespace>
```

For node troubleshooting:

```bash
kubectl debug node/<node-name> -it --image=ubuntu
```

### 26. A node is **NotReady**. What do you check?

I would check the node conditions and investigate **kubelet** status and logs, the **container runtime**, **disk space**, memory, and **network connectivity** on that node.

```bash
kubectl describe node <node-name>
kubectl get nodes
```

If I have node access, I would also check:

```bash
systemctl status kubelet
journalctl -u kubelet
```

### 27. What does DiskPressure mean?

It means the node is running low on available **disk space** or **inodes**. Kubernetes may evict pods and prevent new pods from being scheduled on that node until the disk pressure is resolved.

### 28. Why were my pods evicted?

Pods can be evicted due to node resource pressure, such as **insufficient memory** or **disk space**. They can also be preempted when a higher-priority pod needs resources.

Under resource pressure, **BestEffort** pods are generally the first to be evicted, followed by other pods depending on their resource usage and priority.

### 29. What are the Kubernetes QoS classes?

Kubernetes has three Quality of **Service** classes:

- **Guaranteed:** CPU and memory **requests** are equal to their **limits** for every container in the pod.
- **Burstable:** At least one resource request or limit is specified, but the pod does not meet **Guaranteed** criteria.
- **BestEffort:** No CPU or memory **requests** or **limits** are specified.

**Guaranteed** pods generally receive the highest protection against eviction during resource pressure, while **BestEffort** pods are more likely to be evicted.

## 4. **Deployment** and Application Troubleshooting

### 30. A **Deployment** rollout is stuck. Why?

I would first check the **rollout status**:

```bash
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

Then I would inspect the new **ReplicaSet** and its pods. Common reasons include failing probes, an incorrect image, insufficient resources, or namespace **ResourceQuota** restrictions.

### 31. How do you roll back a **Deployment** quickly?

I would use:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

This rolls back the **Deployment** to its previous revision. After that, I would investigate the **root cause** before attempting another **deployment**.

### 32. What is a **ResourceQuota** error?

It means the namespace has reached its configured CPU, memory, or object-count quota, so Kubernetes rejects new resource creation **requests**.

I would check the namespace quota using:

```bash
kubectl describe resourcequota -n <namespace>
```

### 33. Why is a pod stuck in **Terminating**?

Common reasons include a finalizer preventing deletion, an unresponsive or unreachable node, or an application process that is not responding to **SIGTERM**.

I would investigate the **finalizers**, node status, and application shutdown behavior. **Force deletion** should be considered only as a last resort.

### 34. Why is a namespace stuck in **Terminating**?

It usually happens when resources inside the namespace have **finalizers** that are not being cleared, often because the controller responsible for cleanup is unavailable.

I would identify the resources with **pending** **finalizers** and investigate the missing or unhealthy controller before considering finalizer removal.

## 5. Security and RBAC Troubleshooting

### 35. The application gets Forbidden errors from the Kubernetes API. What do you check?

I would check the RBAC configuration because the **ServiceAccount** used by the application may not have the required permissions through a **RoleBinding** or **ClusterRoleBinding**.

I would test the permissions using:

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:<namespace>:<service-account> \
  -n <namespace>
```

This helps identify whether the **ServiceAccount** has permission to perform the requested operation.

### 36. How do you identify whether a **NetworkPolicy** is blocking traffic?

I would check the NetworkPolicies applied to the namespace and verify which pods they select.

```bash
kubectl get networkpolicy -n <namespace>
kubectl describe networkpolicy <policy-name> -n <namespace>
```

Once a pod is selected by an applicable policy, only traffic explicitly allowed by the policies gets through. I would also verify **DNS egress** rules because blocking DNS traffic can break **service** discovery.

## 6. Monitoring and General Troubleshooting

### 37. How do you find what changed before an issue started?

I would check recent Kubernetes events, **Deployment** rollout history, and Git or **GitOps diffs** to identify recent configuration or application changes.

```bash
kubectl get events --sort-by=.metadata.creationTimestamp -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
```

I would also review recent commits and configuration changes to narrow down the **root cause**.

### 38. Which Kubernetes metrics help you the most during troubleshooting?

The metrics I would focus on are:

- Container restart counts.
- **OOMKilled** events.
- **CPU throttling**.
- **Pending** pod count.
- Node conditions.
- Memory and CPU utilization.
- Pod readiness and availability.

These metrics help identify application failures, resource bottlenecks, and cluster-level issues.

### 39. What are some useful tools beyond kubectl?

Some useful tools I use or would consider are:

- **k9s:** Terminal-based UI for exploring and troubleshooting Kubernetes resources.
- **kubectx:** Quickly switch between Kubernetes contexts.
- **kubens:** Quickly switch between namespaces.
- **Lens:** Graphical interface for monitoring and managing Kubernetes clusters.

These tools make day-to-day troubleshooting faster and easier.

### 40. What is your top troubleshooting rule in Kubernetes?

My first rule is to check pod events and **previous container** logs before making any changes.

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

Most of the time, these two commands provide useful clues about the **root cause**. I always try to identify the actual problem before restarting or deleting pods.

---

## Quick Troubleshooting Mindset

**My approach is to identify the failure, collect evidence, isolate the **root cause**, and then apply the fix.**

I avoid randomly restarting pods because that can hide the actual issue without fixing it.
