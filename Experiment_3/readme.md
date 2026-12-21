# Local Multi-Node Kubernetes Lab with kind and Docker Desktop
## Cluster Setup, Nginx Deployment, Scaling and Self-Healing

**Systems / Cloud Lab Coursework — KLE Technological University**

This experiment creates a local multi-node Kubernetes cluster using **kind** on **Docker Desktop**, deploys an **nginx** workload, scales it and observes how Kubernetes replaces a deleted Pod.

This README documents the run performed in **Windows PowerShell**, using the seven execution screenshots captured for it.

---

## 1. Aim

To create a three-node Kubernetes cluster locally, deploy and scale an nginx application, and observe ReplicaSet self-healing.

## 2. Objectives

- Verify that Docker Desktop and the Kubernetes command-line tools work.
- Create a cluster with one control-plane node and two worker nodes.
- Inspect cluster endpoints, node readiness and system Pods.
- Deploy nginx with 3 replicas and inspect Pod details.
- Scale the Deployment to 6 replicas.
- Delete a Pod and confirm that a replacement is created.

## 3. Environment and Tools

| Component | Observed details |
|---|---|
| Host shell | Windows PowerShell (`C:\Users\Admin\k8s-lab`) |
| Container platform | Docker Desktop 4.97.0 (244584) |
| Docker Engine | 29.9.2 (containerd v2.4.2, runc v1.5.2) |
| kubectl client | v1.36.1 (Kustomize v5.8.1) |
| kind | v0.33.0 (go1.26.7, windows/amd64) |
| Kubernetes node image | `kindest/node:v1.37.0` |
| Cluster context | `kind-kind` |
| API server | `https://127.0.0.1:7295` |
| Nodes | `kind-control-plane`, `kind-worker`, `kind-worker2` |
| Workload image | `docker.io/library/nginx` |

**Configuration note:** This lab runs on a local kind cluster backed by Docker Desktop. Each Kubernetes node is a Docker container, not a separate physical or virtual machine that you set up yourself.

## 4. Commands Used

Run the following commands in PowerShell.

### 4.1 Verify Docker

```powershell
docker version
docker run hello-world
```

Checks the Docker client and server connection, then confirms that an image can be pulled and run.

### 4.2 Check CLI versions

```powershell
kubectl version --client
kind version
```

Displays the installed versions of `kubectl` and `kind`.

### 4.3 Create the working directory and configuration

```powershell
mkdir k8s-lab
cd k8s-lab
notepad kind-config.yaml
Get-ChildItem
```

A configuration for one control-plane node and two workers looks like this:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

### 4.4 Create the cluster

```powershell
kind create cluster --config kind-config.yaml
```

Creates the nodes, installs networking (CNI) and a StorageClass, and switches the active context to `kind-kind`.

### 4.5 Inspect the cluster

```powershell
kubectl cluster-info --context kind-kind
kubectl get nodes
docker ps
kubectl get pods -n kube-system -o wide
```

Shows the cluster endpoints, node status, the containers backing the nodes and the system Pods.

### 4.6 Deploy nginx

```powershell
kubectl create deployment web --image=nginx --replicas=3
kubectl get deployments
kubectl get pods -o wide
```

Creates a Deployment named `web` and shows which node each Pod runs on.

### 4.7 Inspect a Pod

```powershell
kubectl describe pod web-5fc9f4bf66-6bm4p
```

Displays the container ID, image digest, QoS class, owner ReplicaSet and events. Pod names differ on every run, so use a name from your own output.

### 4.8 Scale and test self-healing

```powershell
kubectl scale deployment web --replicas=6
kubectl get pods -o wide
kubectl delete pod web-5fc9f4bf66-6bm4p
kubectl get pods
```

Increases the replica count to 6, deletes one Pod and checks that a new one takes its place.

## 5. Execution Screenshots

The screenshots below are the original captured terminal outputs.

### Screenshot 1 — Docker version and hello-world test

<img width="1582" height="847" alt="01_docker_version_and_hello_world" src="https://github.com/user-attachments/assets/6021dee9-0fcd-44e8-ac23-79f031d32c3e" />


### Screenshot 2 — kubectl and kind versions, lab folder

<img width="1585" height="747" alt="02_kubectl_kind_versions_and_lab_folder" src="https://github.com/user-attachments/assets/1cfb4176-9ccf-4eda-853c-244fb4347f7d" />


### Screenshot 3 — Configuration and cluster creation

<img width="801" height="723" alt="03_kind_config_file_and_create_cluster" src="https://github.com/user-attachments/assets/91bf22a3-d8f8-4a72-bd8b-3e47a77ce0e0" />


### Screenshot 4 — Cluster info, nodes, containers and system Pods

<img width="1351" height="850" alt="04_cluster_info_nodes_docker_ps_system_pods" src="https://github.com/user-attachments/assets/1840737c-5357-4dc8-a382-89e092b7ffdc" />


### Screenshot 5 — nginx Deployment and Pod placement

<img width="1127" height="291" alt="05_nginx_deployment_3_replicas_pod_placement" src="https://github.com/user-attachments/assets/5a811a5d-099d-4a77-834a-30651c227ee1" />


### Screenshot 6 — Detailed Pod inspection

<img width="1050" height="766" alt="06_describe_pod_details" src="https://github.com/user-attachments/assets/51ac3d1b-eb92-47d9-95fa-720872a3e941" />


### Screenshot 7 — Pod events, scaling and self-healing

<img width="1593" height="854" alt="07_pod_events_scale_to_6_and_self_healing" src="https://github.com/user-attachments/assets/91aaccb1-6068-4372-9261-f242a4ec287b" />


## 6. Observed Results

| Check | Observed result |
|---|---|
| Docker smoke test | `Hello from Docker!` |
| Cluster nodes | 3 nodes Ready, v1.37.0 |
| Initial rollout | 3/3 Pods Running, 0 restarts |
| Initial Pods | `web-5fc9f4bf66-` `6bm4p`, `8d6dj`, `wtrbg` |
| Scaled rollout | 6 Pods Running (1/1 Ready), 0 restarts |
| Deleted Pod | `web-5fc9f4bf66-6bm4p` |
| Replacement Pod | `web-5fc9f4bf66-bkrvs` |

### Meaning of the results

- **Ready node:** The node is healthy and can accept Pods.
- **Replica:** One of several identical copies of a Pod.
- **Scaling:** Changing the desired number of replicas.
- **Self-healing:** The ReplicaSet creates a new Pod when the actual count falls below the desired count.

## 7. Observation and Comparison

| Parameter | Before scaling | After scaling |
|---|---|---|
| Desired replicas | 3 | 6 |
| Running Pods | 3 | 6 |
| Pods on `kind-worker2` | 2 | 3 |
| Pods on `kind-worker` | 1 | 3 |

The initial placement was 2 to 1 across the workers, and the six-replica placement was 3 to 3.

## 8. Important Notes

1. The results come from a single local run on Windows with Docker Desktop.
2. No external Service or Ingress was created, and no performance benchmarks were collected.
3. The scheduler does not guarantee an even spread of Pods across workers.
4. kubectl v1.36.1 and cluster v1.37.0 are within the supported one-minor-version skew.
5. Pod names and IP addresses are temporary and will differ in another run.

## 9. Conclusion

A three-node Kubernetes cluster was created with **kind v0.33.0** on Docker Desktop, running **Kubernetes v1.37.0**. The nginx Deployment was scaled from **3 to 6 replicas**, and a deleted Pod was automatically replaced, demonstrating ReplicaSet self-healing.

---

**End of Local kind Kubernetes Lab**
