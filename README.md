# Kubernetes Learning Lab (miko-project) 🚀

This project is a dedicated environment for learning **Kubernetes (K8s)** implementation using **Minikube** on **Arch Linux**. It follows industry-standard practices by decoupling infrastructure configuration from application source code.

---

## 🏗️ Project Architecture

The project is structured to separate concerns between development and orchestration:

```text
.
├── backend/            # FastAPI Application & Dockerfile
├── k8s/                # Kubernetes Manifests (YAML)
│   ├── configmap.yaml  # Non-sensitive environment variables
│   ├── secret.yaml     # Encrypted sensitive data (Passwords/Keys)
│   └── deployment.yaml # Pod & Replica specifications
├── pgbackups/          # Local persistent database backups
├── .gitignore          # Git exclusion rules for Python & K8s
└── README.md           # Project documentation

🛠️ Prerequisites

Before starting, ensure your Arch Linux system has the following tools installed:

    Docker: Container runtime.

    Minikube: Local Kubernetes cluster.

    kubectl: The Kubernetes command-line tool.

    Python 3.10+: For local backend development.

🚀 Getting Started (Step-by-Step)
1. Initialize Minikube

Start the local cluster using the Docker driver:
Bash

minikube start --driver=docker

2. Prepare the Container Environment

To build Docker images directly into the Minikube internal registry (without pushing to Docker Hub):
Bash

eval $(minikube docker-env)

3. Build the Backend Image

Navigate to the root and build your application image:
Bash

docker build -t miko-backend:v1 ./backend

4. Deploy to Kubernetes

Apply the manifests in the correct order (Configuration -> Storage -> Workloads):
Bash

# Apply all manifests in the k8s directory
kubectl apply -f k8s/

5. Access the Application

Since Minikube runs in a localized network, use the following command to generate an access URL:
Bash

minikube service miko-backend-service --url

🔐 Configuration Management
Component	Purpose
ConfigMaps	Manages DB_USER, DB_NAME, and App Ports.
Secrets	Manages DB_PASSWORD and SECRET_KEY (Base64 encoded).
PVC	Ensures PostgreSQL data persistence across Pod restarts.
📝 Common Commands

    Check Status: kubectl get all

    View Logs: kubectl logs -f deployment/miko-backend

    Cluster Dashboard: minikube dashboard

    Stop Cluster: minikube stop

Developed with ❤️ on Arch Linux.
