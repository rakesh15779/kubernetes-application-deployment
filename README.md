# Application Deployment on Kubernetes Using Minikube

## Project Overview
Deployed an Nginx web application on a local Kubernetes cluster using Minikube.

## Technologies Used
- Docker
- Kubernetes
- Minikube
- Linux
- YAML
- Git and GitHub

## Project Implementation
1. Created Kubernetes Deployment with 3 replicas.
2. Exposed application using NodePort Service.
3. Configured ConfigMap for application configuration.
4. Configured Secret for sensitive environment variables.
5. Created Persistent Volume (PV).
6. Created Persistent Volume Claim (PVC).
7. Mounted persistent storage inside Nginx Pods.

## Commands
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pv
kubectl get pvc

## Application
Nginx web application deployed successfully using Minikube.

