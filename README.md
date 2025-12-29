# Residential Hall Management System

This repository contains a **monorepo-based Residential Hall Management System** designed for managing operations in a university residence hall.

The project is built using **Turborepo** to efficiently manage multiple microservices and shared packages within a single repository. It follows modern **DevOps and cloud-native practices**, focusing on automation, scalability, and infrastructure as code.

## Key Concepts

- **Monorepo architecture** powered by Turborepo
- **Microservices-based system** for modular development
- **Docker & Docker Compose** for containerization and local orchestration
- **CI/CD pipeline** to build and push images to Docker Hub
- **Infrastructure as Code (IaC)** using Terraform
- **AWS EC2 deployment** for running containerized services

## Deployment Workflow (High-Level)

1. Microservices are developed and managed inside the monorepo.
2. Each service is containerized using Docker.
3. CI/CD pipelines build and push images to Docker Hub.
4. Terraform provisions the required AWS infrastructure.
5. Docker Compose is used to deploy and manage services on EC2 instances.

## Project Status

This project is under active development.  
The architecture, tooling, and documentation will evolve as new features and services are added.

---

> This project is part of an academic initiative and is also intended to serve as a professional portfolio project.
