# AWS Infrastructure as Code with Terraform

Complete AWS infrastructure automation using Terraform - VPC, EC2, S3 deployed locally with LocalStack.

## Architecture

- VPC: 10.0.0.0/16 with public subnet
- Internet Gateway for external access
- Security Group (HTTP:80, SSH:22)
- EC2 t2.micro with Nginx web server
- S3 Bucket for backups

## Quick Start

```bash
# Start LocalStack
docker run -d --name localstack -p 4566:4566 localstack/localstack

# Deploy
terraform init
terraform apply -auto-approve
```

## Resources Created

| Resource | Purpose |
|----------|---------|
| VPC | Isolated network (10.0.0.0/16) |
| Public Subnet | Hosts public-facing resources |
| Internet Gateway | Internet access for VPC |
| Route Table | Network routing rules |
| Security Group | Firewall (HTTP/SSH) |
| EC2 t2.micro | Web server with Nginx |
| S3 Bucket | Backup storage |

## Outputs

- instance_public_ip: EC2 public IP address
- vpc_id: VPC identifier
- s3_bucket_name: S3 bucket name

## Commands

```bash
terraform init      # Initialize providers
terraform plan      # Preview changes
terraform apply     # Create infrastructure
terraform destroy   # Clean up resources
```

## Tech Stack

- Terraform: Infrastructure as Code
- AWS Provider: EC2, VPC, S3, Security Groups
- LocalStack: Local AWS cloud simulation
- Nginx: Web server on EC2
