# Terraform AWS EC2 Hands-On Project

## Project Overview

This project demonstrates nine essential Terraform concepts through a practical AWS EC2 infrastructure example.

## Technologies

- Terraform
- AWS
- AWS CLI
- GitHub

## Terraform Concepts Covered

1. Input Variables
2. Output Values
3. Terraform Data Sources
4. Remote State Backends
5. State File Locking
6. Local Values (Locals)
7. Built-in Functions
8. Sensitive Data Handling
9. Infrastructure Drift Detection

## Architecture

Terraform → AWS Data Sources → AWS EC2

Terraform State → Local Backend (initial demonstration)

S3 Remote Backend and State Locking will be configured when an approved S3 bucket is available.

## Deployment Commands

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

## Cleanup

```bash
terraform destroy
```

## Security

Never upload AWS credentials, Terraform state files, or real secrets to GitHub.

## Author

Subbiramani R.
