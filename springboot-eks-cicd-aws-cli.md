# `springboot-eks-cicd.md`

## Table of Contents

- [Prerequisites](#-prerequisites)
- [Create S3 Artifact Bucket](#1️⃣-create-s3-artifact-bucket)
- [Create Amazon ECR Repository](#2️⃣-create-amazon-ecr-repository)
- [IAM Roles](#3️⃣-iam-roles)
  - [EKS Cluster Role](#31-eks-cluster-role)
  - [EKS Node Role](#32-eks-node-role)
  - [CodeBuild Service Role](#33-codebuild-service-role)
- [Create EKS Cluster](#4️⃣-create-eks-cluster)
- [Create EKS Node Group](#5️⃣-create-eks-node-group)
- [CodeBuild Projects](#6️⃣-codebuild-projects)
  - [JAR Build](#jar-build)
  - [Docker Build](#docker-build)
  - [EKS Deploy](#eks-deploy)
- [Grant CodeBuild Access to EKS](#7️⃣-grant-codebuild-access-to-eks)
- [Result](#-result)
- [Key Takeaways](#-key-takeaways)

## 📌 Prerequisites

- AWS CLI configured on your machine  
- IAM permissions to create:
  - EKS
  - EC2
  - IAM
  - CodeBuild
  - CodePipeline
  - ECR
  - S3
- Two public subnets in the same VPC  

### Variables Used

- `<ACCOUNT_ID>`
- `<REGION>` = `ap-south-1`

***

## 1️⃣ Create S3 Artifact Bucket

- *(Required for CodePipeline)*

```bash
aws s3api create-bucket \
  --bucket springboot-ui-artifacts-bucket \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
````

### Optional (Recommended): Block Public Access

```bash
aws s3api put-public-access-block \
  --bucket springboot-ui-artifacts-bucket \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

***

## 2️⃣ Create Amazon ECR Repository

```bash
aws ecr create-repository \
  --repository-name springboot-ui-ecr \
  --region ap-south-1
```

***

## 3️⃣ IAM Roles

### 3.1 EKS Cluster Role

```bash
aws iam create-role \
  --role-name EKSClusterRole-springboot \
  --assume-role-policy-document file://eks-cluster-trust.json
```

```bash
aws iam attach-role-policy \
  --role-name EKSClusterRole-springboot \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy
```

***

### 3.2 EKS Node Role

```bash
aws iam create-role \
  --role-name EKSNodeRole-springboot \
  --assume-role-policy-document file://eks-node-trust.json
```

```bash
aws iam attach-role-policy --role-name EKSNodeRole-springboot --policy-arn arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
aws iam attach-role-policy --role-name EKSNodeRole-springboot --policy-arn arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
aws iam attach-role-policy --role-name EKSNodeRole-springboot --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
```

***

### 3.3 CodeBuild Service Role

```bash
aws iam create-role \
  --role-name CodeBuildServiceRole \
  --assume-role-policy-document file://codebuild-trust.json
```

#### Attach Required Policies

```bash
aws iam attach-role-policy --role-name CodeBuildServiceRole --policy-arn arn:aws:iam::aws:policy/AWSCodeBuildDeveloperAccess
aws iam attach-role-policy --role-name CodeBuildServiceRole --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser
aws iam attach-role-policy --role-name CodeBuildServiceRole --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam attach-role-policy --role-name CodeBuildServiceRole --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess
```

#### ✅ Critical Fix for EKS Client Access

```bash
aws iam put-role-policy \
  --role-name CodeBuildServiceRole \
  --policy-name AllowEKSClientRead \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["eks:DescribeCluster", "eks:ListClusters"],
        "Resource": "*"
      }
    ]
  }'
```

***

## 4️⃣ Create EKS Cluster

```bash
aws eks create-cluster \
  --name springboot-ui-eks \
  --region ap-south-1 \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/EKSClusterRole-springboot \
  --resources-vpc-config subnetIds=subnet-AAA,subnet-BBB
```

> ⏳ Wait until the cluster status becomes **ACTIVE** before proceeding.

***

## 5️⃣ Create EKS Node Group

```bash
aws eks create-nodegroup \
  --cluster-name springboot-ui-eks \
  --nodegroup-name springboot-ui-ng \
  --node-role arn:aws:iam::<ACCOUNT_ID>:role/EKSNodeRole-springboot \
  --subnets subnet-AAA subnet-BBB \
  --instance-types t3.small \
  --scaling-config minSize=2,maxSize=2,desiredSize=2 \
  --region ap-south-1
```

***

## 6️⃣ CodeBuild Projects

### JAR Build

```bash
aws codebuild create-project \
  --name springboot-ui-jar-build \
  --source type=CODEPIPELINE,buildspec=buildspec.jar.yml \
  --artifacts type=CODEPIPELINE \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:7.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::<ACCOUNT_ID>:role/CodeBuildServiceRole \
  --region ap-south-1
```

***

### Docker Build

```bash
aws codebuild create-project \
  --name springboot-ui-docker-build \
  --source type=CODEPIPELINE,buildspec=buildspec.docker.yml \
  --artifacts type=CODEPIPELINE \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:7.0,computeType=BUILD_GENERAL1_SMALL,privilegedMode=true \
  --service-role arn:aws:iam::<ACCOUNT_ID>:role/CodeBuildServiceRole \
  --region ap-south-1
```

***

### EKS Deploy

```bash
aws codebuild create-project \
  --name springboot-ui-eks-deploy \
  --source type=CODEPIPELINE,buildspec=buildspec.deploy.eks.yml \
  --artifacts type=CODEPIPELINE \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/standard:7.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::<ACCOUNT_ID>:role/CodeBuildServiceRole \
  --region ap-south-1
```

***

## 7️⃣ Grant CodeBuild Access to EKS

```bash
aws eks create-access-entry \
  --cluster-name springboot-ui-eks \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/CodeBuildServiceRole \
  --region ap-south-1
```

```bash
aws eks associate-access-policy \
  --cluster-name springboot-ui-eks \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/CodeBuildServiceRole \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster \
  --region ap-south-1
```

***

## ✅ Result

- Fully automated CI/CD pipeline
- Spring Boot application runs on **8080** internally
- Exposed via **port 80** using a Classic Load Balancer
- Accessible via **Load Balancer DNS**
- ✅ No `kubectl` required locally

***

## 💡 Key Takeaways

- CodeBuild **never needs** `aws configure`
- IAM roles are **free** (no cost)
- `AmazonEKSClusterPolicy` alone is **insufficient** for clients
- Explicit `eks:DescribeCluster` permission is **mandatory** for CI/CD

***

**Author:** Internal AWS DevOps Reference
