# Experiment 4: Resource Allocation, Scheduling and Load Balancing
## Kubernetes Three-Node Cluster with kind

**Systems / Cloud Lab Coursework — KLE Technological University**

This experiment studies how Kubernetes schedules Pods with CPU and memory requests and limits, and how a Service exposes them as load-balancing backends.

This README documents the run on the existing **kind** cluster, using four execution screenshots.

---

## 1. Aim

To analyze resource allocation, Pod scheduling and load balancing in a three-node Kubernetes cluster.

## 2. Objectives

- Verify that all cluster nodes are Ready.
- Deploy nginx with CPU and memory requests and limits.
- Observe Pod distribution with 6 and 12 replicas.
- Create a NodePort Service and check its endpoints.
- Test access to the application through the Service.
- Clean up the experiment resources.

## 3. Environment and Tools

| Component | Observed details |
|---|---|
| Host shell | Windows PowerShell (`C:\Users\Admin\k8s-lab`) |
| Cluster | kind: 1 control-plane, 2 workers |
| Kubernetes version | v1.37.0 |
| Node OS | Debian GNU/Linux 13 (trixie) |
| Kernel | 6.18.54.1-microsoft-standard-WSL2 |
| Container runtime | containerd 2.3.4 |
| Node IPs | control-plane `172.18.0.4`, worker `172.18.0.2`, worker2 `172.18.0.3` |

**Configuration note:** The cluster already existed, so `kind create cluster` returned an "already exist" error. The existing cluster was used. Six `web` Pods from an earlier experiment were also still running.

## 4. Commands Used

### 4.1 Verify the cluster

```powershell
kubectl get nodes -o wide
```

Shows each node's status, role, version and IP address.

### 4.2 Create the Deployment

`deployment.yaml` (as given in the lab manual):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resource-demo
spec:
  replicas: 6
  selector:
    matchLabels:
      app: resource-demo
  template:
    metadata:
      labels:
        app: resource-demo
    spec:
      containers:
        - name: nginx
          image: nginx
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

```powershell
kubectl apply -f deployment.yaml
kubectl get pods -o wide
```

Requests are used by the scheduler to place Pods. Limits cap what each container may consume.

### 4.3 Scale to 12 replicas

```powershell
kubectl scale deployment resource-demo --replicas=12
kubectl get pods -o wide
```

### 4.4 Create the Service

`service.yaml` (as given in the lab manual):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: resource-demo
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```powershell
kubectl apply -f service.yaml
kubectl get services
kubectl get endpoints nginx-service
```

### 4.5 Test the application

```powershell
kubectl run test-curl --rm -i --tty --image=curlimages/curl -- http://nginx-service:80
kubectl port-forward service/nginx-service 30080:80
```

The first command requests the page from inside the cluster. The second makes it reachable at `http://localhost:30080`. Press `Ctrl+C` to stop forwarding.

### 4.6 Clean up

```powershell
kubectl delete service nginx-service
kubectl delete deployment resource-demo
```

## 5. Execution Screenshots

### Screenshot 1 — Nodes and 6-replica Deployment

<img width="1583" height="566" alt="01_nodes_wide_and_deployment_6_replicas" src="https://github.com/user-attachments/assets/4fcfc323-ab93-474a-87bb-8e703c3f8b5a" />


### Screenshot 2 — Scaling to 12, Service and endpoints

<img width="1471" height="627" alt="02_scale_to_12_service_and_endpoints" src="https://github.com/user-attachments/assets/fb3eb8b5-61c6-4141-b658-e488e8ceafdd" />


### Screenshot 3 — Service test with a curl Pod

<img width="1537" height="775" alt="03_service_test_with_curl_pod" src="https://github.com/user-attachments/assets/bb1b11c3-5892-4cc7-bd61-dfb661451baa" />


### Screenshot 4 — Port forwarding and cleanup

<img width="873" height="746" alt="04_port_forward_and_cleanup" src="https://github.com/user-attachments/assets/7afc2b72-f849-4c24-9bde-ac8fe97c43b2" />


## 6. Observed Results

| Check | Observed result |
|---|---|
| Cluster nodes | All 3 Ready |
| Service type | NodePort |
| Cluster IP | `10.96.58.123` |
| Ports | `80:30080/TCP` |
| Endpoints | 12 (3 listed + 9 more) |
| curl test | nginx welcome page returned |
| Port forwarding | Connections handled on port 30080 |
| Cleanup | Service and Deployment deleted |

### Pod distribution (`resource-demo`)

| Node | 6 replicas | 12 replicas |
|---|---:|---:|
| `kind-control-plane` | 0 | 0 |
| `kind-worker` | 3 | 6 |
| `kind-worker2` | 3 | 6 |

Some Pods were still `ContainerCreating` when the listings were captured. The 12 endpoints listed afterwards show that all replicas became ready.

### Resource allocation (calculated from the manifest)

| Replicas | CPU requests | Memory requests | CPU limits | Memory limits |
|---:|---:|---:|---:|---:|
| 1 | 100m | 64Mi | 200m | 128Mi |
| 6 | 600m | 384Mi | 1200m | 768Mi |
| 12 | 1200m | 768Mi | 2400m | 1536Mi |

## 7. Observation and Analysis

- **Scheduling:** Pods were divided equally between the two workers. None ran on the control-plane, which kind normally taints against ordinary workloads.
- **Load balancing:** The Service registered all 12 Pods as backends. A successful page response confirms access, but does not show how requests are distributed.
- **Port forwarding:** `kubectl port-forward` sends traffic to a single selected Pod, so it does not demonstrate load balancing.

## 8. Important Notes

1. `kubectl top`, `kubectl describe nodes`, events and EndpointSlices were not captured, so no utilization values are reported.
2. The curl output appears more than once because `kubectl` could not attach to the short-lived Pod and streamed its logs.
3. The Endpoints API shows a deprecation warning; `kubectl get endpointslices` is the newer command.
4. Direct access through `NODE-IP:30080` was not tested.

## 9. Conclusion

Nginx was deployed with defined resource requests and limits and scaled from **6 to 12 replicas**, spread equally across the two workers. A NodePort Service registered **12 endpoints** and served the application successfully. CPU and memory utilization was not measured in this run.

---

**End of Experiment 4**
