# Experiment 5: Kubernetes Microservices & Resource Management

![Course](https://img.shields.io/badge/Course-Cloud%20Computing-blue)
![Experiment](https://img.shields.io/badge/Experiment-Lab%205-purple)
![Cluster](https://img.shields.io/badge/Cluster-KinD-orange)
![Stack](https://img.shields.io/badge/Stack-Python%203.11%20%7C%20Flask-3776AB)

---

## Overview

This experiment demonstrates a cloud-native microservices application using **Python Flask**, **Docker**, and **Kubernetes (Kind)**. The application contains two independent services:

- **Frontend microservice:** provides a simple web page and requests product data from the backend.
- **Catalog backend microservice:** returns product information and the hostname of the Pod serving the request.

The application is deployed to a three-node Kind cluster (one control-plane node and two worker nodes). Kubernetes Services provide stable service names and internal DNS-based communication. The catalog Deployment can be scaled from one to three replicas. An additional Pod with deliberately excessive resource requests is used to observe Kubernetes scheduling behaviour.

## Objectives

1. Develop frontend and catalog backend microservices using Flask.
2. Build Docker images for both services.
3. Create a multi-node Kubernetes cluster using Kind.
4. Deploy the microservices using Kubernetes Deployments and ClusterIP Services.
5. Verify communication through Kubernetes Service DNS.
6. Scale the catalog backend and inspect its Pods and Service endpoints.
7. Observe how CPU and memory requests affect Pod scheduling.

## Architecture

```text
                  Browser
                     |
              localhost:8080
                     |
             frontend-service
                     |
                Frontend Pod
                     |
        http://catalog-service:5000
                     |
              catalog-service
                /    |    \
          Catalog  Catalog  Catalog
           Pod 1    Pod 2    Pod 3
                 (after scaling)
```

The frontend calls the backend using the Kubernetes DNS name `catalog-service`, rather than a hard-coded Pod IP address.

## Tools and Technologies

| Component | Technology |
|---|---|
| Programming language | Python 3.11 |
| Web framework | Flask |
| HTTP client | Requests |
| Containerization | Docker |
| Kubernetes cluster | Kind |
| Kubernetes CLI | kubectl |
| Host environment | Windows / PowerShell |

## Repository Structure

```text
CC_LAB_EXPERIMENT_05-main/
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── images/
│   ├── Screenshot 2026-11-24 230506.png
│   ├── Screenshot 2026-11-24 231657.png
│   ├── Screenshot 2026-11-24 232224.png
│   ├── Screenshot 2026-11-24 232236.png
│   ├── Screenshot 2026-11-24 233328.png
│   ├── Screenshot 2026-11-24 233347.png
│   ├── Screenshot 2026-11-24 233410.png
│   ├── Screenshot 2026-11-24 233427.png
│   └── Screenshot 2026-11-24 233444.png
├── deployment.yaml
├── kind-config.yaml
├── resource-test.yaml
├── Experiment_5_Kubernetes_Microservices_Lab_Guide.pdf
└── README.md
```

## Implementation and Execution

Run the following commands in PowerShell from the experiment's root directory.

### Step 1: Build the Docker images

Build the catalog backend and frontend images:

```powershell
docker build -t catalog:v1 ./backend
docker build -t frontend:v1 ./frontend
```

### Step 2: Create the Kind cluster and load images

The Kind configuration creates one control-plane node and two worker nodes.

```powershell
kind create cluster --config kind-config.yaml
kind load docker-image catalog:v1 frontend:v1
```

### Step 3: Deploy the microservices

Apply the Kubernetes manifest and inspect the created resources:

```powershell
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

Wait until the frontend and catalog Pods are ready.

### Step 4: Access the frontend

Start port forwarding:

```powershell
kubectl port-forward service/frontend-service 8080:80
```

Keep the command running. Open these addresses in a browser:

- Frontend page: [http://localhost:8080](http://localhost:8080)
- Product response: [http://localhost:8080/products](http://localhost:8080/products)

The frontend requests product data from the catalog backend through the internal Kubernetes Service name.

### Step 5: Scale the catalog backend

Scale the catalog Deployment from one replica to three replicas:

```powershell
kubectl scale deployment catalog-deployment --replicas=3
kubectl get pods -l app=catalog -o wide
kubectl get endpoints catalog-service
```

The `served_by` value in the backend response identifies the Pod that handled the request. The Kubernetes Service routes traffic to available endpoints; an exact round-robin order should not be assumed unless it is demonstrated by the observed test output.

### Step 6: Test resource scheduling

Apply the resource test manifest:

```powershell
kubectl apply -f resource-test.yaml
kubectl get pods
kubectl describe pod resource-test
```

The test Pod requests 100 CPU cores and 100 GiB of memory. These deliberately high requests are intended to exceed the available capacity of the local cluster. Inspect the Pod events to see the scheduler's actual reason if the Pod remains in the `Pending` state.

### Step 7: Clean up

Delete the test Pod and the Kind cluster when the experiment is finished:

```powershell
kubectl delete -f resource-test.yaml
kind delete cluster
``

## Kubernetes Resource Management

The application manifest specifies resource requests and limits for its containers:

| Setting | CPU | Memory | Meaning |
|---|---:|---:|---|
| Request | 100m | 128Mi | Amount used by the scheduler when placing a Pod |
| Limit | 500m | 256Mi | Maximum CPU and memory available to the container |

The separate `resource-test.yaml` manifest requests `100` CPU cores and `100Gi` memory. The scheduler checks whether a node can satisfy the requested resources. If no node can, the Pod cannot be scheduled and remains Pending until the resource constraints are resolved.

## Screenshots

The `images/` directory is intended to contain screenshots of the experiment stages, including environment setup, Docker image building, browser output, scaling, endpoint inspection, and resource scheduling.

![Local setup](images/Screenshot%202026-11-24%20230506.png)

*Figure 1: Local setup and environment preparation.*

![Docker build](images/Screenshot%202026-11-24%20231657.png)

*Figure 2: Building Docker images and loading them into Kind.*

![Initial product response](images/Screenshot%202026-11-24%20232224.png)

*Figure 3: Product response through the frontend.*

![Product response check](images/Screenshot%202026-11-24%20232236.png)

*Figure 4: Browser verification of application communication.*

![Scaling](images/Screenshot%202026-11-24%20233328.png)

*Figure 5: Scaling the catalog backend.*

![Endpoints](images/Screenshot%202026-11-24%20233347.png)

*Figure 6: Inspecting the catalog Service endpoints.*

![Backend request test](images/Screenshot%202026-11-24%20233410.png)

*Figure 7: Backend request test after scaling.*

![Node resources](images/Screenshot%202026-11-24%20233427.png)

*Figure 8: Inspecting node resource capacity.*

![Scheduling test](images/Screenshot%202026-11-24%20233444.png)

*Figure 9: Inspecting the resource-test Pod scheduling event.*

## Lab Guide

Refer to **Experiment_5_Kubernetes_Microservices_Lab_Guide.pdf** in this repository for the experiment's accompanying lab guide.

## Important Notes

- Run the commands from the directory containing `deployment.yaml` and `kind-config.yaml`.
- Build and load the local Docker images before applying the deployment manifest.
- Keep the port-forward command running while accessing the frontend from the browser.
- Use the actual output from your own cluster when recording results. Screenshots and sample observations should not be presented as results from a different execution.
- Kubernetes Service traffic distribution does not promise a fixed request-by-request round-robin sequence.
