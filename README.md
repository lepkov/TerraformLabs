# TerraformLabs

Step-by-step Terraform labs for AWS: from the first provider block to a custom VPC and an EC2 instance you can SSH into. Each lab is a self-contained folder with its own `main.tf` / `variables.tf` / `outputs.tf` and README — run them in order, destroy what you created when you are done.

> These labs provision real AWS resources and can incur cost. Check the linked AWS pricing, use a non-production account, and run `terraform destroy` when finished.

## Labs

| # | Lab | What it teaches |
|---|---|---|
| 0 | [0-Guide](0-Guide/README.md) | Terraform AWS getting started: provider configuration, first resources, variables and outputs |
| 1 | [1-Network](1-Network/README.md) | Custom VPC with public subnets, Internet Gateway, route tables and custom CIDR blocks |
| 2 | [2-EC2_SSH](2-EC2_SSH/README.md) | EC2 instance with SSH key pair (`TF_VAR_ssh_key`), security group and remote access |

## Prerequisites

- Terraform CLI (`>= 1.5` recommended)
- AWS credentials configured locally (`aws configure` or environment variables) with permissions to create VPC/EC2 resources
- `ssh-keygen` for lab 2

## How to run a lab

```bash
cd 1-Network
terraform init
terraform plan
terraform apply
# ...experiment...
terraform destroy
```

Each folder lists its own variables in `variables.tf` and example values where applicable. Never commit real keys, account IDs you do not want public, or `terraform.tfvars` with secrets — `.gitignore` already excludes state and local files.

## Repository layout

```text
TerraformLabs/
├── 0-Guide/       # Provider setup and first AWS resources
├── 1-Network/     # VPC, subnets, Internet Gateway, routing
└── 2-EC2_SSH/     # EC2 instance + SSH access
```

## License

MIT — see [LICENSE](LICENSE).
