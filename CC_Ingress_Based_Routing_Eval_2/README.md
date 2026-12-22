# Kubernetes Lab: Ingress-Based Routing for Multiple Applications

**Experiment Title:** Implementation of Path-Based Ingress Routing for Multi-Application Deployment on Local Kubernetes (Kind)  
**Author:** Joshua Dasari  
**Environment:** Linux / WSL2, Kind v0.25.0, Kubernetes v1.31.2, Docker 28.x, NGINX Ingress Controller v1.15.1  

---

## 1. Objective

The objective of this lab is to deploy two heterogeneous real-world applications into a local Kubernetes (**Kind**) cluster and expose them securely and efficiently behind a **single NGINX Ingress Controller** using **path-based prefix routing**:

1. **Finpay**: A high-performance campus digital wallet application built with **Java 17** (in-memory atomic double-entry ledger, built-in Java HTTP server, JSON REST APIs, and responsive glassmorphic frontend).
   - Expected Routing: `http://localhost:8080/finpay`
2. **TalentHub**: A comprehensive campus placement management application built with **Python 3.12 / Flask**, Jinja2 templates, session-based authentication, and a **SQLite** database.
   - Expected Routing: `http://localhost:8080/talenthub`

In addition, this lab demonstrates **Persistent Storage** in Kubernetes by decoupling TalentHub's SQLite state from ephemeral Pod lifecycles using a **PersistentVolumeClaim (PVC)**.

---

## 2. System Architecture

```mermaid
flowchart TD
    User([Client / Browser / curl]) -->|http://localhost:8080| KindHostPort["Kind Node Port Mapping<br/>(Host 8080 -> Container 80)"]

    subgraph KindCluster ["Kind Kubernetes Cluster (kind-kind)"]
        subgraph IngressLayer ["Ingress Layer"]
            IngressController["NGINX Ingress Controller Pod<br/>(Namespace: ingress-nginx)"]
            IngressRule{"multi-app-ingress<br/>Path Router"}
        end

        subgraph ServiceLayer ["Internal Services (ClusterIP)"]
            FinpaySVC["finpay-service:8080<br/>(Type: ClusterIP)"]
            TalentSVC["talenthub-service:5000<br/>(Type: ClusterIP)"]
        end

        subgraph Workloads ["Application Deployments & Pods"]
            FinpayPod["Finpay Pod<br/>(Java 17 runtime, port 8080)<br/>In-Memory Store"]
            TalentPod["TalentHub Pod<br/>(Python 3.12 Flask, port 5000)<br/>DispatcherMiddleware"]
        end

        subgraph StorageLayer ["Persistent Storage Layer"]
            TalentPVC["PersistentVolumeClaim<br/>(talenthub-pvc, 500Mi)"]
            LocalPV["Local-Path StorageClass / PV<br/>(Mounted at /data/talenthub.db)"]
        end
    end

    KindHostPort --> IngressController
    IngressController --> IngressRule
    IngressRule -->|Path: /finpay| FinpaySVC
    IngressRule -->|Path: /talenthub| TalentSVC

    FinpaySVC --> FinpayPod
    TalentSVC --> TalentPod

    TalentPod <--> TalentPVC
    TalentPVC <--> LocalPV
```

---

## 3. Core Kubernetes Concepts Explained

### 1. Kind (Kubernetes in Docker)
Kind is a tool for running local Kubernetes clusters using Docker containers as cluster "nodes". Instead of spinning up full virtual machines (as Minikube or Vagrant might), Kind executes `containerd`, `systemd`, `kubelet`, and `kubeadm` inside a Docker container.
- In this lab, we created a cluster with `kind-config.yaml` specifying `extraPortMappings` so that host port `8080` forwards directly to container port `80` on the node, where the Ingress Controller binds.

### 2. Pod vs. Container
- A **Container** is an isolated runtime process running from a container image with its own filesystem, cgroups, and namespaces.
- A **Pod** is the smallest deployable atomic unit in Kubernetes. It encapsulates one or more containers that share the exact same network namespace (IP address and port space) and storage volumes.

### 3. Deployment and ReplicaSet
- A **Deployment** provides declarative updates for Pods. You describe a desired state (e.g. 1 replica of `finpay:latest`), and the Deployment Controller manages an underlying **ReplicaSet** to achieve that state. If a Pod crashes or a node fails, the ReplicaSet immediately schedules a new replacement Pod.

### 4. Service (ClusterIP)
Pods are ephemeral—their IP addresses change whenever they are restarted or rescheduled. A **Service** provides:
- A stable virtual IP address (**ClusterIP**) and DNS name (`finpay-service.default.svc.cluster.local`).
- Automatic Layer 4 TCP load balancing across matching Pods using label selectors (`app: finpay`).
- Service discovery within the Kubernetes cluster.

### 5. Ingress Resource vs. Ingress Controller
- An **Ingress Resource** is a declarative Kubernetes configuration file (YAML) defining routing rules, hostnames, paths, and target backend services.
- An **Ingress Controller** is the actual operational software (here, **ingress-nginx**) that monitors the Kubernetes API for Ingress resources, compiles their rules into an active NGINX reverse proxy configuration, and routes incoming traffic.

### 6. PersistentVolume (PV) and PersistentVolumeClaim (PVC)
- A **PersistentVolume (PV)** is a piece of storage provisioned in the cluster (e.g., local disk, cloud SSD, NFS).
- A **PersistentVolumeClaim (PVC)** is a user's request for storage with specific capacity and access modes (`ReadWriteOnce`).
- In this lab, Kind's dynamic `standard` StorageClass (Rancher `local-path-provisioner`) automatically provisions a PV bound to `talenthub-pvc`. This mounts `/data` inside the TalentHub Pod, ensuring that `talenthub.db` survives Pod deletion.

---

## 4. Key Engineering Problem: Prefix-Based Path Routing

When deploying applications under subpaths (like `/finpay` and `/talenthub`), simple NGINX URL rewriting often breaks frontend assets, API calls, and redirects:
1. **Root-relative paths**: If an HTML file requests `/style.css`, the browser requests `http://localhost:8080/style.css` instead of `http://localhost:8080/finpay/style.css`, causing 404 errors.
2. **Dynamic Redirects**: If a backend redirects to `/login`, the browser lands on `http://localhost:8080/login` instead of `http://localhost:8080/talenthub/login`.

### Solution Architecture
Instead of brittle and error-prone regex rewriting rules in Ingress annotations, both applications were engineered to natively understand their base paths:

#### 1. Finpay (Java HTTP Server)
- **Frontend (`public/index.html`)**: Dynamic API base detection:
  ```javascript
  const apiBase = window.location.pathname.startsWith('/finpay') ? '/finpay/api' : '/api';
  ```
- **Backend (`src/Main.java`, `src/Api.java`)**: The built-in Java HttpServer registers handlers for both `/finpay` and `/`, automatically stripping the prefix when routing internal API calls while preserving the original request path.

#### 2. TalentHub (Python Flask)
- Flask uses WSGI `SCRIPT_NAME` to determine its base URL prefix. By wrapping the Flask app in `werkzeug.middleware.dispatcher.DispatcherMiddleware`:
  ```python
  from werkzeug.middleware.dispatcher import DispatcherMiddleware
  app.wsgi_app = DispatcherMiddleware(app.wsgi_app, {
      '/talenthub': app.wsgi_app
  })
  ```
- **Result**: Flask's `url_for()`, static asset generators, and `redirect()` calls automatically prepend `/talenthub` (e.g. `url_for('login')` generates `/talenthub/login` seamlessly).

---

## 5. Project Directory Structure

```text
/home/akash_td/CloudComputing_Lab/Eval2/
├── kind-config.yaml               # Kind cluster definition with host port mappings
├── finpay/
│   ├── Dockerfile                 # Multi-stage Java build (Eclipse Temurin JDK -> JRE)
│   ├── src/                       # Java source code (Main, Api, Store, Auth, etc.)
│   └── public/                    # Web frontend assets (index.html)
├── talenthub/
│   ├── Dockerfile                 # Python 3.12-slim containerization
│   ├── app.py                     # Flask application with DispatcherMiddleware & PVC db path
│   ├── requirements.txt           # Python dependencies (Flask, Werkzeug)
│   ├── templates/                 # Jinja2 HTML templates
│   └── static/                    # CSS, JavaScript, and branding assets
├── kubernetes/
│   ├── finpay-deployment.yaml     # Finpay Deployment (port 8080, health probes)
│   ├── finpay-service.yaml        # Finpay ClusterIP Service
│   ├── talenthub-pvc.yaml         # 500Mi PersistentVolumeClaim for SQLite database
│   ├── talenthub-deployment.yaml  # TalentHub Deployment (port 5000, volume mount /data)
│   ├── talenthub-service.yaml     # TalentHub ClusterIP Service
│   └── ingress.yaml               # NGINX Ingress rules routing /finpay and /talenthub
└── README.md                      # Comprehensive lab report and viva guide
```

---

## 6. Step-by-Step Reproduction Guide

### Step 1: Create Kind Cluster with Port Mappings
Create `kind-config.yaml`:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80
    hostPort: 8080
    protocol: TCP
  - containerPort: 443
    hostPort: 8443
    protocol: TCP
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
```
Launch the cluster:
```bash
kind create cluster --config kind-config.yaml --name kind
kubectl cluster-info --context kind-kind
```

### Step 2: Build Docker Images Locally
```bash
# Build Finpay (Multi-stage Java build)
docker build -t finpay:latest ./finpay

# Build TalentHub (Python Flask)
docker build -t talenthub:latest ./talenthub
```

### Step 3: Load Docker Images into Kind
Kind does not pull from the host Docker daemon automatically; images must be pre-loaded:
```bash
kind load docker-image finpay:latest --name kind
kind load docker-image talenthub:latest --name kind
```

Verify images inside Kind node:
```bash
docker exec kind-control-plane crictl images | grep -E "finpay|talenthub"
```

### Step 4: Install NGINX Ingress Controller for Kind
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait until Ingress Controller pod is Ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### Step 5: Deploy Application Manifests
```bash
# Apply PVC, Deployments, Services, and Ingress
kubectl apply -f kubernetes/talenthub-pvc.yaml
kubectl apply -f kubernetes/finpay-deployment.yaml
kubectl apply -f kubernetes/finpay-service.yaml
kubectl apply -f kubernetes/talenthub-deployment.yaml
kubectl apply -f kubernetes/talenthub-service.yaml
kubectl apply -f kubernetes/ingress.yaml
```

Wait for all application Pods to be Ready:
```bash
kubectl wait --for=condition=ready pod -l app=finpay --timeout=60s
kubectl wait --for=condition=ready pod -l app=talenthub --timeout=60s
```

---

## 7. Verification and Testing Results

### A. Cluster Resources Verification
```bash
$ kubectl get pods,svc,pvc,ingress -A
NAMESPACE            NAME                                             READY   STATUS    RESTARTS   AGE
default              pod/finpay-cc64bd7d5-l4v6b                       1/1     Running   0          18m
default              pod/talenthub-6fd9b969f7-wp86j                   1/1     Running   0          6m
ingress-nginx        pod/ingress-nginx-controller-8bf94c74f-xbj7c     1/1     Running   0          22m
local-path-storage   pod/local-path-provisioner-57c5987fd4-f7g5h      1/1     Running   0          28m

NAMESPACE   NAME                                  STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
default     persistentvolumeclaim/talenthub-pvc   Bound    pvc-760481ea-4612-4e7d-8413-4fc740f36a58   500Mi      RWO            standard       18m

NAMESPACE   NAME                        TYPE        CLUSTER-IP      PORT(S)    AGE
default     service/finpay-service      ClusterIP   10.96.148.225   8080/TCP   18m
default     service/talenthub-service   ClusterIP   10.96.12.101    5000/TCP   18m

NAMESPACE   NAME                                          CLASS   HOSTS   ADDRESS     PORTS   AGE
default     ingress.networking.k8s.io/multi-app-ingress   nginx   *       localhost   80      18m
```

### B. Finpay Route Testing (`/finpay`)
```bash
# 1. Homepage loads successfully (HTTP 200)
$ curl -i http://localhost:8080/finpay
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 34222
...
<title>FinPay — The campus wallet that pays you back</title>

# 2. API endpoint returns valid JSON merchants list
$ curl -s http://localhost:8080/finpay/api/merchants
[{"id":101,"name":"Campus Café","category":"FOOD","icon":"☕","rateBp":500},
 {"id":102,"name":"Biryani Junction","category":"FOOD","icon":"🍛","rateBp":500},
 {"id":103,"name":"FreshMart","category":"GROCERY","icon":"🛒","rateBp":300}]

# 3. User Authentication via POST API
$ curl -i -c cookie.txt -X POST http://localhost:8080/finpay/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"aarav@college.edu","password":"Student@123"}'
HTTP/1.1 200 OK
Set-cookie: finpay_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...; Path=/; HttpOnly; SameSite=Strict
{"id":112,"fullName":"Aarav Sharma","email":"aarav@college.edu","phone":"9876543210","role":"STUDENT"}

# 4. Fetch Wallet Details with JWT Cookie
$ curl -s -b cookie.txt http://localhost:8080/finpay/api/wallet
{"walletId":113,"balanceInPaise":301046,"tier":"PRIME","tierMultiplierPercent":125}
```

### C. TalentHub Route Testing (`/talenthub`)
```bash
# 1. Root redirect and login page
$ curl -i http://localhost:8080/talenthub
HTTP/1.1 308 PERMANENT REDIRECT
Location: http://localhost:8080/talenthub/

$ curl -i http://localhost:8080/talenthub/login
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
...
<title>Login — Campus Placement Portal</title>

# 2. Login as Demo Student
$ curl -i -c talent_cookie.txt \
  -d "email=alice@student.in&password=student123" \
  -X POST http://localhost:8080/talenthub/login
HTTP/1.1 302 FOUND
Location: /talenthub/dashboard
Set-Cookie: session=...; HttpOnly; Path=/

# 3. Access Student Dashboard
$ curl -i -L -b talent_cookie.txt http://localhost:8080/talenthub/dashboard
HTTP/1.1 200 OK
...
<title>Student Dashboard — Campus Placement Portal</title>
```

### D. Storage Persistence Across Pod Restarts
To prove that TalentHub's SQLite database is truly persistent:
1. Register a new user:
   ```bash
   curl -i -d "name=TestPersistence Student&email=test_persist@student.in&password=testpass123&role=student&department=CSE&cgpa=9.0&usn=1MS21CS999" \
     -X POST http://localhost:8080/talenthub/register
   # Result: HTTP 302 -> Registration successful
   ```
2. Delete the active TalentHub Pod:
   ```bash
   kubectl delete pod -l app=talenthub
   # Result: pod "talenthub-6fd9b969f7-wp86j" deleted
   ```
3. Wait for the new Pod to boot up:
   ```bash
   kubectl wait --for=condition=ready pod -l app=talenthub --timeout=30s
   ```
4. Authenticate using the newly created user credentials on the fresh Pod:
   ```bash
   curl -i -d "email=test_persist@student.in&password=testpass123" \
     -X POST http://localhost:8080/talenthub/login
   # Result: HTTP 302 FOUND -> Location: /talenthub/dashboard
   ```
**Conclusion:** The database persisted seamlessly on the PersistentVolumeClaim across complete container termination and replacement.

---

## 8. Conclusion
The Kubernetes Ingress Lab was completed successfully with zero mock services. Both real applications—**Finpay** (Java 17) and **TalentHub** (Python Flask + SQLite)—are live, healthy, and accessible via path-based routing under `http://localhost:8080/finpay` and `http://localhost:8080/talenthub`. All assets, API calls, user authentication sessions, and storage persistence were verified and documented.
