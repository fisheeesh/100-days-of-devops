# Day 95: Create Security Group Using Terraform

## Question

The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the
AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in
incremental steps rather than as a single massive transition. To achieve this, they have segmented
large tasks into smaller, more manageable units. This granular approach enables the team to execute
the migration in gradual phases, ensuring smoother implementation and minimizing disruption to
ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can
systematically progress through each stage, allowing for better control, risk mitigation, and
optimization of resources throughout the migration process.

Use **Terraform** to create a security group under the default VPC with the following requirements:

1. The name of the security group must be `nautilus-sg`.
2. The description must be `Security group for Nautilus App Servers`.
3. Add an **inbound rule** of type `HTTP`, with a port range of `80`, and source CIDR range
   `0.0.0.0/0`.
4. Add another **inbound rule** of type `SSH`, with a port range of `22`, and source CIDR range
   `0.0.0.0/0`.

Ensure that the security group is created in the **us-east-1** region using Terraform. The Terraform
working directory is `/home/bob/terraform`. Create the `main.tf` file (do not create a different
`.tf` file) to accomplish this task.

> `Note:` Right-click under the `EXPLORER` section in `VS Code` and select
> `Open in Integrated Terminal` to launch the terminal.

## Solution

Registry docs: [`aws_security_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group), [`aws_vpc` data source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/vpc)

```bash
cd /home/bob/terraform
vi main.tf
```

```hcl
data "aws_vpc" "default" {
  default = true
}

resource "aws_security_group" "nautilus_sg" {
  name        = "nautilus-sg"
  description = "Security group for Nautilus App Servers"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "Allow HTTP traffic"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Allow SSH traffic"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "nautilus-sg"
  }
}
```

```bash
terraform init
terraform fmt
terraform validate
terraform plan
# + vpc_id = "vpc-f7d54495dfb8d28a3"
# + description = "Allow HTTP traffic"
# + description = "Allow SSH traffic"

terraform apply
# type yes at the prompt

terraform state show aws_security_group.nautilus_sg | grep -E 'name|description'
```

## Why

| Piece | Why |
|:--|:--|
| `name` and `description` as arguments | A security group has both as real arguments, unlike a VPC. The `Name` tag is not what gets checked here, so the strings have to match the task exactly. |
| `data "aws_vpc" "default"` with `default = true` | Looks the account's existing default VPC up at plan time instead of pasting an id that differs in every lab. `data` reads, it never creates. |
| The `egress` block | `aws_security_group` owns its full rule set. Leave `egress` out and Terraform **deletes** the allow-all outbound rule AWS attaches by default, which breaks outgoing traffic. |
| `protocol = "-1"` with ports `0` | `-1` means every protocol, and port numbers are ignored once it is set. This reproduces the default outbound rule. |

## Notes

- The description has to match character for character. Your draft had `Security group for Nautilus App Servers.` with a trailing period, which an exact string check rejects. Dropped it here.
- `vpc_id` is optional on `aws_security_group` and defaults to the region's default VPC, so this task works without it. The data source is still worth writing, since it states the intent instead of relying on a default.
- Inline `ingress`/`egress` blocks and the separate `aws_vpc_security_group_ingress_rule` resources cannot be mixed on one group. They fight each other every apply. Pick one style, and inline is fine at this size.
- `description` inside a rule is per-rule and unrelated to the group description. Changing one later forces that rule to be replaced, not updated in place.
