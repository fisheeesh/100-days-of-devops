# Day 98: Launch EC2 in Private VPC Subnet Using Terraform

## Question

The Nautilus DevOps team is expanding their AWS infrastructure and requires the setup of a private
Virtual Private Cloud (VPC) along with a subnet. This VPC and subnet configuration will ensure that
resources deployed within them remain isolated from external networks and can only communicate
within the VPC. Additionally, the team needs to provision an EC2 instance under the newly created
private VPC. This instance should be accessible only from within the VPC, allowing for secure
communication and resource management within the AWS environment.

1. Create a VPC named `devops-priv-vpc` with the CIDR block `10.0.0.0/16`.
2. Create a subnet named `devops-priv-subnet` inside the VPC with the CIDR block `10.0.1.0/24` and
   `auto-assign` IP option must not be `enabled`.
3. Create an EC2 instance named `devops-priv-ec2` inside the subnet and instance type must be
   `t2.micro`.
4. Ensure the security group of the EC2 instance allows access only from within the VPC's CIDR
   block.
5. Create the `main.tf` file (do not create a separate `.tf` file) to provision the VPC, subnet and
   EC2 instance.
6. Use `variables.tf` file with the following variable names:
   - `KKE_VPC_CIDR` for the VPC CIDR block.
   - `KKE_SUBNET_CIDR` for the subnet CIDR block.
7. Use the `outputs.tf` file with the following variable names:
   - `KKE_vpc_name` for the name of the VPC.
   - `KKE_subnet_name` for the name of the subnet.
   - `KKE_ec2_private` for the name of the EC2 instance.

**Notes:**

1. The Terraform working directory is `/home/bob/terraform`.
2. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal`
   to launch the terminal.
3. Before submitting the task, ensure that `terraform plan` returns
   `No changes. Your infrastructure matches the configuration.`

## Solution

Registry docs:
[`aws_vpc`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc),
[`aws_subnet`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet),
[`aws_security_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group),
[`aws_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)

```bash
cd /home/bob/terraform
vi variables.tf
```

```hcl
variable "KKE_VPC_CIDR" {
  type        = string
  description = "VPC CIDR"
  default     = "10.0.0.0/16"
}

variable "KKE_SUBNET_CIDR" {
  type        = string
  description = "Subnet CIDR"
  default     = "10.0.1.0/24"
}
```

```bash
vi main.tf
```

```hcl
resource "aws_vpc" "devops_priv_vpc" {
  cidr_block = var.KKE_VPC_CIDR

  tags = {
    Name = "devops-priv-vpc"
  }
}

resource "aws_subnet" "devops_priv_subnet" {
  vpc_id                  = aws_vpc.devops_priv_vpc.id
  cidr_block              = var.KKE_SUBNET_CIDR
  map_public_ip_on_launch = false

  tags = {
    Name = "devops-priv-subnet"
  }
}

resource "aws_security_group" "devops_priv_sg" {
  name        = "devops-priv-sg"
  description = "Allow inbound traffic from within the VPC and all outbound traffic"
  vpc_id      = aws_vpc.devops_priv_vpc.id

  ingress {
    description = "Allow all traffic within VPC"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.KKE_VPC_CIDR]
  }

  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "devops-priv-sg"
  }
}

resource "aws_instance" "devops_priv_ec2" {
  ami                    = "ami-0c101f26f147fa7fd"
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.devops_priv_subnet.id
  vpc_security_group_ids = [aws_security_group.devops_priv_sg.id]

  tags = {
    Name = "devops-priv-ec2"
  }
}
```

```bash
vi outputs.tf
```

```hcl
output "KKE_vpc_name" {
  value = aws_vpc.devops_priv_vpc.tags["Name"]
}

output "KKE_subnet_name" {
  value = aws_subnet.devops_priv_subnet.tags["Name"]
}

output "KKE_ec2_private" {
  value = aws_instance.devops_priv_ec2.tags["Name"]
}
```

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
# Outputs:
# KKE_ec2_private = "devops-priv-ec2"
# KKE_subnet_name = "devops-priv-subnet"
# KKE_vpc_name    = "devops-priv-vpc"

terraform plan
# No changes. Your infrastructure matches the configuration.
```

## Why

| Piece | Why |
|:--|:--|
| `default` on both variables | Keeps `plan` and `apply` unattended. A variable with no default makes Terraform stop and prompt for a value, which hangs an automated run. |
| `map_public_ip_on_launch = false` | This is the auto-assign public IP switch the task names. It is already the default, written out so the requirement is visible in the config instead of implied. |
| `cidr_blocks = [var.KKE_VPC_CIDR]` on ingress | Reuses the VPC's own range, so the rule follows the variable if the CIDR ever changes. Typing `10.0.0.0/16` a second time is how the two quietly drift apart. |
| `aws_vpc.devops_priv_vpc.tags["Name"]` | None of these resources has a `name` attribute. The name lives in the tag map, so the output reads it back by key. |

## Notes

- The file must be `variables.tf`, not `variable.tf`. Terraform loads every `.tf` in the directory regardless of name, so a misnamed file still applies cleanly, which is exactly why this slips through until the check looks for the filename itself.
- The security group description was `Allow TLS inbound traffic within VPC`, carried over from the registry example, while the rule actually allows every protocol. Reworded here, since a description that contradicts its rule is worse than none.
- `map_public_ip_on_launch = false` only stops a public IP being attached. What makes this subnet genuinely private is the absence of an internet gateway and a route to it, so the instance has no path out at all.
- Note 3 in the task is about drift, not syntax. Run `terraform plan` once more after `apply` and read the final line. `terraform output` reprints the three values at any time without touching infrastructure.
