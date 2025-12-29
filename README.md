# 🛒 Roboshop Microservices on Kubernetes (kOps + AWS)

This repository contains a **production-style deployment of the Roboshop e-commerce application** using **Kubernetes (kOps on AWS)**.

This project demonstrates **real-world DevOps practices** and is **interview-ready**.

---

## 🏗️ High-Level Architecture

                ┌───────────────────────────┐
                │  AWS LoadBalancer (ELB)   │
                │   Frontend Service (80)   │
                └─────────────┬─────────────┘
                              │
                      ┌───────▼────────┐
                      │ Frontend (Nginx)│
                      └───────┬────────┘
                              │
    ┌───────────────┬─────────┼─────────┬───────────────┐
    │               │         │         │               │

                ┌────────────────────┐
                │ RabbitMQ           │
                │ (Payment Queue)    │
                └────────────────────┘



---

## ☸️ Kubernetes Cluster Setup (kOps on AWS)

### Prerequisites
- AWS Account
- EC2, S3, IAM permissions
- kubectl, kOps, AWS CLI
- Domain or `.k8s.local`

### Install Tools
```bash
# kubectl
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s \
https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x kubectl && mv kubectl /usr/local/bin/

# kOps
curl -Lo kops https://github.com/kubernetes/kops/releases/latest/download/kops-linux-amd64
chmod +x kops && mv kops /usr/local/bin/

# AWS CLI
yum install awscli -y
aws configure

Create kOps State Store

aws s3api create-bucket \
  --bucket roboshop-kops-state \
  --region us-east-1

export KOPS_STATE_STORE=s3://roboshop-kops-state


Create Cluster

kops create cluster \
  --name=roboshop.k8s.local \
  --zones=us-east-1a \
  --node-count=2 \
  --node-size=t3.medium \
  --master-size=t3.medium \
  --dns-zone=k8s.local

kops update cluster roboshop.k8s.local --yes
kops validate cluster

| Component    | Purpose                        |
| ------------ | ------------------------------ |
| Namespace    | Logical isolation              |
| Deployment   | Pod lifecycle & scaling        |
| Service      | Internal & external networking |
| ConfigMap    | Application configuration      |
| Secret       | Credentials                    |
| LoadBalancer | Public access                  |
| Probes       | Health checks                  |

🛒 Roboshop Microservices – Detailed Explanation
MongoDB


Used by Catalogue and User


Stores product and user data


ClusterIP service (internal only)



Catalogue Service (NodeJS)


Fetches product data


Reads from MongoDB


Exposed internally on port 8080



User Service (NodeJS)


User authentication & profile


Uses MongoDB for persistence


Uses Redis for session caching



Redis


In-memory datastore


Used by Cart & User services


Improves performance



Cart Service (NodeJS)


Stores user cart items


Uses Redis


Communicates with Catalogue



Shipping Service (Java + Spring Boot)


Calculates shipping cost


Stores data in MySQL


Uses Kubernetes Secrets for DB credentials



MySQL


Relational database


Used by Shipping service


cities database



Payment Service (Python)


Handles payments


Publishes messages to RabbitMQ



RabbitMQ


Message broker


Decouples payment processing


Improves reliability



Frontend (Nginx)


Serves UI


Routes API calls to backend services


Exposed via AWS LoadBalancer



🚀 Deployment Order
kubectl create namespace roboshop

kubectl apply -f mongodb/
kubectl apply -f mysql/
kubectl apply -f redis/
kubectl apply -f rabbitmq/

kubectl apply -f catalogue/
kubectl apply -f user/
kubectl apply -f cart/
kubectl apply -f shipping/
kubectl apply -f payment/

kubectl apply -f frontend/


🌍 Access Application
kubectl get svc -n roboshop

Open the EXTERNAL-IP of frontend service in browser.


