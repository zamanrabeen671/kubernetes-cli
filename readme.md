Deploy NodeJS-MySQL App in Kubernetes
Running your Node.js and MySQL application on Kubernetes involves several steps, including creating Kubernetes manifests for your deployments, services, and configuring environment variables. Below is a detailed solution to deploy your application on Kubernetes.

![alt text](image.png)


Prerequisites
A running Kubernetes cluster.
kubectl configured to interact with your cluster.
Docker installed and configured to build your images.
A Docker registry (like Docker Hub or Google Container Registry) to push your Docker images.

Step 1: Dockerize Your Application
Ensure your Docker image for the Node.js application is ready. We assume you have a Dockerfile as provided earlier. Build and push your Docker images to a Docker registry.


# Build the Docker image
docker build -t minhaz71/nodejs-mysql-app:latest .

# Push the image to Docker Hub
docker push minhaz71/nodejs-mysql-app:latest

You can use your own Dockerhub username instead of 'minhaz71' here.

Step 2: Kubernetes Manifests
Create the necessary Kubernetes manifests for your application. We'll need:

A MySQL Deployment and Service.
A Node.js Application Deployment and Service.
ConfigMaps or Secrets for environment variables.
1. MySQL Deployment and Service
Create a file named mysql-deployment.yaml: