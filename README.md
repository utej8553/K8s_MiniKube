# 🚀 Kubernetes Setup Using Minikube on EC2

## 📌 Overview

This project demonstrates:

- Installing Docker on Ubuntu EC2
- Installing Minikube (single-node Kubernetes cluster)
- Installing kubectl
- Deploying an Nginx application
- Exposing it using a NodePort service
- Accessing it externally

---

# 🧱 Architecture

Browser
↓
NodePort (30007)
↓
Kubernetes Service
↓
Nginx Pods (2 replicas)


---

# 🛠 Step-by-Step Setup Explanation

---

## 1️⃣ Install Required Packages

```sh
sudo apt update
sudo apt install curl wget apt-transport-https
```
Updates system and installs tools needed to download Kubernetes binaries.

2️⃣ Install Docker
```sh
sudo apt install docker.io
sudo systemctl enable docker
sudo systemctl start docker
```
Docker is required because:

Minikube uses Docker as the container runtime.

3️⃣ Allow Non-Root Docker Access
```sh
sudo usermod -aG docker $USER && newgrp docker
```
Allows the current user to run Docker without sudo.

4️⃣ Install Minikube
```sh
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```
Minikube creates a single-node Kubernetes cluster locally inside Docker.

5️⃣ Install kubectl
```sh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```
kubectl is the CLI tool used to communicate with the Kubernetes API server.

6️⃣ Start Minikube
```sh
minikube start --driver=docker
```
This:

Creates Kubernetes control plane

Starts API server

Starts scheduler & controller manager

Creates single worker node

7️⃣ Verify Cluster
```sh
minikube status
kubectl get nodes
```
Confirms cluster is running.

🚀 Application Deployment
Namespace
Used to logically isolate resources.
```sh
kubectl get ns
```
Namespace used:
```sh

nginx-demo
```
Deployment
Creates 2 Nginx pods:
```sh

kubectl get deployments -n nginx-demo
```
Deployment ensures:

Desired replica count

Automatic restart if pod fails

Pods
```sh
kubectl get pods -n nginx-demo
```
Two pods are running:
```
nginx-deployment-xxxxx
```
Each pod runs an Nginx container.

Service (NodePort)
```sh
kubectl get service -n nginx-demo
```
```
TYPE: NodePort
PORT: 80:30007
```
This means:
```
Container Port: 80
Service Port: 80
NodePort: 30007
```
🌍 Accessing the Application
Allow the NodePort in your cloud security group:
```
Port 30007
```
Then access:
```
http://<public-ip>:30007
```
🔄 Port Forward (Alternative Method)
```sh
sudo -E kubectl port-forward service/nginx-service 80:80 -n nginx-demo --address 0.0.0.0
```
This binds:
```
Machine port 80 → Kubernetes service port 80
```
