# Terraform AWS EC2 Provisioning

## What is this project?
Infrastructure as Code (IaC) using Terraform to provision AWS EC2 instances 
automatically — no manual clicking in AWS console.

## Why Terraform?
- Reproducible infrastructure — same result every time
- Version controlled — track changes in Git
- Scalable — change one number to create 10 servers instead of 1
- Destroyable — tear down everything with one command

## Commands
```bash
terraform init    # Setup Terraform
terraform plan    # Preview what will be created
terraform apply   # Create infrastructure
terraform destroy # Destroy everything
```

## What it creates
- Ubuntu EC2 instance (t3.micro) in eu-north-1
- Tagged as "Terraform-DevOps-Server"

## Tech Stack
- Terraform
- AWS EC2
- HCL (HashiCorp Configuration Language)
