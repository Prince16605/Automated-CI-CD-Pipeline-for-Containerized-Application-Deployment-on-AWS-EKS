# Automated CI/CD Pipeline for Containerized Application Deployment on AWS EKS

<div align="center">

**GitHub → Jenkins → Docker Hub → Amazon EKS → Kubernetes**

![AWS](https://img.shields.io/badge/AWS-EKS-orange?logo=amazon-aws)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-red?logo=jenkins)
![Docker](https://img.shields.io/badge/Container-Docker-blue?logo=docker)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?logo=kubernetes)
![Region](https://img.shields.io/badge/Region-ap--south--1-232F3E?logo=amazon-aws)

</div>

## 📌 Project Overview

This project demonstrates an end-to-end DevOps workflow for building, packaging and deploying a containerized web application. Source code is maintained in GitHub, Jenkins orchestrates the CI/CD job, Docker creates the application image, Docker Hub stores image tags, and Amazon Elastic Kubernetes Service (EKS) provides the Kubernetes environment for running application Pods.

The application is a static website served by Apache HTTP Server inside a Docker container. The Dockerfile installs Apache, copies website files to `/var/www/html`, and starts Apache in the foreground.

## 🎯 Project Objectives

- Manage application source code with Git and GitHub.
- Build a Docker image for the static website.
- Push versioned container images to Docker Hub.
- Automate CI/CD activities through Jenkins.
- Run the containerized application on Amazon EKS using Kubernetes Pods.
- Expose the deployed application through an AWS Load Balancer.

## 🏗️ Architecture

```mermaid
flowchart TD
    A[Developer] -->|Git push| B[GitHub Repository]
    B -->|Webhook / Jenkins trigger| C[Jenkins Master on EC2]
    C -->|Clone source code| D[Docker Build]
    D --> E[Docker Image]
    E -->|Push image| F[Docker Hub Registry]
    F -->|Pull image| G[Amazon EKS Cluster]
    G --> H[Worker Node 1]
    G --> I[Worker Node 2]
    H --> J[Application Pod]
    I --> K[Application Pod]
    J --> L[AWS LoadBalancer Service]
    K --> L
    L --> M[Users]
```

### CI/CD Workflow

1. Developer pushes application changes to the GitHub repository.
2. Jenkins checks out the source code.
3. Jenkins builds a Docker image using the Dockerfile.
4. The image is tagged with the Jenkins build number and `latest`.
5. Jenkins pushes the image to Docker Hub.
6. Jenkins configures access to the Amazon EKS cluster.
7. Kubernetes deploys the image in Pods across the worker-node group.
8. The application is accessed through the configured AWS LoadBalancer Service.

## 🧰 Technology Stack

| Technology | Role |
|---|---|
| Git & GitHub | Source-code version control |
| Jenkins | CI/CD orchestration |
| Docker | Build and package the web application |
| Docker Hub | Store and version container images |
| Amazon EC2 | Host Dev, Jenkins and worker servers |
| Amazon EKS | Managed Kubernetes cluster |
| Kubernetes | Run and manage application Pods |
| Apache HTTP Server | Serve the static website |
| Ubuntu / Linux | Server administration |

## ☁️ AWS Infrastructure

The screenshots show the following environment in **Asia Pacific (Mumbai) – `ap-south-1`**:

| Resource | Observed configuration |
|---|---|
| EC2 instances | `Dev-server`, `jenkins-master`, `worker1`, `worker2` |
| EKS cluster | `cluster1` |
| Kubernetes version | `1.36` (as displayed in the EKS console) |
| EKS node group | `Node-group-1` |
| Node group size | 2 nodes |
| Instance type | `c7i-flex.large` |
| Docker Hub repository | `prince16605/docker-repo-5` |

## 📂 Repository Structure

```text
.
├── index.html
├── project-detail.html
├── Dockerfile
├── Pipeline
├── Deployment.yml
├── Service.yml
├── css/
├── js/
├── images/
├── fonts/
├── screenshots/
│   ├── 01-application-on-load-balancer.webp
│   ├── 02-jenkins-dashboard.webp
│   ├── 03-dockerhub-repositories.webp
│   ├── 04-aws-ec2-instances.webp
│   ├── 05-eks-cluster-overview.webp
│   ├── 06-eks-node-group.webp
│   ├── 07-aws-iam-user-redacted.webp
│   ├── 08-jenkins-build-executor.webp
│   ├── 09-jenkins-build-history.webp
│   └── 10-dockerhub-image-tags.webp
└── README.md
```

## 🐳 Docker Build and Run

The Dockerfile uses Ubuntu, installs Apache, copies the website into Apache's document root and runs Apache in the foreground.

### Build the image

```bash
docker build -t eks-cicd-web:latest .
```

### Run locally

```bash
docker run -d --name eks-cicd-web -p 8080:80 eks-cicd-web:latest
```

Open `http://localhost:8080` to test the website.

### Verify and stop

```bash
docker ps
docker logs eks-cicd-web
docker stop eks-cicd-web
docker rm eks-cicd-web
```

## 📦 Docker Hub

The screenshots show the repository `prince16605/docker-repo-5` and tags including `latest`, `1` and `2`.

Example commands to publish another version:

```bash
docker login
docker build -t prince16605/docker-repo-5:3 .
docker push prince16605/docker-repo-5:3
```

Use a new tag for each release. Do not place registry passwords or access tokens in scripts.

## ⚙️ Jenkins CI/CD Pipeline

The repository's `Pipeline` file defines a declarative Jenkins pipeline. The screenshots show the Jenkins job `job21-final` and successful build history entries.

| Pipeline stage | Activity |
|---|---|
| Clone Code | Clone the configured GitHub source repository |
| Build Docker Image | Build an image tagged with the Jenkins build number and `latest` |
| Push to DockerHub | Authenticate using Jenkins credential ID `dockerhub` and push both tags |
| Configure AWS & EKS | Use credential ID `aws-cred`, region `ap-south-1` and cluster `cluster1` |
| Deploy to EKS | Apply Kubernetes resources, update the Deployment image and wait for rollout |

### Jenkins credentials

Configure these credential IDs in Jenkins:

- `dockerhub` – Docker Hub username and password.
- `aws-cred` – AWS credentials with the required EKS permissions.

Store secrets in Jenkins Credentials or an approved secrets manager. Never commit access keys, passwords, tokens or kubeconfig files to GitHub.

## ☸️ Kubernetes / EKS

The checked-in manifests define:

- Deployment: `deployment1`
- Replicas: `2`
- Container name: `container1`
- Container port: `80`
- Service: `service1`
- Service type: `LoadBalancer`
- Service port / target port: `80`

Useful verification commands:

```bash
kubectl get nodes -o wide
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl rollout status deployment/deployment1
```

## ⚠️ Configuration Consistency Checks

Before running a new deployment, review these mismatches in the current repository files:

1. `Pipeline` clones `https://github.com/Prince16605/git-repo-5.git`. Confirm that this is the intended application source repository.
2. `Pipeline` pushes to `prince16605/docker-repo-5`, but `Deployment.yml` currently references `lekharaj/docker-repo-5:latest`. Update the Deployment image to the same Docker Hub repository used by the pipeline.
3. `Pipeline` applies manifests from `/k8s/`, while `Deployment.yml` and `Service.yml` are at the repository root. Ensure the Jenkins agent has the expected directory or change the pipeline to apply the checked-out manifest paths.
4. The pipeline expects Jenkins credential IDs `dockerhub` and `aws-cred`. Make sure these IDs exist or update the pipeline.
5. The pipeline runs `kubectl set image deployment/deployment1 container1=...`; keep the Deployment and container names aligned with the manifest.

These checks help prevent an image push from succeeding while the EKS deployment fails or uses an unintended image.

## 🖼️ Project Screenshots

The screenshots below document the deployed application and the main DevOps/AWS components. Upload the matching image files to the repository's `screenshots/` folder for them to render on GitHub.

### 1. Application through AWS Load Balancer

![Application running through AWS Load Balancer](screenshots/01-application-on-load-balancer.webp)

### 2. Jenkins Dashboard

![Jenkins dashboard showing the project job](screenshots/02-jenkins-dashboard.webp)

### 3. Docker Hub Repositories

![Docker Hub repositories](screenshots/03-dockerhub-repositories.webp)

### 4. AWS EC2 Instances

![EC2 instances for Dev, Jenkins and worker nodes](screenshots/04-aws-ec2-instances.webp)

### 5. Amazon EKS Cluster

![Amazon EKS cluster overview](screenshots/05-eks-cluster-overview.webp)

### 6. EKS Managed Node Group

![EKS node group configuration](screenshots/06-eks-node-group.webp)

### 7. AWS IAM Configuration

![IAM user configuration with access key identifier redacted](screenshots/07-aws-iam-user-redacted.webp)

### 8. Jenkins Build Executor

![Jenkins build executor running the pipeline](screenshots/08-jenkins-build-executor.webp)

### 9. Jenkins Build History

![Jenkins build history showing successful builds](screenshots/09-jenkins-build-history.webp)

### 10. Docker Hub Image Tags

![Docker Hub image tags](screenshots/10-dockerhub-image-tags.webp)

## 🔍 Troubleshooting

| Issue | Checks |
|---|---|
| Docker container exits | Run `docker logs <container-name>` |
| Website is unreachable | Check container status, port mapping and Apache logs |
| Docker Hub push denied | Check Docker login, repository name and Jenkins credentials |
| Pod shows `ImagePullBackOff` | Check image name/tag and registry authentication |
| Pod remains `Pending` | Inspect node capacity, scheduling events and node health |
| Deployment rollout fails | Run `kubectl describe deployment deployment1` and inspect Pod events |

## 🔐 Security Notes

- Do not publish AWS access keys, secret keys, passwords or tokens.
- Use Jenkins Credentials for registry and cloud credentials.
- Apply least-privilege IAM permissions.
- Redact account-specific identifiers from screenshots wherever practical.
- Rotate any credential that has been exposed publicly.

## 👨‍💻 Author

**Prince Vaghasiya**

- GitHub: [@Prince16605](https://github.com/Prince16605)
- Repository: [Automated CI/CD Pipeline for Containerized Application Deployment on AWS EKS](https://github.com/Prince16605/Automated-CI-CD-Pipeline-for-Containerized-Application-Deployment-on-AWS-EKS)

---

⭐ If you find this project useful, consider giving the repository a star.
