# MOSIP AWS Installation Guide

## Introduction

This comprehensive guide provides detailed instructions for deploying MOSIP (Modular Open Source Identity Platform) on Amazon Web Services (AWS) using the production-grade V3 deployment architecture. MOSIP is a comprehensive digital identity platform that enables governments and organizations to implement robust identity management systems.

The AWS deployment leverages Amazon Elastic Kubernetes Service (EKS) to provide a scalable, secure, and highly available infrastructure for MOSIP services. This guide covers the complete installation process from infrastructure setup to service deployment and configuration.

## Architecture Overview

The MOSIP AWS deployment consists of two primary Kubernetes clusters:

### Rancher Management Cluster
The Rancher cluster serves as the central management hub for all MOSIP clusters within your organization. It provides cluster administration capabilities, role-based access control (RBAC), and centralized monitoring. This cluster also hosts the Identity and Access Management (IAM) system using Keycloak, which handles authentication and authorization for all MOSIP services.

### MOSIP Application Cluster
The MOSIP cluster hosts all the core MOSIP modules and services. This includes identity registration, authentication, credential issuance, and various supporting services. The cluster is designed to handle high-volume transactions and can be scaled horizontally based on demand.

Both clusters utilize AWS Network Load Balancers (Layer 4) for traffic distribution, with TLS termination happening at the load balancer level. Internal communication between services is secured using Istio service mesh, which provides advanced traffic management, security policies, and observability features.

## Prerequisites and Planning

### AWS Account Requirements

Before beginning the installation, ensure you have an AWS account with appropriate permissions to create and manage the following resources:

- Amazon EKS clusters and node groups
- EC2 instances for worker nodes and bastion hosts
- Virtual Private Cloud (VPC) and associated networking components
- Elastic Load Balancers (Network Load Balancers)
- Route 53 DNS records
- AWS Certificate Manager (ACM) certificates
- IAM roles and policies
- Amazon EBS volumes for persistent storage

Your AWS credentials should be configured in any of the supported methods (Using Access key and Secret Access key or STS Credentials). The user or role should have permissions equivalent to an administrator or should have specific permissions for EKS, EC2, VPC, Route 53, and Certificate Manager services.

### Infrastructure Requirements

#### Rancher Cluster Specifications

The Rancher management cluster requires the following AWS resources:

**EKS Worker Nodes**: Two t3.large instances (2 vCPUs, 8GB RAM each) with 32GB GP3 EBS storage. These instances will run the Rancher management interface, Keycloak IAM services, and cluster monitoring components. The t3.large instance type provides a good balance of compute, memory, and network performance for management workloads.

**Wireguard Bastion Host**: One t2.medium instance (2 vCPUs, 4GB RAM) with 8GB storage. This instance serves as a secure entry point into your private network infrastructure. Wireguard provides a modern VPN solution that creates an encrypted tunnel for accessing internal services securely from external networks.

#### MOSIP Cluster Specifications

The MOSIP application cluster requires more substantial resources to handle the processing demands of identity management operations:

**EKS Worker Nodes**: Four t3a.2xlarge instances (8 vCPUs, 32GB RAM each) with 64GB GP3 EBS storage. These instances will run all MOSIP services including registration processors, authentication services, credential services, and supporting infrastructure components like databases and message queues.

The t3a.2xlarge instance type is chosen for its excellent price-performance ratio and sufficient resources to handle MOSIP's computational requirements. The instances use GP3 storage for better IOPS performance compared to GP2.

### Network Architecture

All infrastructure components should be deployed within the same VPC to ensure optimal network performance and security. The VPC should be configured with both public and private subnets across multiple Availability Zones for high availability.

Private subnets host the EKS worker nodes and internal services, while public subnets contain NAT gateways and load balancers. The Wireguard bastion host bridges external access to internal resources through a secure VPN tunnel.

### Certificate Management

SSL/TLS certificates are crucial for securing all communications. You will need wildcard certificates for your domain hierarchy. For example, if your organization domain is `mosipgov.io`, you'll need certificates for `*.mosipgov.io` and potentially `*.sandbox.mosipgov.io` for different environments.

AWS Certificate Manager (ACM) can provision and manage these certificates automatically, including automatic renewal. Certificates should be requested in the same region where your EKS clusters will be deployed.

## Software Prerequisites

### Command Line Tools Installation

Several command-line tools are required for managing the AWS infrastructure and Kubernetes clusters:

**eksctl**: The official CLI tool for Amazon EKS. Install the latest version following the AWS documentation. This tool simplifies the creation and management of EKS clusters through declarative configuration files.

**kubectl**: The Kubernetes command-line tool for interacting with cluster APIs. Install a version compatible with your target Kubernetes version (1.19 as specified in the configuration).

**helm**: The Kubernetes package manager used for installing and managing applications. Version 3.x is required for compatibility with the MOSIP Helm charts.

**istioctl**: The command-line tool for Istio service mesh management. Version 1.15.0 is specifically required for compatibility with the MOSIP deployment.

**aws-iam-authenticator**: Required for EKS cluster authentication. This tool integrates AWS IAM with Kubernetes RBAC.

### Helm Repository Configuration

After installing Helm, add the required repositories that contain the charts needed for MOSIP deployment:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add mosip https://mosip.github.io/mosip-helm
helm repo update
```

The Bitnami repository provides high-quality Helm charts for common infrastructure components like databases and message queues. The MOSIP repository contains the official charts for all MOSIP services.

## Phase 1: Infrastructure Setup

### Step 1: Prepare AWS Environment

Begin by setting up your AWS environment and ensuring all prerequisites are met. Create or identify the VPC where your clusters will be deployed. If using an existing VPC, ensure it has sufficient IP address space and proper subnet configuration across multiple Availability Zones.

Generate an EC2 key pair that will be used for SSH access to the EKS worker nodes. Store the private key securely in your `~/.ssh/` directory with appropriate permissions (chmod 400).

### Step 2: Deploy Rancher Management Cluster

Navigate to the Rancher AWS configuration directory and prepare the cluster configuration:

```bash
cd k8s-infra/rancher/aws
cp rancher.cluster.config.sample rancher.cluster.config
```

Review and customize the `rancher.cluster.config` file according to your environment. Key parameters to verify include:

- **Cluster name**: Choose a descriptive name for your Rancher cluster
- **AWS region**: Ensure this matches your target deployment region
- **Kubernetes version**: Version 1.19 is specified for compatibility
- **Node group configuration**: Verify instance types and capacity settings
- **VPC and subnet IDs**: Update with your actual VPC and subnet identifiers
- **SSH key name**: Specify the EC2 key pair name for node access

Create the Rancher cluster using eksctl:

```bash
eksctl create cluster -f rancher.cluster.config
```

This process typically takes 20-30 minutes as AWS provisions the EKS control plane, creates the managed node group, and configures networking. Monitor the progress through the eksctl output and AWS console.

After successful cluster creation, backup your kubectl configuration:

```bash
cp ~/.kube/config ~/.kube/rancher_config
chmod 400 ~/.kube/rancher_config
```

### Step 3: Configure Rancher Cluster Networking

Install the Nginx ingress controller to handle incoming traffic to the Rancher cluster:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --version 3.12.0 \
  --create-namespace \
  -f nginx.values.yaml
```

The nginx.values.yaml file configures the ingress controller to create an internal Network Load Balancer with proxy protocol support. This ensures that client IP addresses are preserved through the load balancing process.

### Step 4: Configure Network Load Balancer

After the ingress controller is deployed, AWS automatically creates a Network Load Balancer. Access the AWS console to configure the load balancer for production use:

1. **Locate the Load Balancer**: Find the newly created NLB in the EC2 Load Balancers section
2. **Configure TLS Listener**: Edit the listener configuration to change TCP:443 to TLS:443
3. **Attach SSL Certificate**: Associate your wildcard SSL certificate from ACM
4. **Configure Target Groups**: Ensure the TLS:443 listener forwards to the HTTP:80 target group
5. **Enable Proxy Protocol**: Enable Proxy Protocol v2 in the target group settings
6. **Update Health Checks**: Configure appropriate health check settings
7. **Remove HTTP Listener**: Delete the HTTP:80 listener to enforce HTTPS-only access

### Step 5: Deploy MOSIP Application Cluster

Navigate to the MOSIP AWS configuration directory and prepare the cluster configuration:

```bash
cd k8s-infra/mosip/aws
cp cluster.config.sample mosip.cluster.config
```

Customize the MOSIP cluster configuration with your specific requirements. The default configuration provides four t3a.2xlarge instances, which should be sufficient for a sandbox or moderate production environment. For high-volume production deployments, consider scaling up the instance types or increasing the node count.

Create the MOSIP cluster:

```bash
eksctl create cluster -f mosip.cluster.config
```

Similar to the Rancher cluster, this process takes 20-30 minutes. The MOSIP cluster requires more resources, so provisioning may take slightly longer.

Backup the kubectl configuration for the MOSIP cluster:

```bash
cp ~/.kube/config ~/.kube/mosip_config
chmod 400 ~/.kube/mosip_config
```

### Step 6: Configure MOSIP Cluster Storage

Configure persistent storage for the MOSIP cluster by creating a retained storage class:

```bash
kubectl apply -f sc.yaml
```

This creates a `gp2-retain` storage class that preserves data even if pods are deleted. This is crucial for maintaining database integrity and other persistent data in production environments.


### Step 7: Install Istio Service Mesh

Istio provides advanced traffic management, security, and observability features for the MOSIP services. Install Istio and configure the ingress gateways:

```bash
cd istio
./install.sh
```

This script installs Istio with two ingress gateways: one for public-facing services and another for internal services. The configuration creates separate Network Load Balancers for each gateway, allowing fine-grained control over service exposure.

After installation, configure the load balancers following the same process as the Rancher cluster, ensuring TLS termination and proper target group configuration.

## Phase 2: DNS and Certificate Configuration

### Step 1: Configure DNS Records

Create DNS records for all required MOSIP services using AWS Route 53 or your preferred DNS provider. The records should initially point to the internal load balancer addresses to ensure services are accessible through the Wireguard VPN.

Key DNS records include:
- `rancher.mosipgov.io` - Rancher management interface
- `iam.mosipgov.io` - Keycloak identity management
- `api.mosipgov.io` - MOSIP API gateway
- `prereg.mosipgov.io` - Pre-registration services
- `admin.mosipgov.io` - Administrative interface
- Additional service-specific subdomains as required

### Step 2: Configure Global Settings

Navigate to the MOSIP configuration directory and set up the global configuration map:

```bash
cd k8s-infra/mosip
cp global_configmap.yaml.sample global_configmap.yaml
```

Edit the `global_configmap.yaml` file to include your specific domain names and configuration parameters. This configuration map is used by all MOSIP services to understand the deployment topology and service endpoints.

Apply the global configuration:

```bash
kubectl apply -f global_configmap.yaml
```

## Phase 3: Deploy External Dependencies

The deployment follows this dependency hierarchy:

```
External Services (Foundation Layer)
├── PostgreSQL Database
├── Keycloak IAM
├── SoftHSM
├── MinIO Object Storage
├── ClamAV Antivirus
├── ActiveMQ Message Broker
├── Apache Kafka
├── Message Gateway
├── Docker Secrets
└── Configuration Secrets

```

### Step 1: PostgreSQL Database

PostgreSQL serves as the primary database for all MOSIP services, storing identity data, configuration, and system metadata.

**Navigate to PostgreSQL directory:**
```bash
cd mosip-infra/deployment/v3/external/postgres
```

**Review configuration:**
```bash
# Check the values.yaml for database configuration
cat values.yaml

# Review initialization parameters
cat init_values.yaml
```

**Deploy PostgreSQL:**
```bash
./install.sh
```

**Initialize databases:**
```bash
# This creates all required databases, users, and schemas
./init_db.sh
```

**Verify deployment:**
```bash
kubectl get pods -n postgres
kubectl get svc -n postgres
```

**Test connectivity:**
```bash
# Get the postgres password from Kubernetes secret
kubectl get secret postgres-postgresql -n postgres -o jsonpath="{.data.postgres-password}" | base64 --decode

# Test connection (replace <hostname> with your postgres hostname)
docker run -it --rm postgres psql -h <hostname> -U postgres -p 5432
```

### Step 2: Keycloak Identity and Access Management

Keycloak provides authentication and authorization services for all MOSIP modules.

**Navigate to IAM directory:**
```bash
cd ../iam
```

**Review configuration:**
```bash
# Check Keycloak configuration
cat values.yaml

# Review initialization values
cat import-init-values.yaml
```

**Deploy Keycloak:**
```bash
./install.sh
```

**Initialize Keycloak:**
```bash
# This sets up realms, clients, and initial configuration
./keycloak_init.sh
```

**Verify deployment:**
```bash
kubectl get pods -n keycloak
kubectl get svc -n keycloak
```

**Access Keycloak admin console:**
- URL: `https://iam.mosipgov.io/auth/admin`
- Default credentials are in the Kubernetes secret

### Step 3: SoftHSM (Hardware Security Module)

SoftHSM provides cryptographic key storage and operations for MOSIP services.

**Navigate to HSM directory:**
```bash
cd ../hsm/softhsm
```

**Deploy SoftHSM:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n softhsm
```

### Step 4: MinIO Object Storage

MinIO provides S3-compatible object storage for documents, images, and binary data.

**Navigate to object storage directory:**
```bash
cd ../../object-store/minio
```

**Deploy MinIO:**
```bash
./install.sh
```

**Configure credentials:**
```bash
cd ..
./cred.sh
```

**Verify deployment:**
```bash
kubectl get pods -n minio
kubectl get svc -n minio
```

### Step 5: ClamAV Antivirus

ClamAV provides virus scanning capabilities for uploaded files.

**Navigate to antivirus directory:**
```bash
cd ../antivirus/clamav
```

**Deploy ClamAV:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n clamav
```

### Step 6: ActiveMQ Message Broker

ActiveMQ handles asynchronous messaging between MOSIP services.

**Navigate to ActiveMQ directory:**
```bash
cd ../../activemq
```

**Review configuration:**
```bash
cat values.yaml
```

**Deploy ActiveMQ:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n activemq
kubectl get svc -n activemq
```

### Step 7: Apache Kafka

Kafka provides high-throughput message streaming for audit logs and events.

**Navigate to Kafka directory:**
```bash
cd ../kafka
```

**Review configuration:**
```bash
cat values.yaml
```

**Deploy Kafka:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n kafka
kubectl get svc -n kafka
```

### Step 8: Message Gateway

Message gateway handles SMS and email notifications.

**Navigate to message gateway directory:**
```bash
cd ../msg-gateway
```

**Deploy message gateway:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n msg-gateway
```

### Step 9: Docker Secrets

Docker secrets manage private registry credentials.

**Navigate to docker secrets directory:**
```bash
cd ../docker-secrets
```

**Deploy docker secrets:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get secrets -n default | grep regcred
```

### Step 10: Captcha Service

Captcha service provides human verification capabilities.

**Navigate to captcha directory:**
```bash
cd ../captcha
```

**Deploy captcha:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n captcha
```

### Step 11: Landing Page

Landing page provides a central access point to all MOSIP services.

**Navigate to landing page directory:**
```bash
cd ../landing-page
```

**Deploy landing page:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n landing-page
```

## Phase 4: MOSIP Core Services Deployment

### Step 1: Configuration Secrets

Configuration secrets store sensitive configuration data for MOSIP services.

**Navigate to configuration secrets directory:**
```bash
cd ../../mosip/conf-secrets
```

**Deploy configuration secrets:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get secrets -n conf-secrets
```

### Step 2: Configuration Server

The configuration server provides centralized configuration management for all MOSIP services.

**Navigate to config server directory:**
```bash
cd ../config-server
```

**Review configuration:**
```bash
# Check Git repository settings
cat values.yaml
```

**Deploy configuration server:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n config-server
kubectl get svc -n config-server
```

**Test configuration server:**
```bash
# Check if config server is serving configurations
curl -k https://config-server.mosipgov.io/config/application/default
```

### Step 3: Artifactory

Artifactory manages artifacts and dependencies for MOSIP services.

**Navigate to artifactory directory:**
```bash
cd ../artifactory
```

**Deploy artifactory:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n artifactory
kubectl get svc -n artifactory
```

### Step 4: Key Manager

Key Manager handles cryptographic operations and key lifecycle management.

**Navigate to key manager directory:**
```bash
cd ../keymanager
```

**Deploy key manager:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n keymanager
kubectl get svc -n keymanager
```

**Check key manager health:**
```bash
kubectl logs -f deployment/keymanager -n keymanager
```

### Step 5: WebSub

WebSub implements the WebSub protocol for event notifications between services.

**Navigate to WebSub directory:**
```bash
cd ../websub
```

**Deploy WebSub:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n websub
kubectl get svc -n websub
```

### Step 6: Mock SMTP

Mock SMTP provides email services for testing and development environments.

**Navigate to mock SMTP directory:**
```bash
cd ../mock-smtp
```

**Deploy mock SMTP:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n mock-smtp
kubectl get svc -n mock-smtp
```

### Step 7: Kernel Services

Kernel services provide core utilities and common functionality for other MOSIP modules.

**Navigate to kernel directory:**
```bash
cd ../kernel
```

**Review configuration:**
```bash
# Check kernel service configuration
cat ../kernel-values.yaml
```

**Deploy kernel services:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n kernel
kubectl get svc -n kernel
```

**Check kernel services health:**
```bash
# Check individual service logs
kubectl logs -f deployment/kernel-auditmanager-service -n kernel
kubectl logs -f deployment/kernel-authmanager-service -n kernel
```

### Step 8: Master Data Loader

Master data loader initializes reference data and system parameters.

**Navigate to master data loader directory:**
```bash
cd ../masterdata-loader
```

**Deploy master data loader:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n masterdata-loader
kubectl get jobs -n masterdata-loader
```

**Check job completion:**
```bash
kubectl logs job/masterdata-loader -n masterdata-loader
```

### Step 9: BioSDK

BioSDK provides biometric processing capabilities for fingerprint, iris, and face recognition.

**Navigate to BioSDK directory:**
```bash
cd ../biosdk
```

**Deploy BioSDK:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n biosdk
kubectl get svc -n biosdk
```

### Step 10: Packet Manager

Packet Manager handles identity data packets throughout their lifecycle.

**Navigate to packet manager directory:**
```bash
cd ../packetmanager
```

**Deploy packet manager:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n packetmanager
kubectl get svc -n packetmanager
```

### Step 11: Data Share

Data Share manages secure sharing of identity data between authorized parties.

**Navigate to data share directory:**
```bash
cd ../datashare
```

**Deploy data share:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n datashare
kubectl get svc -n datashare
```

### Step 12: Pre-Registration Services

Pre-Registration provides online appointment booking and document upload capabilities.

**Navigate to pre-registration directory:**
```bash
cd ../prereg
```

**Review configuration:**
```bash
# Check pre-registration configuration
cat ../prereg-values.yaml
```

**Deploy pre-registration services:**
```bash
./install.sh
```

**Verify deployment:**
```bash
kubectl get pods -n prereg
kubectl get svc -n prereg
kubectl get ingress -n prereg
```

**Test pre-registration UI:**
```bash
# Access the pre-registration UI
# URL: https://prereg.mosipgov.io/pre-registration-ui/
```

## Verification and Testing

### Health Check Commands

**Check all pods status:**
```bash
kubectl get pods --all-namespaces | grep -E "(postgres|keycloak|softhsm|minio|clamav|activemq|kafka|config-server|keymanager|kernel|prereg)"
```

**Check services:**
```bash
kubectl get svc --all-namespaces | grep -E "(postgres|keycloak|softhsm|minio|clamav|activemq|kafka|config-server|keymanager|kernel|prereg)"
```

**Check ingress resources:**
```bash
kubectl get ingress --all-namespaces
```

### Service Health Endpoints

Most MOSIP services provide health check endpoints:

```bash
# Config Server
curl -k https://config-server.mosipgov.io/actuator/health

# Key Manager
curl -k https://keymanager.mosipgov.io/v1/keymanager/actuator/health

# Kernel Services
curl -k https://kernel.mosipgov.io/v1/auditmanager/actuator/health

# Pre-Registration
curl -k https://prereg.mosipgov.io/preregistration/v1/applications/actuator/health
```

### Log Monitoring

**Monitor service logs:**
```bash
# Config Server logs
kubectl logs -f deployment/config-server -n config-server

# Key Manager logs
kubectl logs -f deployment/keymanager -n keymanager

# Pre-Registration logs
kubectl logs -f deployment/prereg-application-service -n prereg
kubectl logs -f deployment/prereg-booking-service -n prereg
```

## Troubleshooting Common Issues

### Database Connection Issues

**Check PostgreSQL connectivity:**
```bash
kubectl exec -it postgres-postgresql-0 -n postgres -- psql -U postgres -c "\l"
```

**Verify database initialization:**
```bash
kubectl logs job/postgres-init -n postgres
```

### Configuration Server Issues

**Check Git repository access:**
```bash
kubectl logs deployment/config-server -n config-server | grep -i git
```

**Verify configuration loading:**
```bash
kubectl exec -it deployment/config-server -n config-server -- curl localhost:8080/config/application/default
```

### Service Discovery Issues

**Check Kubernetes DNS:**
```bash
kubectl exec -it deployment/config-server -n config-server -- nslookup postgres-postgresql.postgres.svc.cluster.local
```

### Resource Constraints

**Check resource usage:**
```bash
kubectl top pods --all-namespaces
kubectl top nodes
```

**Check pod events:**
```bash
kubectl describe pod <pod-name> -n <namespace>
```
