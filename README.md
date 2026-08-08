# aws-terraform-vpc-module

Reusable Terraform module for provisioning a secure AWS VPC with public/private subnets, route tables, NAT gateways, and security groups.

## Overview

This module codifies a production-grade AWS networking foundation so teams can spin up consistent, secure VPCs across environments (dev/staging/prod) without hand-rolling networking each time. It follows AWS best practices for subnet segmentation and least-privilege security group design.

## Architecture

> Diagram placeholder: multi-AZ VPC with 2 public subnets (NAT + IGW egress), 2 private subnets (app/data tier), route tables per tier, and security groups scoped by tier.

## Inputs

| Name | Description | Type | Default |
|---|---|---|---|
| `vpc_cidr` | CIDR block for the VPC | string | `10.0.0.0/16` |
| `azs` | List of availability zones | list(string) | n/a |
| `public_subnet_cidrs` | CIDRs for public subnets | list(string) | n/a |
| `private_subnet_cidrs` | CIDRs for private subnets | list(string) | n/a |
| `enable_nat_gateway` | Whether to provision NAT gateways | bool | `true` |

## Outputs

| Name | Description |
|---|---|
| `vpc_id` | ID of the created VPC |
| `public_subnet_ids` | IDs of public subnets |
| `private_subnet_ids` | IDs of private subnets |
| `nat_gateway_ids` | IDs of provisioned NAT gateways |

## Usage

```hcl
module "vpc" {
  source                = "./aws-terraform-vpc-module"
  vpc_cidr              = "10.0.0.0/16"
  azs                   = ["us-east-1a", "us-east-1b"]
  public_subnet_cidrs   = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs  = ["10.0.101.0/24", "10.0.102.0/24"]
  enable_nat_gateway    = true
}
```

## Tech Stack

Terraform · AWS VPC · AWS IAM
