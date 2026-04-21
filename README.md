# Terraform AWS Infrastructure

## Overview
Infrastructure as Code (IaC) project that automates the deployment 
of a production-grade AWS VPC using Terraform modules.

## Architecture
- VPC with CIDR 10.0.0.0/16
- 2 public subnets across 2 availability zones (us-east-2a, us-east-2b)
- Internet Gateway for public internet access
- Route tables with proper associations

## Project Structure
## How to Deploy
1. Install Terraform
2. Configure AWS credentials
3. Run terraform init
4. Run terraform plan
5. Run terraform apply

## Key Concepts Demonstrated
- Reusable Terraform modules
- Infrastructure as Code best practices
- AWS VPC networking
- Multi-AZ architecture for high availability
