# VM-to-Amazon EKS Migration — AWS Infrastructure with Terraform

A portfolio project that models the infrastructure and application building blocks for moving a containerized workload from a VM-based deployment model to Amazon Elastic Kubernetes Service (Amazon EKS).

The repository brings together Terraform-managed AWS infrastructure, a small HTTP application, a hardened Docker image, Kubernetes workload and networking manifests, IAM permissions, EKS managed add-ons, Amazon ECR, and AWS Load Balancer Controller configuration.

> **Project status:** Infrastructure and deployment configuration are documented in this repository. This README does not claim that the current configuration has been applied to a live AWS environment. Several deployment-specific values are intentionally left as placeholders and must be supplied before use.

## Architecture overview

The intended flow is:

1. Build the application container image from `app/Dockerfile`.
2. Publish the image to the Amazon ECR repository provisioned by Terraform.
3. Provision the AWS network and EKS resources using the Terraform configuration in `terraform/`.
4. Configure cluster access and install or configure the AWS Load Balancer Controller.
5. Apply the Kubernetes namespace, Deployment, Service, and Ingress manifests.
6. Route HTTP traffic through an internet-facing Application Load Balancer to the application Pods.

### High-level architecture

```text
                    Internet
                       |
             Application Load Balancer
              (AWS Load Balancer Controller)
                       |
                 Kubernetes Ingress
                       |
                 ClusterIP Service
                       |
              EKS Deployment (2 replicas)
                 |             |
               Pod           Pod
                 \\           /
                 Containerized
                 Python HTTP app
                       |
                 /health endpoint

   Terraform provisions/configures:
   VPC | Public & Private Subnets | Internet Gateway
   NAT Gateways | Route Tables | Security Groups
   EKS Cluster | Managed Node Group | IAM Roles
   EKS Add-ons | Pod Identity Associations | ECR
```

The Terraform network configuration creates two Availability Zone subnet sets from the configured VPC CIDR: public subnets for internet-facing load-balancer placement and private subnets for EKS worker nodes. It configures one NAT Gateway per Availability Zone.

## Repository structure

```text
.
├── app/
│   ├── app.py
│   └── Dockerfile
├── helm/
│   └── aws-load-balancer-controller-values.yaml
├── k8s/
│   ├── aws-load-balancer-controller-sa.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   ├── namespace.yaml
│   ├── service.yaml
│   └── rbac/
│       ├── role.yaml
│       └── rolebinding.yaml
└── terraform/
    ├── .terraform.lock.hcl
    ├── access.tf
    ├── addons.tf
    ├── ecr.tf
    ├── eks.tf
    ├── iam.tf
    ├── locals.tf
    ├── networking.tf
    ├── node_groups.tf
    ├── outputs.tf
    ├── providers.tf
    ├── security.tf
    ├── variables.tf
    ├── versions.tf
    └── policies/
        └── iam_policy.json
```

## Technology stack

- **AWS:** Amazon VPC, public/private subnets, Internet Gateway, NAT Gateway, route tables, security groups, IAM, Amazon EKS, managed node groups, EKS add-ons, Amazon ECR and AWS Load Balancer Controller.
- **Infrastructure as Code:** Terraform with the HashiCorp AWS provider.
- **Containers:** Docker and a Python 3.12 slim base image.
- **Orchestration:** Kubernetes Deployments, Services, Namespaces, Ingress, ServiceAccounts, RBAC and pod security contexts.
- **Traffic management:** Kubernetes Ingress with AWS Application Load Balancer integration.

## Application

The sample application is implemented in `app/app.py` using Python's built-in HTTP server.

- `GET /health` returns HTTP 200 and an application health response.
- Other GET paths return a basic welcome response.
- The application listens on port `5000`.

The Dockerfile uses `python:3.12-slim`, runs the process as a non-root user (UID/GID `10001`), enables unbuffered logs, and defines a Docker health check against `/health`.

## Kubernetes configuration

The Kubernetes manifests define:

- **Namespace:** `app`.
- **Deployment:** `vm-to-eks-app`, configured with two replicas and a placeholder image reference.
- **Container security:** non-root execution, RuntimeDefault seccomp profile, no privilege escalation, read-only root filesystem and dropped Linux capabilities.
- **Health checks:** HTTP readiness and liveness probes on `/health`.
- **Resources:** CPU and memory requests and limits.
- **Service:** ClusterIP service on port `80`, forwarding to container port `5000`.
- **Ingress:** internet-facing ALB configuration using IP targets and `/health` as the load-balancer health-check path.
- **Load balancer controller identity:** a `kube-system` ServiceAccount manifest and Helm values file are included.
- **Jenkins deployer RBAC:** a namespace-scoped Role and RoleBinding allow the `jenkins-deployers` group to manage selected application resources and inspect Pods, logs and events.

The manifests are configuration artifacts; they are not proof of a currently running cluster or workload.

## Terraform infrastructure

Terraform configuration is in `terraform/`.

| File | Responsibility |
|---|---|
| `versions.tf` | Terraform and AWS provider version constraints |
| `providers.tf` | AWS provider region and default tags |
| `variables.tf` | Region, project, network, EKS and node-group inputs |
| `locals.tf` | Availability Zone selection and subnet CIDR calculation |
| `networking.tf` | VPC, subnets, Internet Gateway, NAT Gateways and routing |
| `security.tf` | Additional EKS cluster security group |
| `iam.tf` | EKS, worker-node, VPC CNI, EBS CSI and load-balancer-controller IAM roles/policies |
| `eks.tf` | EKS cluster |
| `node_groups.tf` | EKS managed node group |
| `addons.tf` | EKS add-ons and Pod Identity associations |
| `ecr.tf` | ECR repository, image scanning, immutability and lifecycle policy |
| `access.tf` | Looks up the `jenkins-eks-deployer` IAM user and creates an EKS access entry that maps it to the `jenkins-deployers` Kubernetes group |
| `outputs.tf` | VPC, cluster, node-group, IAM and ECR outputs |
| `policies/iam_policy.json` | IAM policy document used by the load balancer controller policy |

### Current defaults and required inputs

The current variable defaults include:

| Variable | Current default |
|---|---|
| AWS region | `ap-south-1` |
| Project name | `vm-to-eks-migration` |
| Environment | `dev` |
| VPC CIDR | `10.30.0.0/16` |
| EKS cluster name | `vm-to-eks-dev` |
| EKS Kubernetes version | `1.37` |
| Worker instance type | `t3.medium` |
| Desired / minimum / maximum nodes | `2 / 2 / 3` |

`cluster_endpoint_public_access_cidrs` is a required input without a default. Set it to the trusted public IPv4 CIDR range(s) that should be allowed to reach the public Kubernetes API endpoint. Avoid unrestricted access.

The committed `.terraform.lock.hcl` records the selected provider dependency checksums. The AWS provider constraint in `versions.tf` is `~> 6.72`.

### Access prerequisites

The Terraform access configuration expects an IAM user named `jenkins-eks-deployer` to already exist in the target AWS account; it references that user through a Terraform data source rather than creating it. The EKS access entry maps the user to the Kubernetes group `jenkins-deployers`. The included RoleBinding associates that group with the namespace-scoped `jenkins-deployer` Role in namespace `app`.

Confirm that this principal exists and that your Terraform execution identity can read it and create the EKS access entry. Review the permissions and intended deployment identity before using this setup in a real environment.

## Configuration placeholders to replace

Before using the manifests or Helm values against a real environment, update these repository placeholders with values from the provisioned infrastructure:

1. `REPLACE_WITH_ECR_IMAGE_URI` in `k8s/deployment.yaml`: the full ECR image URI and tag to deploy.
2. `REPLACE_WITH_TERRAFORM_VPC_ID` in `helm/aws-load-balancer-controller-values.yaml`: the VPC ID output by Terraform.
3. Confirm `clusterName` and `region` in the Helm values match the actual cluster.
4. Set `cluster_endpoint_public_access_cidrs` through a local Terraform variable file or another secure input method.

The repository's `.gitignore` excludes Terraform state, plan files, variable files, local credentials, private keys and Python cache/virtual-environment files. Do not commit AWS credentials, private keys, state files or secret values.

## Prerequisites

For a deployment exercise, the operator will need:

- An AWS account and an IAM identity with permissions to provision the resources in the Terraform configuration.
- Terraform CLI meeting the version constraint in `terraform/versions.tf`.
- AWS CLI configured with the intended account and region.
- Docker.
- `kubectl`.
- Helm, for the AWS Load Balancer Controller Helm configuration.
- The pre-existing IAM user `jenkins-eks-deployer` expected by `terraform/access.tf`.
- Network access and appropriately scoped AWS credentials.

Check the AWS account, region, permissions and expected costs before provisioning.

## Suggested implementation sequence

This is a documented sequence for using the repository; it has not been executed as part of this README update.

1. Review the Terraform files, variable values, IAM permissions and network exposure.
2. Configure AWS credentials and provide the required endpoint CIDR input.
3. Confirm the expected Jenkins deployer IAM user exists.
4. Initialize and review the Terraform configuration.
5. Review the proposed plan and expected AWS charges before applying it.
6. Build and push the application image to the Terraform-created ECR repository.
7. Retrieve the Terraform outputs and update the Kubernetes image and Helm VPC placeholders.
8. Configure cluster access and install/configure the AWS Load Balancer Controller with the included service-account and Helm values.
9. Apply the namespace, Deployment, Service and Ingress manifests.
10. Verify Pod readiness, the `/health` endpoint, Service endpoints and ALB target health.
11. When finished, remove resources that are no longer required and verify that billable resources have been deleted.

Example local commands (review the configuration and costs before running any provisioning command):

```bash
cd terraform
terraform init
terraform fmt -check
terraform validate
terraform plan
```

These commands are examples only. No Terraform plan, apply, Kubernetes deployment, or live AWS validation was run while preparing this documentation.

## Cost and security considerations

This configuration is not a zero-cost architecture. In particular, NAT Gateways and their data processing, EKS cluster usage, EC2 worker nodes, EBS volumes, public IPv4 addresses and load balancers may incur charges. The Terraform currently defines one NAT Gateway per selected Availability Zone and an On-Demand managed node group. Review the current AWS pricing for the selected region and shut down or destroy resources when they are no longer needed.

Security considerations:

- Restrict the EKS public API endpoint CIDRs to trusted sources.
- Review IAM policies and trust relationships before deployment.
- Keep worker nodes in private subnets as configured.
- Use non-root containers and the Kubernetes security controls included in the Deployment.
- Keep credentials and environment-specific values outside version control.
- Review the custom load balancer controller IAM policy against the controller version being installed.

## Scope and validation note

This repository contains infrastructure definitions and deployment manifests. A README update does not validate that the configuration currently provisions successfully or that the application is running in AWS. No tests, Terraform apply, cluster creation, image push, or deployment were performed as part of this documentation work.

## Author

**Rakesh NM**  
GitHub: [rakeshnm27](https://github.com/rakeshnm27)

---

This project is intended as a practical portfolio demonstration of AWS infrastructure as code, containerization, Kubernetes deployment configuration, EKS networking and IAM integration, and the operational considerations involved in a VM-to-container-orchestration migration.
