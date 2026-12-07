# Day 94: Create VPC Using Terraform

## Question

The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the
AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in
incremental steps rather than as a single massive transition. To achieve this, they have segmented
large tasks into smaller, more manageable units. This granular approach enables the team to execute
the migration in gradual phases, ensuring smoother implementation and minimizing disruption to
ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can
systematically progress through each stage, allowing for better control, risk mitigation, and
optimization of resources throughout the migration process.

Create a VPC named `datacenter-vpc` in region `us-east-1` with any `IPv4` CIDR block through
terraform.

The Terraform working directory is `/home/bob/terraform`. Create the `main.tf` file (do not create
a different `.tf` file) to accomplish this task.

> `Note:` Right-click under the `EXPLORER` section in `VS Code` and select
> `Open in Integrated Terminal` to launch the terminal.

## Solution

Registry docs: [`aws_vpc`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc)

```bash
cd /home/bob/terraform
vi main.tf
```

```hcl
resource "aws_vpc" "st_vpc" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "datacenter-vpc"
  }
}
```

```bash
terraform init
# Terraform has been successfully initialized!

terraform validate
# Success! The configuration is valid.

terraform plan
# aws_vpc.st_vpc will be created
#   + cidr_block = "10.0.0.0/16"
#   + tags       = {
#       + "Name" = "datacenter-vpc"
#     }
#   + tags_all   = {
#       + "Name" = "datacenter-vpc"
#     }

terraform apply
# type yes at the prompt

terraform state list
# aws_vpc.st_vpc
```

## Why

| Piece | Why |
|:--|:--|
| `resource "aws_vpc" "st_vpc"` | `st_vpc` is only a local handle for referring to this resource elsewhere in the config. AWS never sees it, so it does not have to match the required name. |
| `tags = { Name = "datacenter-vpc" }` | A VPC has no name attribute. What the console shows as its name is the `Name` tag, and that is what the check reads. |
| `cidr_block = "10.0.0.0/16"` | Required argument on `aws_vpc`. The task leaves the range open, and a `/16` leaves room for the subnets that later days add. |
| `terraform init` | Downloads the AWS provider into `.terraform/` and pins it in `.terraform.lock.hcl`. Both `validate` and `plan` fail before this runs. |

## Notes

- No `provider` block here because the working directory already supplies the region and credentials. If `plan` fails asking for a region, add `provider "aws" { region = "us-east-1" }` to the same `main.tf`, since the task forbids a second `.tf` file.
- `validate` is offline and only checks that the config parses and its arguments make sense. `plan` is the first command that actually talks to AWS, so a bad credential or region shows up there, not in `validate`.
- `tags_all` in the plan output is not something you set. It is the resource's own tags merged with the provider's `default_tags`.
- `terraform apply -auto-approve` skips the confirmation prompt, which is what CI uses. Typing `yes` by hand is the safer habit while learning.
