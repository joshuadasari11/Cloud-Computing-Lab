# 👥 Teammate Reference Guide: Kubernetes Multi-App Ingress Lab

Welcome to the team! This document is written to give you a complete, crystal-clear understanding of our **Kubernetes Ingress Lab** without needing to read thousands of lines of code or complex Kubernetes documentation.

---

## 🎯 1. The Big Picture: What Did We Build?

Imagine you have two completely different projects built with different programming languages:
1. **Finpay**: A digital wallet web app written in **Java 17** (in-memory ledger, uses port `8080`).
2. **TalentHub**: A campus placement portal written in **Python 3.12 / Flask** with a **SQLite** database (uses port `5000`).

In production, you do **not** want users typing different port numbers like `localhost:8080` for one app and `localhost:5000` for another. You also don't want to buy two separate domain names or public IP addresses.

### The Solution:
We deployed **both apps inside a local Kubernetes cluster (Kind)** and put a **single NGINX Ingress Controller** in front of them. Now, everything is accessed through **one single URL**:
- `http://localhost:8080/finpay` ➔ Automatically routed to the Java app
- `http://localhost:8080/talenthub` ➔ Automatically routed to the Python Flask app

---

## 🏗️ 2. High-Level Architecture (How It Works)

```mermaid
flowchart TD
    User["Browser / Client<br/>(http://localhost:8080)"] -->|Port 8080| HostMapping["Kind Port Forwarding<br/>(Host 8080 ➔ Node 80)"]

    subgraph KindCluster ["Kind Kubernetes Cluster"]
        subgraph IngressNginx ["Ingress Layer"]
            Controller["NGINX Ingress Controller Pod"]
            Rule{"Ingress Routing Rules"}
        end

        subgraph K8sServices ["Kubernetes Services (ClusterIP)"]
            FinSVC["finpay-service:8080"]
            TalentSVC["talenthub-service:5000"]
        end

        subgraph ApplicationPods ["Application Pods"]
            FinPod["Finpay Pod<br/>(Java 17 Runtime)"]
            TalentPod["TalentHub Pod<br/>(Python Flask Runtime)"]
        end

        subgraph Storage ["Persistent Storage"]
            PVC["PersistentVolumeClaim (talenthub-pvc)"]
            Disk[("SQLite Database<br/>/data/talenthub.db")]
        end
    end

    HostMapping --> Controller
    Controller --> Rule
    Rule -->|Path: /finpay| FinSVC
    Rule -->|Path: /talenthub| TalentSVC
    FinSVC --> FinPod
    TalentSVC --> TalentPod
    TalentPod <--> PVC
    PVC <--> Disk
```

---

## 🧩 3. Key Concepts Explained in Plain English

| Component | What is it in this project? | Why do we need it? |
| :--- | :--- | :--- |
| **Kind** | *Kubernetes in Docker* | Runs a lightweight Kubernetes cluster on your laptop inside Docker containers instead of heavy virtual machines. |
| **Pod** | The running container(s) | The smallest unit in Kubernetes. We have 1 Pod for Finpay and 1 Pod for TalentHub. |
| **Deployment** | The Pod manager / supervisor | Ensures our Pod stays alive. If a Pod crashes or gets killed, the Deployment automatically starts a brand-new replacement Pod within seconds. |
| **Service (ClusterIP)** | The internal router / stable IP | Pods have temporary IP addresses that change when recreated. A Service provides a fixed internal name (e.g. `finpay-service`) and forwards traffic to the live Pod. |
| **Ingress Controller** | NGINX reverse proxy | The traffic cop standing at the front door. It looks at the incoming URL path and decides whether to send traffic to `finpay-service` or `talenthub-service`. |
| **PVC (Storage)** | Virtual hard disk claim | Containers have temporary filesystems. If TalentHub's pod dies, its SQLite file would be lost. The `talenthub-pvc` attaches a persistent disk so database records survive Pod restarts. |

---

## 💡 4. The Tricky Engineering Part (Important for Viva!)

### The "Path-Prefix Problem"
When an app is originally designed to run at the root of a domain (e.g., `localhost:5000/login`), deploying it behind an Ingress path like `/talenthub` usually **breaks everything**:
- An HTML link `<a href="/login">` will send the browser to `localhost:8080/login` (404 Error!) instead of `localhost:8080/talenthub/login`.
- Static files (`/static/style.css`) fail to load.
- Form submissions and redirects go to the wrong place.

### How We Solved It Elegantly:

#### 1. In TalentHub (Flask):
Instead of writing complex, fragile regex rewrite rules in NGINX, we used Python WSGI's **`DispatcherMiddleware`** in `app.py`:
```python
from werkzeug.middleware.dispatcher import DispatcherMiddleware
app.wsgi_app = DispatcherMiddleware(app.wsgi_app, {
    '/talenthub': app.wsgi_app
})
```
**Why this is brilliant:** It sets WSGI's `SCRIPT_NAME = '/talenthub'`. Flask now natively knows its root is `/talenthub`. Every `url_for(...)` and `redirect()` automatically includes `/talenthub/` without breaking any templates!

#### 2. In Finpay (Java 17):
- The built-in Java HTTP server registers handlers for `/finpay` and strips the prefix before calling the internal routing methods.
- The frontend `index.html` detects `window.location.pathname.startsWith('/finpay')` and dynamically prefixes its `fetch()` API calls to `/finpay/api/...`.

---

## 🚀 5. Quick Start / Cheat Sheet

All commands should be executed from the repository root:

### 1. Start the Applications (Deployment)
To bring up both applications, services, storage, and the Ingress router:
```bash
kubectl apply -f kubernetes/
```

### 2. Check the Status
```bash
kubectl get pods,svc,pvc,ingress
```
You want to see:
- `pod/finpay-...` ➔ `1/1 Running`
- `pod/talenthub-...` ➔ `1/1 Running`
- `persistentvolumeclaim/talenthub-pvc` ➔ `Bound`
- `ingress.networking.k8s.io/multi-app-ingress` ➔ `localhost`

### 3. Open in Browser
- **Finpay**: [http://localhost:8080/finpay](http://localhost:8080/finpay)
  - *Demo credentials:* `aarav@college.edu` / `Student@123`
- **TalentHub**: [http://localhost:8080/talenthub](http://localhost:8080/talenthub)
  - *Demo credentials:* `alice@student.in` / `student123`

### 4. Turn Down the Applications
To delete the application workloads (clean state):
```bash
kubectl delete -f kubernetes/
```

---

## 🧪 6. How to Prove Persistent Storage (Demo for Evaluator)

1. Open TalentHub in your browser: `http://localhost:8080/talenthub/register`.
2. Register a new user:
   - Name: `Demo Teammate`
   - Email: `teammate@college.edu`
   - Password: `password123`
   - Role: `student`
3. Now, go to the terminal and **kill the running TalentHub pod**:
   ```bash
   kubectl delete pod -l app=talenthub
   ```
4. Watch Kubernetes automatically launch a brand new pod:
   ```bash
   kubectl get pods -w
   ```
5. As soon as the new pod is `1/1 Running`, go back to the browser and log in with `teammate@college.edu` / `password123`.
6. **Result:** Login succeeds! The database file was preserved on `talenthub-pvc` even though the container was destroyed and recreated.

---

## 🎤 7. Viva Q&A: Quick Answers to Impress the Professor

#### Q1: Why did we use Ingress instead of NodePort?
> *"NodePort opens high-numbered ports (30000–32767) for each app, which is messy and unscalable. Ingress gives us a single Layer 7 entry point on port 80/8080 with path-based routing (`/finpay` and `/talenthub`)."*

#### Q2: What is the difference between an Ingress Resource and an Ingress Controller?
> *"The Ingress resource (`ingress.yaml`) is just a configuration file describing routing rules. The Ingress Controller (NGINX) is the actual software running in a Pod that reads those rules and performs the reverse proxying."*

#### Q3: Why is `imagePullPolicy: IfNotPresent` needed in Kind?
> *"Because Kind runs locally. If we use the default `Always`, Kubernetes will try to pull our custom images (`finpay:latest`) from Docker Hub and fail with `ErrImagePull`. `IfNotPresent` forces Kubernetes to use the images we loaded via `kind load docker-image`."*

#### Q4: What happens if a Pod crashes?
> *"The Deployment controller detects that the current replica count is 0 instead of the desired count of 1. It immediately instructs the ReplicaSet to spawn a new replacement Pod."*

---

## 📁 8. File Map (Where to Find Things)

```text
├── kind-config.yaml              # Kind cluster port mapping (8080 -> 80)
├── kubernetes/
│   ├── ingress.yaml              # Routes /finpay and /talenthub
│   ├── finpay-deployment.yaml    # Finpay pod replica & container port
│   ├── finpay-service.yaml       # ClusterIP for Finpay (port 8080)
│   ├── talenthub-pvc.yaml        # 500Mi disk for SQLite database
│   ├── talenthub-deployment.yaml # TalentHub pod replica & /data volume mount
│   └── talenthub-service.yaml    # ClusterIP for TalentHub (port 5000)
├── finpay/
│   └── Dockerfile                # Multi-stage Java 17 container build
├── talenthub/
│   ├── Dockerfile                # Python 3.12-slim container build
│   └── app.py                    # Flask app with DispatcherMiddleware
└── README.md                     # Full lab report and documentation
```
