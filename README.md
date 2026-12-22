# Experiment 5 – Kubernetes Microservices and Resource Management

## Overview
This project deploys a small product application as two independent Flask microservices on a local Kubernetes cluster created with Kind.

- **Frontend:** serves a simple web page and calls the catalog backend.
- **Catalog backend:** returns product data and the hostname of the Pod handling the request.
- **Kubernetes Services:** provide stable names and internal DNS-based communication.
- **Scaling:** the catalog Deployment can be scaled to multiple replicas.
- **Resource test:** an intentionally oversized Pod request demonstrates scheduler resource constraints.

## Architecture
```text
Browser
  |
  | port-forward to frontend-service
  v
Frontend Pod
  |
  | http://catalog-service:5000/products (Kubernetes DNS)
  v
catalog-service
  |
  +--> Catalog Pod 1
  +--> Catalog Pod 2
  +--> Catalog Pod 3 (after scaling)
```

## Requirements
- Docker Desktop (running)
- Kind
- kubectl

## Project structure
```text
.
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── deployment.yaml
├── kind-config.yaml
├── resource-test.yaml
└── README.md
```

## Run the experiment (PowerShell)

Run these commands from the repository's root directory.

### 1. Build the two images
```powershell
docker build -t catalog:v1 ./backend
docker build -t frontend:v1 ./frontend
```

### 2. Create the Kind cluster and load images
```powershell
kind create cluster --name cc-exp5 --config kind-config.yaml
kind load docker-image catalog:v1 frontend:v1 --name cc-exp5
```

### 3. Deploy the application
```powershell
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

Wait until both application Pods show **Running** and their containers are ready.

### 4. Open the frontend
Run this command in a terminal and keep it running:
```powershell
kubectl port-forward service/frontend-service 8080:80
```
Open `http://localhost:8080` in a browser. To test backend communication, open `http://localhost:8080/products`.

### 5. Scale the catalog backend
In another terminal:
```powershell
kubectl scale deployment catalog-deployment --replicas=3
kubectl get pods -l app=catalog -o wide
kubectl get endpoints catalog-service
```

The `served_by` field returned by `/products` identifies the backend Pod that handled a request. Kubernetes Service traffic distribution is not guaranteed to be a strict round-robin sequence.

### 6. Test resource scheduling
```powershell
kubectl apply -f resource-test.yaml
kubectl get pods
kubectl describe pod resource-test
``
The test Pod requests resources far beyond typical local Kind node capacity, so it is expected to remain Pending with a scheduling event explaining the insufficient resources. Confirm the actual event on your cluster.

### 7. Cleanup
```powershell
kubectl delete -f resource-test.yaml
kind delete cluster --name cc-exp5
``

## Notes
- The manifests use local image tags and `imagePullPolicy: IfNotPresent`; load the images into Kind after building them.
- The resource test is deliberately oversized and is not an application workload.
- Add your own terminal/browser screenshots and observations after running the experiment. No execution results are claimed in this repository until you verify them on your machine.
