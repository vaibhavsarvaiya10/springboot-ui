# 📘 README.md – Spring Boot CI/CD to EKS using AWS CLI

## 🔹 Overview

This project demonstrates a **full production‑style CI/CD pipeline** using AWS native services to deploy a Spring Boot application to Amazon EKS.

***

### 🏗 Architecture

    CodeCommit
       ↓
    CodePipeline
       ↓
    CodeBuild (Jar)
       ↓
    CodeBuild (Docker)
       ↓
    ECR
       ↓
    CodeBuild (Deploy)
       ↓
    EKS (Kubernetes)
       ↓
    Classic Load Balancer (Public Access)

***

### 🧰 AWS Services Used

* AWS CodeCommit – source repository
* AWS CodeBuild – build, docker, deploy
* AWS CodePipeline – orchestration
* Amazon ECR – container registry
* Amazon EKS – Kubernetes cluster
* Amazon S3 – pipeline artifacts
* IAM – roles & policies (free service)

***

### 🚀 CI/CD Flow Explained

1. Developer pushes code to CodeCommit
2. CodePipeline triggers automatically
3. Maven builds the Spring Boot JAR
4. Docker image is created and pushed to ECR
5. Kubernetes manifests are applied via kubectl
6. Service is exposed using LoadBalancer
7. App becomes available via AWS ELB DNS

***

### 🌐 Application Access

* App runs internally on **port 8080**
* Kubernetes Service maps it to **port 80**
* Classic Load Balancer exposes **port 80 publicly**

✅ Access URL:

http://<LOAD_BALANCER_DNS_NAME>

***

### 🔐 IAM Key Learning

* CodeBuild **does NOT use aws configure**
* It uses the **service role via STS**
* `AmazonEKSClusterPolicy` alone is NOT sufficient
* **Explicit client permission** for `eks:DescribeCluster` is required

***

### ✅ Final Result

* Fully automated deployments
* No manual kubectl on local laptop
* Production‑grade AWS EKS pipeline
* Clean separation of build, container, deployment stages

***

### 💡 Key Takeaways

> IAM roles are free  
> Service ports ≠ application ports  
> CI/CD roles need **client permissions**, not only service policies
