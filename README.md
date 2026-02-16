# K8s_MiniKube
```sh
sudo apt update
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
```sh
ubuntu@ip-172-31-27-222:~/K8s_MiniKube$ kubectl get ns
NAME              STATUS   AGE
default           Active   11m
kube-node-lease   Active   11m
kube-public       Active   11m
kube-system       Active   11m
nginx-demo        Active   5m54s
ubuntu@ip-172-31-27-222:~/K8s_MiniKube$ kubectl get pods -n nginx-demo
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-59f86b59ff-hc6cl   1/1     Running   0          3m33s
nginx-deployment-59f86b59ff-w8chs   1/1     Running   0          3m33s
ubuntu@ip-172-31-27-222:~/K8s_MiniKube$ kubectl get service -n nginx-demo
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
nginx-service   NodePort   10.109.163.141   <none>        80:30007/TCP   2m27s
ubuntu@ip-172-31-27-222:~/K8s_MiniKube$ kubectl get deployments -n nginx-demo
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           3m55s
```
```sh
sudo -E kubectl port-forward service/nginx-service 80:80 -n nginx-demo --address 0.0.0.0
```
