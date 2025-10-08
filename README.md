# Kubernetes CI/CD (EKS) — Full Project README

Goal: a production-style CI/CD pipeline that builds a Dockerized Flask app, pushes the image to Amazon ECR, and deploys it to Amazon EKS using Helm, all automated with GitHub Actions.

This README is a ready-to-copy file for your repo. It contains step-by-step commands, example files, the exact GitHub Actions workflow, IAM notes and troubleshooting tips.

### Table of contents

Project overview

Repo structure

App code (Flask)

Dockerfile

Helm chart (templates + values)

Local build & test (optional)

AWS / EKS setup (step-by-step)

Amazon ECR setup & push image

GitHub Actions workflow (complete)

GitHub Secrets to create

Deploy & verification commands

Troubleshooting & tips

Cleanup

Next steps / hardening

## 1. Project overview

Simple Flask app that returns JSON at /.

Containerized with Docker.

Helm chart manages Kubernetes Deployment + Service.

CI builds the image, pushes to ECR and runs helm upgrade --install against EKS.

## 2. Repo structure (copy this into your repo)


k8s-eks-demo/
├── app/
│   ├── app.py
│   └── requirements.txt
├── Dockerfile
├── helm-chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       └── service.yaml
└── .github/
    └── workflows/
        └── ci-cd-eks.yml



## 3. App code (app/app.py)
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/')
def hello():
    return jsonify(message="Hello from EKS!")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)


app/requirements.txt

Flask==2.3.2

## 4. Dockerfile (project root)
FROM python:3.11-slim

WORKDIR /app

COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 5000

CMD ["python", "app.py"]

## 5. Helm chart

### helm-chart/Chart.yaml

apiVersion: v2
name: k8s-eks-demo
description: Demo Flask app for EKS deploy via Helm
version: 0.1.0
appVersion: "1.0"


### helm-chart/values.yaml (update repository after creating ECR)

replicaCount: 1

image:
  repository: <ECR_REPOSITORY_URI>   # e.g. 123456789012.dkr.ecr.us-east-1.amazonaws.com/k8s-eks-demo
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 5000


### helm-chart/templates/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "k8s-eks-demo.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ include "k8s-eks-demo.name" . }}
  template:
    metadata:
      labels:
        app: {{ include "k8s-eks-demo.name" . }}
    spec:
      containers:
        - name: {{ include "k8s-eks-demo.name" . }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}


### helm-chart/templates/service.yaml

apiVersion: v1
kind: Service
metadata:
  name: {{ include "k8s-eks-demo.fullname" . }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ include "k8s-eks-demo.name" . }}
  ports:
    - protocol: TCP
      port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.port }}


Tip: you can helm template helm-chart/ locally to preview rendered manifests.

## 6. Local build & test (optional)

Build locally and run to verify app works before pushing:

###### build
docker build -t k8s-eks-demo:local .

###### run
docker run --rm -p 5000:5000 k8s-eks-demo:local

###### test
curl http://localhost:5000
###### {"message":"Hello from EKS!"}

## 7. AWS / EKS setup — step-by-step

Prereqs on your machine: aws CLI, kubectl, eksctl, helm, docker. Configure AWS CLI with credentials first: aws configure.

### 7.1 Install prerequisites

(macOS/Homebrew examples)

brew install awscli kubectl helm docker
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl

### 7.2 Create EKS cluster with eksctl

This creates an EKS control plane + managed nodegroup. Adjust region/instance types to your budget.

eksctl create cluster \
  --name ci-demo-cluster \
  --version 1.28 \
  --region us-east-1 \
  --nodegroup-name linux-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 3 \
  --managed


After creation, eksctl updates your ~/.kube/config automatically.

### 7.3 Verify cluster
kubectl get nodes
kubectl get pods -n kube-system

## 8. Amazon ECR setup & push image
### 8.1 Create ECR repository
aws ecr create-repository --repository-name k8s-eks-demo --region us-east-1


Record the repository URI printed by the command (format: 123456789012.dkr.ecr.us-east-1.amazonaws.com/k8s-eks-demo). Put that into helm-chart/values.yaml → image.repository.

### 8.2 Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

### 8.3 Build & push image (locally)
docker build -t k8s-eks-demo:latest .
docker tag k8s-eks-demo:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/k8s-eks-demo:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/k8s-eks-demo:latest


If pushing from CI, the GitHub workflow will do the same steps (see below).

## 9. GitHub Actions workflow (complete)

Create .github/workflows/ci-cd-eks.yml with this content (copy as-is; update region, repository and cluster name via GitHub Secrets):

name: CI/CD to EKS

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repo
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build & push Docker image to ECR
        run: |
          docker build -t k8s-eks-demo:latest .
          docker tag k8s-eks-demo:latest ${{ secrets.ECR_REPOSITORY }}:latest
          docker push ${{ secrets.ECR_REPOSITORY }}:latest

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repo
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Setup kubectl
        uses: azure/setup-kubectl@v3
        with:
          version: 'v1.28.0'

      - name: Setup Helm
        uses: azure/setup-helm@v3
        with:
          version: v3.12.0

      - name: Update kubeconfig for EKS
        run: |
          aws eks update-kubeconfig --region ${{ secrets.AWS_REGION }} --name ${{ secrets.CLUSTER_NAME }}

      - name: Deploy with Helm
        run: |
          helm upgrade --install k8s-eks-demo helm-chart/ --namespace default --create-namespace


Notes:

aws-actions/configure-aws-credentials uses the provided secrets to authenticate to AWS.

aws eks update-kubeconfig writes a kubeconfig to the runner so kubectl and helm can talk to the EKS cluster.

helm upgrade --install installs the chart if it doesn’t exist, or updates it if it does.

## 10. GitHub Secrets to create

In your GitHub repo: Settings → Secrets → Actions → New repository secret.

Create these secrets:

Name	Example / Value	Purpose
AWS_ACCESS_KEY_ID	from IAM user	AWS CLI auth (used by GitHub Actions)
AWS_SECRET_ACCESS_KEY	from IAM user	AWS CLI auth
AWS_REGION	us-east-1	region for ECR and EKS
ECR_REPOSITORY	123456789012.dkr.ecr.us-east-1.amazonaws.com/k8s-eks-demo	full ECR URI
CLUSTER_NAME	ci-demo-cluster	EKS cluster name

Security note: For learning you can create an IAM user with AdministratorAccess and use its keys. For production, follow least-privilege policies (example below).

Example minimal IAM policy (recommended over AdministratorAccess)

This JSON contains a small set of permissions for pushing to ECR and reading EKS cluster info (used by CI). You may need to adapt to your organization and add additional permissions if CI must create repos or manage roles.

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ECRPush",
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:DescribeRepositories"
      ],
      "Resource": "*"
    },
    {
      "Sid": "EKSDescribe",
      "Effect": "Allow",
      "Action": [
        "eks:DescribeCluster"
      ],
      "Resource": "*"
    },
    {
      "Sid": "STS",
      "Effect": "Allow",
      "Action": [
        "sts:GetCallerIdentity"
      ],
      "Resource": "*"
    }
  ]
}


If you want the CI to create ECR repositories, add ecr:CreateRepository. If nodes cannot pull images you may need iam:PassRole depending on your setup. For learning, Admin is fine; for production refine the policy.

## 11. Deploy & verification commands

After pushing to main, the GitHub Action will run.

To verify from your machine:

# check pods & services
kubectl get pods -n default
kubectl get svc -n default

# logs
kubectl logs -l app=k8s-eks-demo -n default

# port forward to test locally
kubectl port-forward svc/k8s-eks-demo 5000:5000 -n default

# then in a browser:
http://localhost:5000
# expected: {"message":"Hello from EKS!"}


You can also helm list -n default to see releases.

## 12. Troubleshooting & common gotchas

No such file ~/.kube/config — happens if aws eks update-kubeconfig failed. Check AWS permissions and cluster name.

ImagePullBackOff / unauthorized — confirm image exists in ECR and IAM role for nodes has ECR read rights. Use kubectl describe pod <pod> to see error.

Docker push fails in Action — confirm ECR_REPOSITORY secret is correct and aws-actions/amazon-ecr-login step succeeded.

Helm upgrade fails — run helm template helm-chart/ locally to verify templates render, and run kubectl apply -f on the rendered manifest for debugging.

Permissions errors — double-check IAM user keys in GitHub Secrets and the user’s attached policies.

Nodes cannot pull private ECR images — ensure the node instance role has AmazonEC2ContainerRegistryReadOnly or equivalent.

## 13. Cleanup (destroy resources to avoid charges)
##### delete Helm release
helm uninstall k8s-eks-demo --namespace default

##### delete ECR repository (optional)
aws ecr delete-repository --repository-name k8s-eks-demo --region us-east-1 --force

##### delete EKS cluster
eksctl delete cluster --name ci-demo-cluster --region us-east-1

