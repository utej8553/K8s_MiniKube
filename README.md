# K8s_MiniKube
```sh
sudo apt update
```
```sh
```
```sh
sudo apt install curl wget apt-transport-https
```
```sh
sudo apt install docker.io
```
```sh
sudo systemctl enable docker
sudo systemctl start docker
```
```sh
sudo usermod -aG docker $USER && newgrp docker
```
```sh
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```
```sh
mv minikube-linux-amd64 minikube
chmod +x minikube
sudo mv minikube /usr/local/bin
```
```sh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
```sh
chmod +x kubectl
sudo mv kubectl1 /usr/local/bin/
```
```sh
minikube start --driver=docker --vm=true
```
```sh
minikube status
kubectl get nodes
```
