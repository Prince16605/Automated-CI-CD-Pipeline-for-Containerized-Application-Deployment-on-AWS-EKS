# Automated CI/CD Pipeline for Containerized Application Deployment on AWS EKS

An end-to-end DevOps project that demonstrates how a web application can be containerized with Docker and prepared for automated delivery to Amazon EKS using Jenkins.

> **Current repository status:** The repository currently contains a static website and an Apache-based Dockerfile. No Jenkinsfile or Kubernetes manifests were present in the repository root when this README was prepared. The CI/CD and EKS sections below describe the intended workflow, not a claim that every stage is already configured.

## Project Overview

The application is a static website served by Apache HTTP Server inside a Docker container. The intended delivery workflow connects GitHub, Jenkins, Docker, Docker Hub and Amazon EKS to make application releases repeatable.

### Objectives
- Maintain application source code in GitHub.
- Build a Docker image for the website.
- Publish versioned images to Docker Hub.
- Deploy the container to Amazon EKS using Kubernetes.
- Automate build and deployment steps through Jenkins.

## Architecture

```text
Developer
   | git push
   v
GitHub Repository
   | webhook / pipeline trigger
   v
Jenkins Server
   | checkout source
   | build Docker image
   | tag image
   v
Docker Hub
   | image pull
   v
Amazon EKS Cluster
   |
   +---------------------------+
   |                           |
   v                           v
Worker Node 1              Worker Node 2
   |                           |
Kubernetes Pod             Kubernetes Pod
   |                           |
   +------ Website Application-+
```

**Workflow:** Developer → GitHub → Jenkins → Docker build → Docker Hub → Amazon EKS → Kubernetes Pods.

Configure the webhook, Jenkins pipeline, EKS access and Kubernetes resources in your environment before treating the workflow as active.

## Technology Stack

| Technology | Purpose |
|---|---|
| Git & GitHub | Source code management |
| Jenkins | CI/CD orchestration |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| AWS EKS | Managed Kubernetes service |
| Kubernetes | Container orchestration |
| Ubuntu / Linux | Server environment |
| Apache HTTP Server | Serves the static website |

## Repository Structure

```text
.
├── index.html
├── project-detail.html
├── Dockerfile
├── css/
├── js/
├── images/
├── fonts/
└── README.md
```

The repository currently contains the website source and Dockerfile. Add a `Jenkinsfile` and Kubernetes manifests such as `deployment.yaml` and `service.yaml` as you implement those stages.

## Docker: Build and Run Locally

The current Dockerfile uses Ubuntu, installs Apache, copies the repository files into Apache's web root and starts Apache in the foreground.

### Build the image
Run these commands from the repository root:

```bash
docker build -t eks-cicd-web:latest .
```

### Run the container

```bash
docker run -d --name eks-cicd-web -p 8080:80 eks-cicd-web:latest
```

### Verify

```bash
docker ps
docker logs eks-cicd-web
```

Open `http://localhost:8080` in your browser.

### Stop and remove

```bash
docker stop eks-cicd-web
docker rm eks-cicd-web
```

## Docker Hub: Publish an Image

Create a Docker Hub repository, then authenticate, tag and push the image. Replace the placeholder with your Docker Hub username.

```bash
docker login
docker tag eks-cicd-web:latest <dockerhub-username>/eks-cicd-web:v1
docker push <dockerhub-username>/eks-cicd-web:v1
```

Use a unique version tag for each release instead of relying only on `latest`.

## Amazon EKS: Deployment Workflow

The intended deployment process is:
1. Create or use an Amazon EKS cluster with worker nodes.
2. Configure AWS credentials and Kubernetes access for the deployment environment.
3. Ensure the cluster can pull the published image. Public images can be pulled directly; private images require registry authentication configured securely.
4. Create Kubernetes Deployment and Service resources that reference the image tag.
5. Verify the rollout and application availability.

Useful commands after applying your Kubernetes manifests:

```bash
kubectl get nodes
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl rollout status deployment/<deployment-name>
```

> These are verification examples. This repository did not contain Kubernetes manifests when this README was prepared, so the deployment name, Service type and ports must match the resources you create.

## Intended Jenkins Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Clone or fetch the latest source from GitHub |
| Build | Build the Docker image |
| Test / Verify | Confirm the image builds and the container starts |
| Login | Authenticate to Docker Hub through Jenkins credentials |
| Push | Publish a versioned image |
| Deploy | Update the Kubernetes Deployment in EKS |
| Verify | Check rollout status and running Pods |

### Credentials and security
- Store secrets in Jenkins Credentials or an approved secrets manager.
- Never hard-code AWS access keys, Docker Hub passwords, tokens or kubeconfig contents in source code.
- Apply least-privilege IAM permissions and narrowly scoped EKS access.
- Prefer immutable image tags based on a Git commit ID or build number.

## Validation Checklist

- [ ] Website opens at `http://localhost:8080`.
- [ ] Docker image builds successfully.
- [ ] Container starts and Apache serves the website.
- [ ] Image is pushed to the correct Docker Hub repository.
- [ ] Jenkins can access the GitHub repository.
- [ ] Jenkins can build and publish the image securely.
- [ ] EKS cluster and worker nodes are healthy.
- [ ] Kubernetes Deployment references the intended image tag.
- [ ] Pods become Ready and the Service exposes the application.

## Troubleshooting

| Problem | What to check |
|---|---|
| Docker build fails | Dockerfile, build context and Docker daemon status |
| Container exits | `docker logs <container-name>` |
| Website is unreachable | Container status, port mapping and Apache logs |
| Docker Hub push denied | Registry username, repository name and credentials |
| Pod shows ImagePullBackOff | Image name/tag and registry authentication |
| Pod stays Pending | Node capacity, scheduling events and cluster health |
| Deployment rollout fails | `kubectl describe deployment <deployment-name>` and Pod events |

## Future Improvements

- Add a declarative Jenkinsfile with automated stages.
- Add Kubernetes Deployment and Service manifests.
- Add automated tests and container image vulnerability scanning.
- Use immutable image tags and controlled release promotion.
- Add monitoring, centralized logging and deployment notifications.
- Configure readiness/liveness probes and resource requests/limits.

## Author

**Prince Vaghasiya**

- GitHub: [@Prince16605](https://github.com/Prince16605)
- Repository: [Automated CI/CD Pipeline for Containerized Application Deployment on AWS EKS](https://github.com/Prince16605/Automated-CI-CD-Pipeline-for-Containerized-Application-Deployment-on-AWS-EKS)

⭐ If you find this project useful, consider giving the repository a star.