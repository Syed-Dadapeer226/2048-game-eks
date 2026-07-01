# 🎮 2048 game - AWS EKS Setup

## Pre-requisites

Before getting started, make sure you have the following installed and configured:

- [**AWS CLI**](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  - Install and configure the AWS CLI.
  - Verify your AWS credentials:

    ```bash
    # Displays the AWS account and IAM user/role currently in use
    aws sts get-caller-identity
    ```

- [**kubectl**](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html#kubectl-install-update)
- [**eksctl**](https://docs.aws.amazon.com/eks/latest/eksctl/installation.html)
- [**Helm**](https://helm.sh/docs/intro/install/) (required for installing the AWS Load Balancer Controller)

---

## 1. Create an Amazon EKS Cluster

### Option 1: Create a cluster with EC2 worker nodes

```bash
eksctl create cluster --name <CLUSTER_NAME> --region ap-south-1 --nodes 2
```

### Option 2: Create a cluster with AWS Fargate

```bash
eksctl create cluster \
  --name <CLUSTER_NAME> \
  --region ap-south-1 \
  --fargate
```

> **Note:** Cluster creation typically takes approximately **10 minutes**.

---

## 2. Update kubeconfig

Configure `kubectl` to connect to your EKS cluster.

```bash
aws eks update-kubeconfig \
  --name <CLUSTER_NAME> \
  --region ap-south-1
```

---

## 3. Create a Fargate Profile *(Fargate clusters only)*

Skip this step if you're using EC2 worker nodes.

```bash
eksctl create fargateprofile \
  --cluster <CLUSTER_NAME> \
  --region ap-south-1 \
  --name <FARGATE_PROFILE_NAME> \
  --namespace <NAMESPACE>
```

---

## 4. Deploy the Sample Application

Deploy the sample application along with its Service and Ingress.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```

Verify the deployed resources:

```bash
kubectl get all -n <NAMESPACE>
```

---

## 5. Install the AWS Load Balancer Controller (ALB)

This controller provisions an **Application Load Balancer (ALB)** so your application can be accessed from the internet.

### Step 5.1: Configure the IAM OIDC Provider

Associate the IAM OIDC provider with your cluster.

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster <CLUSTER_NAME> \
  --approve
```

To verify whether an OIDC provider already exists:

```bash
aws eks describe-cluster \
  --name <CLUSTER_NAME> \
  --query "cluster.identity.oidc.issuer" \
  --output text | cut -d '/' -f 5
```

---

### Step 5.2: Create the IAM Policy

Download the IAM policy.

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
```

Create the IAM policy.

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

---

### Step 5.3: Create the IAM Service Account

```bash
eksctl create iamserviceaccount \
  --cluster=<CLUSTER_NAME> \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name=AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<AWS_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
```

---

### Step 5.4: Install the AWS Load Balancer Controller

#### Add the Helm repository

```bash
helm repo add eks https://aws.github.io/eks-charts
```

#### Update the repository

```bash
helm repo update
```

#### Install the controller

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=<CLUSTER_NAME> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=<AWS_REGION> \
  --set vpcId=<VPC_ID>
```

Verify that the controller is running.

```bash
kubectl get deployment \
  -n kube-system \
  aws-load-balancer-controller
```

---

## Cleanup

⚠️ **Important:** To avoid unnecessary AWS charges, remember to delete all AWS resources created during this practical when you're finished.

Delete the EKS cluster:

```bash
eksctl delete cluster \
  --name <CLUSTER_NAME> \
  --region ap-south-1
```
