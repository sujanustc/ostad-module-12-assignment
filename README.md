# Assignment: Dockerize, Push to Docker Hub & Deploy on Kubernetes

This repository contains the solution for the **Ostad Module 12 Assignment**, where a Node.js Express application is containerized, published to Docker Hub, and deployed onto a single-node Kubernetes cluster running on an AWS EC2 instance.

---

## 🚀 Project & Submission Links

*   **GitHub Repository**: [sujanustc/ostad-module-12-assignment](https://github.com/sujanustc/ostad-module-12-assignment)
*   **Docker Hub Repository**: [dasujandb/node-express-app-module-12](https://hub.docker.com/r/dasujandb/node-express-app-module-12)
*   **Live Application URL**: `http://13.233.186.9:30005` (AWS EC2 NodePort Deployment)

---

## 🛠️ Project Structure

The project has been containerized and structured with Kubernetes manifests:
```text
├── Dockerfile                  # Containerizes the Node.js Express app
├── .dockerignore              # Minimizes build context size
├── k8s/
│   ├── deployment.yaml        # K8s Deployment manifest (2 replicas, production namespace)
│   └── service.yaml           # K8s Service manifest (NodePort: 30005)
└── screenshots/                # Proof of deployment and verification
```

---

## 🏗️ Deployment Walkthrough

### 1. Dockerization & Publishing
*   A multi-stage/minimal **Dockerfile** was verified using `node:18-alpine` as base image.
*   Built and tagged locally: `docker build -t dasujandb/node-express-app-module-12:latest .`
*   Pushed to Docker Hub: `docker push dasujandb/node-express-app-module-12:latest`

### 2. Kubernetes Cluster Infrastructure (AWS EC2)
*   Provisioned a **t3.medium** EC2 instance on AWS running Ubuntu.
*   Configured security group inbound rules to allow Custom TCP ports **30000 - 32767** (for NodePort) and **6443** (K8s API Server) along with **22** (SSH).
*   Installed `containerd` container runtime and configured `SystemdCgroup = true`.
*   Installed Kubernetes tools (`kubeadm`, `kubelet`, `kubectl` v1.30).
*   Initialized the cluster with `kubeadm init` and configured `kubeconfig` and Flannel CNI.
*   Untainted the control plane node to permit scheduling workloads on a single-node cluster.

### 3. Application Deployment
*   Created the target namespace: `kubectl create namespace production`
*   Applied Deployment and Service manifests:
    ```bash
    kubectl apply -f k8s/deployment.yaml
    kubectl apply -f k8s/service.yaml
    ```

---

## 📸 Verification & Screenshots

Here is the proof of verification for the deployment:

### 1. Kubernetes Pods Running
Both replicas of `node-express-app` are running successfully in the `production` namespace.

![Kubernetes Pods Status](screenshots/1.%20k8-pods.png)

---

### 2. Kubernetes Service Running
The NodePort service mapping internal container port `5000` to public node port `30005` is running.

![Kubernetes Service Status](screenshots/2.k8-services.png)

---

### 3. Application Accessible in Browser
Accessing the application using the AWS EC2 instance public IP on port `30005`.

![Application running in browser](screenshots/3.service-running-in-browser.png)

---

## 🏃 Local Development

To run the application locally without Docker:
```bash
# Install dependencies
npm install

# Run tests
npm run check

# Start the application
npm start
```
By default, the server runs on port `5000`.
