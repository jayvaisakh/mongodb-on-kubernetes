# Project 39 — MongoDB on Kubernetes

## Overview

This project demonstrates how to deploy MongoDB on a local Kubernetes cluster using Kubernetes resources such as Secret, PersistentVolumeClaim, Deployment, and Service.

The goal of this project is to understand how a database workload can run inside Kubernetes with persistent storage and internal service access.

---

## Objectives

- Deploy MongoDB on Kubernetes
- Store database credentials using Kubernetes Secret
- Use PersistentVolumeClaim for persistent database storage
- Expose MongoDB internally using ClusterIP Service
- Connect to MongoDB using `mongosh`
- Insert and retrieve a sample document

---

## Tech Stack

- Kubernetes
- kubectl
- Minikube / Local Kubernetes
- MongoDB
- mongosh
- YAML

---

## Architecture

```text
Local Machine
     |
     v
Kubernetes Cluster
     |
     v
Namespace: project39
     |
     v
MongoDB Secret + PVC
     |
     v
MongoDB Deployment
     |
     v
MongoDB Pod
     |
     v
MongoDB Service
     |
     v
mongosh Client
     |
     v
Insert and Read Document
```

---

## Project Structure

```text
project-39/
├── README.md
├── mongodb-deployment.yaml
├── mongodb-pvc.yaml
├── mongodb-service.yaml
└── screenshots/
    ├── project39-09-document-find-output.png
    └── project39-10-final-resources.png
```

---

## Kubernetes Manifest Files

| File | Purpose |
|---|---|
| `mongodb-pvc.yaml` | Creates persistent storage for MongoDB data |
| `mongodb-deployment.yaml` | Deploys the MongoDB container and mounts the PVC |
| `mongodb-service.yaml` | Creates an internal ClusterIP service for MongoDB |

---

## Implementation Steps

### 1. Verify Kubernetes Cluster

```bash
kubectl get nodes
```

### 2. Create Namespace

```bash
kubectl create namespace project39
kubectl get ns
```

### 3. Create MongoDB Secret

```bash
kubectl create secret generic mongodb-secret \
  --from-literal=MONGO_INITDB_ROOT_USERNAME=admin \
  --from-literal=MONGO_INITDB_ROOT_PASSWORD=<demo-password> \
  -n project39
```

Verify the Secret:

```bash
kubectl get secret -n project39
```

### 4. Create PersistentVolumeClaim

```bash
kubectl apply -f mongodb-pvc.yaml
kubectl get pvc -n project39
```

### 5. Deploy MongoDB

```bash
kubectl apply -f mongodb-deployment.yaml
kubectl get pods -n project39
```

### 6. Create MongoDB Service

```bash
kubectl apply -f mongodb-service.yaml
kubectl get svc -n project39
```

### 7. Connect to MongoDB Shell

Get the MongoDB pod name:

```bash
kubectl get pods -n project39
```

Connect to MongoDB:

```bash
kubectl exec -it <mongodb-pod-name> \
  -n project39 \
  -- mongosh -u admin -p <demo-password> --authenticationDatabase admin
```

### 8. Insert Sample Document

Inside `mongosh`:

```javascript
use clouddevops

db.students.insertOne({
  name: "Vaisakh Jayan",
  course: "Cloud and DevOps",
  project: "Project 39 - MongoDB on Kubernetes",
  database: "MongoDB",
  platform: "Kubernetes",
  status: "Completed"
})
```

### 9. Retrieve Document

```javascript
db.students.find().pretty()
```

### 10. Verify Kubernetes Resources

```bash
kubectl get all -n project39
kubectl get pvc -n project39
kubectl get secret -n project39
```

---

## Screenshots

```text
screenshots/
├── project39-09-document-find-output.png
└── project39-10-final-resources.png
```

These screenshots show:

- MongoDB document insertion and retrieval
- Kubernetes resources running successfully

---

## Key Kubernetes Resources

### Secret

Stores MongoDB credentials as Kubernetes Secret data.

### PersistentVolumeClaim

Provides persistent storage for MongoDB data.

### Deployment

Runs and manages the MongoDB pod.

### Service

Provides a stable internal endpoint for accessing MongoDB inside the cluster.

---

## Final Output

- MongoDB deployed successfully on Kubernetes
- PVC created and bound
- MongoDB pod running
- ClusterIP service created
- MongoDB shell connection verified
- Sample document inserted and retrieved successfully

---

## Cleanup

To delete all resources created for this project:

```bash
kubectl delete namespace project39
```

---

## Notes

This project was completed on a local Kubernetes cluster. The same Kubernetes manifests can be adapted for managed Kubernetes platforms such as Azure Kubernetes Service, Amazon EKS, or Google Kubernetes Engine with environment-specific storage configurations.

---

## Status

Completed successfully.