# Install EKS

Please follow the prerequisites doc before this.

## Install using Fargate

**Description:** This command creates a new Amazon EKS (Elastic Kubernetes Service) cluster named "2048-game-cluster" in the us-east-1 region using AWS Fargate. Fargate is a serverless compute engine that eliminates the need to manage EC2 instances - AWS handles the infrastructure automatically.

```
eksctl create cluster --name 2048-game-cluster --region us-east-1 --fargate
```

## Delete the cluster

**Description:** This command completely removes the EKS cluster and all associated resources (Fargate profiles, networking, etc.). Use this when you want to clean up and avoid ongoing AWS charges.

```
eksctl delete cluster --name 2048-game-cluster --region us-east-1
```

## Update KubeConfig

**Description:** This command updates your local kubectl configuration file (~/.kube/config) with the credentials and connection information needed to interact with your EKS cluster. After running this, you can use kubectl commands to manage your cluster.

```
aws eks update-kubeconfig --name 2048-game-cluster --region us-east-1 
```

## Create Fargate profile

**Description:** This creates a Fargate profile that tells EKS which pods should run on Fargate. Specifically, it configures Fargate to run pods in the "game-2048" namespace. This ensures your 2048 game application will run on serverless Fargate compute instead of requiring EC2 nodes.

```
eksctl create fargateprofile \
    --cluster 2048-game-cluster \
    --region us-east-1 \
    --name alb-2048-app \
    --namespace game-2048
```

## Deploy the deployment, service and Ingress

**Description:** This applies a Kubernetes manifest that deploys the 2048 game application to your cluster. It creates the deployment (pods running the game), a service (internal networking), and an Ingress resource (defines how external traffic should reach the app via a load balancer).

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```

# Configure IAM OIDC provider 

**Description:** This sets an environment variable with your cluster name for use in subsequent commands. It makes the following commands more flexible and reusable.

```
export cluster_name=2048-game-cluster
```

**Description:** This retrieves the OIDC (OpenID Connect) provider ID from your EKS cluster and stores it in a variable. OIDC allows Kubernetes service accounts to assume IAM roles, enabling pods to securely access AWS services.

```
oidc_id=$(aws eks describe-cluster --name $cluster_name --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5) 
```

## Check if there is an IAM OIDC provider configured already

**Description:** This checks if an OIDC provider is already registered in IAM for your cluster.

- aws iam list-open-id-connect-providers | grep $oidc_id | cut -d "/" -f4\n 

If not, run the below command

**Description:** This associates an IAM OIDC identity provider with your EKS cluster. This is required to enable IAM roles for service accounts (IRSA), which allows Kubernetes pods to authenticate with AWS services securely.

```
eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve --region us-east-1
```

# How to setup alb add on

Download IAM policy

**Description:** This downloads the IAM policy JSON file that defines the permissions needed by the AWS Load Balancer Controller. The controller needs these permissions to create and manage AWS Application Load Balancers on behalf of your Kubernetes Ingress resources.

```
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
```

Create IAM Policy

**Description:** This creates an IAM policy in your AWS account using the downloaded JSON file. The policy grants specific permissions needed by the Load Balancer Controller to manage ALBs, target groups, security groups, and other networking resources.

```
aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json
```

Create IAM Role

**Description:** This creates a Kubernetes service account and an IAM role with a trust relationship that allows the service account to assume the role (IRSA - IAM Roles for Service Accounts). It attaches the previously created IAM policy to this role. The Load Balancer Controller will use this service account to interact with AWS APIs.

```
eksctl create iamserviceaccount \
  --cluster=2048-game-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<your-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
  --region us-east-1 --approve
```

## Deploy ALB controller

Add helm repo

**Description:** This adds the official EKS Helm chart repository to your local Helm installation. Helm is a package manager for Kubernetes, and this repository contains the AWS Load Balancer Controller chart.

```
helm repo add eks https://aws.github.io/eks-charts
```

Update the repo

**Description:** This refreshes the local cache of Helm charts from the EKS repository, ensuring you have access to the latest version of the AWS Load Balancer Controller chart.

```
helm repo update eks
```

Install

**Description:** This installs the AWS Load Balancer Controller in your cluster using Helm. The controller watches for Kubernetes Ingress resources and automatically creates/manages AWS Application Load Balancers. It uses the service account created earlier (serviceAccount.create=false means use existing) and is configured with your cluster name, region, and VPC ID.

```
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=2048-game-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=<your-vpc-id>
```

Verify that the deployments are running.

**Description:** This checks the status of the AWS Load Balancer Controller deployment in the kube-system namespace. You should see the deployment with the desired number of replicas running, confirming that the controller is operational and ready to manage load balancers.

```
kubectl get deployment -n kube-system aws-load-balancer-controller
```

