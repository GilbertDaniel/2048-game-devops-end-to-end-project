# 2048 Game DevOps - End-to-End Project

A complete DevOps implementation for deploying the classic 2048 game on AWS EKS (Elastic Kubernetes Service) using Fargate, with automated load balancing through AWS Application Load Balancer (ALB).

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Technologies Used](#technologies-used)
- [Quick Start](#quick-start)
- [Detailed Setup Guide](#detailed-setup-guide)
- [Project Structure](#project-structure)
- [Cleanup](#cleanup)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Project Overview

This project demonstrates a complete end-to-end DevOps workflow for deploying a web application (2048 game) on AWS using modern cloud-native technologies. The application runs on a serverless Kubernetes cluster powered by AWS Fargate, eliminating the need to manage EC2 instances.

### Key Features

- **Serverless Kubernetes**: Runs on AWS Fargate - no EC2 node management required
- **Automated Load Balancing**: AWS ALB Controller automatically provisions and manages Application Load Balancers
- **Secure IAM Integration**: Uses IAM Roles for Service Accounts (IRSA) for secure AWS API access
- **Infrastructure as Code**: Declarative configuration using kubectl and eksctl
- **Production-Ready**: Implements AWS best practices for networking, security, and scalability

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Internet                             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │  Application Load    │
              │     Balancer (ALB)   │
              └──────────┬───────────┘
                         │
            ┌────────────┴────────────┐
            │                         │
            ▼                         ▼
    ┌───────────────┐         ┌───────────────┐
    │  EKS Fargate  │         │  EKS Fargate  │
    │  Pod (2048)   │         │  Pod (2048)   │
    └───────────────┘         └───────────────┘
            │                         │
            └────────────┬────────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │    AWS EKS Cluster   │
              │   (Control Plane)    │
              └──────────────────────┘
```

### Components

- **AWS EKS Cluster**: Managed Kubernetes control plane
- **AWS Fargate**: Serverless compute for running containers
- **AWS ALB Controller**: Kubernetes controller that manages ALBs for Ingress resources
- **IAM OIDC Provider**: Enables Kubernetes service accounts to assume IAM roles
- **2048 Game Application**: Sample web application deployed as Kubernetes pods

## ✅ Prerequisites

Before starting, ensure you have the following installed and configured:

### Required Tools

1. **AWS CLI** (v2.x or later)
   ```bash
   aws --version
   ```
   - [Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

2. **eksctl** (v0.150.0 or later)
   ```bash
   eksctl version
   ```
   - [Installation Guide](https://eksctl.io/installation/)

3. **kubectl** (v1.28 or later)
   ```bash
   kubectl version --client
   ```
   - [Installation Guide](https://kubernetes.io/docs/tasks/tools/)

4. **Helm** (v3.x or later)
   ```bash
   helm version
   ```
   - [Installation Guide](https://helm.sh/docs/intro/install/)

### AWS Account Requirements

- **AWS Account** with appropriate permissions
- **IAM User/Role** with permissions to:
  - Create EKS clusters
  - Create IAM roles and policies
  - Create VPCs, subnets, and security groups
  - Create Application Load Balancers
  - Manage Fargate profiles

### AWS CLI Configuration

Configure your AWS credentials:
```bash
aws configure
```

Provide:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-east-1`)
- Default output format (e.g., `json`)

## 🛠️ Technologies Used

| Technology | Version | Purpose |
|------------|---------|---------|
| AWS EKS | Latest | Managed Kubernetes service |
| AWS Fargate | Latest | Serverless container compute |
| eksctl | 0.150+ | EKS cluster management CLI |
| kubectl | 1.28+ | Kubernetes command-line tool |
| Helm | 3.x | Kubernetes package manager |
| AWS Load Balancer Controller | 2.11.0 | ALB management for Kubernetes |
| 2048 Game | Latest | Sample web application |

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/GilbertDaniel/2048-game-devops-end-to-end-project.git
cd 2048-game-devops-end-to-end-project
```

### 2. Create EKS Cluster

```bash
eksctl create cluster --name 2048-game-cluster --region us-east-1 --fargate
```

This takes approximately 15-20 minutes.

### 3. Update Kubeconfig

```bash
aws eks update-kubeconfig --name 2048-game-cluster --region us-east-1
```

### 4. Follow the Step-by-Step Guide

Refer to [setp-by-step-guide.md](setp-by-step-guide.md) for detailed instructions on:
- Creating Fargate profiles
- Deploying the application
- Setting up IAM OIDC provider
- Installing AWS Load Balancer Controller
- Verifying the deployment

## 📖 Detailed Setup Guide

For a comprehensive walkthrough with explanations for each step, see:

**[Step-by-Step Guide](setp-by-step-guide.md)**

The guide covers:

1. **EKS Cluster Setup**
   - Creating the cluster with Fargate
   - Configuring kubectl access
   - Creating Fargate profiles

2. **Application Deployment**
   - Deploying the 2048 game
   - Creating Kubernetes services and ingress

3. **IAM and Security Configuration**
   - Setting up OIDC provider
   - Creating IAM policies and roles
   - Configuring service accounts

4. **Load Balancer Setup**
   - Installing AWS Load Balancer Controller
   - Configuring ALB for the application
   - Verifying the setup

## 📁 Project Structure

```
2048-game-devops-end-to-end-project/
│
├── README.md                    # This file - project overview and documentation
├── setp-by-step-guide.md       # Detailed step-by-step deployment instructions
└── iam_policy.json             # IAM policy for AWS Load Balancer Controller
```

## 🗑️ Cleanup

To avoid ongoing AWS charges, delete all resources when done:

### Delete the EKS Cluster

```bash
eksctl delete cluster --name 2048-game-cluster --region us-east-1
```

This will remove:
- The EKS cluster
- All Fargate profiles
- Associated networking resources (VPC, subnets, security groups)
- The Application Load Balancer

### Verify Deletion

Check that the cluster is deleted:
```bash
eksctl get cluster --region us-east-1
```

### Manual Cleanup (if needed)

If any resources remain:

1. **Check CloudFormation stacks**:
   ```bash
   aws cloudformation list-stacks --region us-east-1 --stack-status-filter DELETE_FAILED
   ```

2. **Delete IAM resources**:
   ```bash
   aws iam delete-policy --policy-arn arn:aws:iam::<account-id>:policy/AWSLoadBalancerControllerIAMPolicy
   ```

## 🔧 Troubleshooting

### Common Issues

#### 1. Pods stuck in Pending state

**Problem**: Pods are not being scheduled on Fargate.

**Solution**: Ensure the Fargate profile namespace matches the pod namespace:
```bash
kubectl get pods -n game-2048
eksctl get fargateprofile --cluster 2048-game-cluster --region us-east-1
```

#### 2. ALB not created

**Problem**: Ingress resource exists but no ALB is provisioned.

**Solution**: Check the AWS Load Balancer Controller logs:
```bash
kubectl logs -n kube-system deployment/aws-load-balancer-controller
```

Verify the controller is running:
```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

#### 3. OIDC Provider errors

**Problem**: Service account cannot assume IAM role.

**Solution**: Verify OIDC provider is associated:
```bash
aws eks describe-cluster --name 2048-game-cluster --query "cluster.identity.oidc.issuer"
aws iam list-open-id-connect-providers
```

#### 4. VPC ID not found

**Problem**: Cannot determine VPC ID for Helm installation.

**Solution**: Get your VPC ID:
```bash
aws eks describe-cluster --name 2048-game-cluster --query "cluster.resourcesVpcConfig.vpcId" --output text
```

### Getting Help

- Check AWS EKS documentation: https://docs.aws.amazon.com/eks/
- AWS Load Balancer Controller docs: https://kubernetes-sigs.github.io/aws-load-balancer-controller/
- eksctl documentation: https://eksctl.io/

## 📝 Notes

- **Region**: This guide uses `us-east-1`. You can use any AWS region that supports EKS and Fargate.
- **Costs**: Running this setup incurs AWS charges. Remember to delete resources when done.
- **Account ID**: Replace `<your-account-id>` with your actual AWS account ID in commands.
- **VPC ID**: Replace `<your-vpc-id>` with your actual VPC ID when installing the ALB controller.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Gilbert Daniel**
- GitHub: [@GilbertDaniel](https://github.com/GilbertDaniel)

---

## 🎮 Accessing Your Application

Once deployed successfully, you can access the 2048 game:

1. Get the ALB URL:
   ```bash
   kubectl get ingress -n game-2048
   ```

2. Look for the `ADDRESS` field in the output

3. Open the URL in your browser to play the game!

---

**⭐ If you find this project helpful, please give it a star!**
