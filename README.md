# EKS Flask Deployment with Terraform, Helm, and GitLab CI/CD

## Overview

This project demonstrates a **production-style DevOps workflow** for deploying a containerized Flask application to **Amazon EKS** using **Terraform for infrastructure provisioning**, **Helm for Kubernetes application deployment**, and **GitLab CI/CD for automation**.

The goal of this project is to showcase end-to-end DevOps skills, including Infrastructure as Code (IaC), containerization, Kubernetes orchestration, CI/CD pipelines, and safe teardown of cloud resources.

---

## Architecture

**Tools & Technologies Used:**

* AWS (EKS, VPC, EC2 worker nodes, ELB)
* Terraform (IaC)
* Docker (containerization)
* Kubernetes (EKS)
* Helm (Kubernetes package management)
* GitLab CI/CD (automation)
* Flask (Python web application)

**High-level flow:**

1. Terraform provisions AWS infrastructure and an EKS cluster
2. GitLab CI builds and pushes a Docker image for the Flask app
3. Helm deploys the Flask application to EKS
4. Kubernetes Service exposes the application via an AWS Load Balancer
5. Optional manual pipeline stage destroys all infrastructure

---

## Repository Structure

```
.
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── helm/
│   └── flask-chart/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
├── flask/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
└── .gitlab-ci.yml
```

---

## Flask Application

* Simple Python Flask web service
* Runs on port `5000`
* Containerized using Docker

The application is intentionally minimal to keep the focus on **infrastructure and deployment automation**.

---

## Infrastructure (Terraform)

Terraform is used to:

* Create a VPC and networking components
* Provision an Amazon EKS cluster
* Configure worker node groups
* Output cluster connection details

Terraform state ensures reproducible and auditable infrastructure changes.

---

## Kubernetes Deployment (Helm)

Helm is used to manage Kubernetes manifests:

* `deployment.yaml` defines pod replicas, container image, ports, and resource limits
* `service.yaml` exposes the application using a Kubernetes Service

All configuration is parameterized via `values.yaml`, allowing environment-specific customization without changing templates.

---

## CI/CD Pipeline (GitLab)

The GitLab pipeline includes the following stages:

### 1. Terraform Apply

* Initializes and applies Terraform configuration
* Provisions all required AWS resources

### 2. Docker Build

* Builds the Flask Docker image
* Pushes the image to Docker Hub

### 3. Helm Deploy

* Deploys (or upgrades) the Flask application on EKS using Helm

### 4. Destroy (Manual)

* Safely destroys all Terraform-managed infrastructure
* Used for cost control and cleanup

---

## Deployment

Once the pipeline completes:

* An AWS Load Balancer is automatically created
* The Flask application becomes accessible via the Load Balancer DNS name

Terraform outputs can be used to retrieve cluster and service details.

---

## Cleanup

To avoid unnecessary AWS costs:

* Trigger the **manual destroy stage** in GitLab CI
* This will remove the EKS cluster and all related infrastructure

---

## Highlights

This project demonstrates:

* Infrastructure as Code using Terraform
* Kubernetes application deployment with Helm
* CI/CD automation with GitLab
* Docker-based application packaging
* AWS EKS production workflows
* Safe infrastructure teardown practices

---

## Author

**Samuel Hammond**

Cloud / DevOps Engineer
