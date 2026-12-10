# Day 99: Attach IAM Policy for DynamoDB Access Using Terraform

## Question

The DevOps team has been tasked with creating a secure DynamoDB table and enforcing fine-grained
access control using IAM. This setup will allow secure and restricted access to the table from
trusted AWS services only.

As a member of the Nautilus DevOps Team, your task is to perform the following using Terraform:

1. **Create a DynamoDB Table:** Create a table named `xfusion-table` with minimal configuration.
2. **Create an IAM Role:** Create an IAM role named `xfusion-role` that will be allowed to access
   the table.
3. **Create an IAM Policy:** Create a policy named `xfusion-readonly-policy` that should grant
   read-only access (GetItem, Scan, Query) to the specific DynamoDB table and attach it to the role.
4. Create the `main.tf` file (do not create a separate `.tf` file) to provision the table, role, and
   policy.
5. Create the `variables.tf` file with the following variables:
   - `KKE_TABLE_NAME`: name of the DynamoDB table
   - `KKE_ROLE_NAME`: name of the IAM role
   - `KKE_POLICY_NAME`: name of the IAM policy
6. Create the `outputs.tf` file with the following outputs:
   - `kke_dynamodb_table`: name of the DynamoDB table
   - `kke_iam_role_name`: name of the IAM role
   - `kke_iam_policy_name`: name of the IAM policy
7. Define the actual values for these variables in the `terraform.tfvars` file.
8. Ensure that the `IAM policy` allows only read access and restricts it to the specific
   `DynamoDB table` created.

**Notes:**

1. The Terraform working directory is `/home/bob/terraform`.
2. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal`
   to launch the terminal.
3. Before submitting the task, ensure that `terraform plan` returns
   `No changes. Your infrastructure matches the configuration.`

## Solution

Registry docs:
[`aws_dynamodb_table`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table),
[`aws_iam_role`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role),
[`aws_iam_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy),
[`aws_iam_role_policy_attachment`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment)

```bash
cd /home/bob/terraform
vi variables.tf
```

```hcl
variable "KKE_TABLE_NAME" {
  type        = string
  description = "name of the DynamoDB table"
}

variable "KKE_ROLE_NAME" {
  type        = string
  description = "name of the IAM role"
}

variable "KKE_POLICY_NAME" {
  type        = string
  description = "name of the IAM policy"
}
```

```bash
vi terraform.tfvars
```

```hcl
KKE_TABLE_NAME  = "xfusion-table"
KKE_ROLE_NAME   = "xfusion-role"
KKE_POLICY_NAME = "xfusion-readonly-policy"
```

```bash
vi main.tf
```

```hcl
resource "aws_dynamodb_table" "table" {
  name         = var.KKE_TABLE_NAME
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "role" {
  name = var.KKE_ROLE_NAME

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      },
    ]
  })
}

resource "aws_iam_policy" "policy" {
  name        = var.KKE_POLICY_NAME
  path        = "/"
  description = "Read-only access to the ${var.KKE_TABLE_NAME} DynamoDB table"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "dynamodb:GetItem",
          "dynamodb:Scan",
          "dynamodb:Query",
        ]
        Effect   = "Allow"
        Resource = aws_dynamodb_table.table.arn
      },
    ]
  })
}

resource "aws_iam_role_policy_attachment" "iam_attach" {
  role       = aws_iam_role.role.name
  policy_arn = aws_iam_policy.policy.arn
}
```

```bash
vi outputs.tf
```

```hcl
output "kke_dynamodb_table" {
  value = aws_dynamodb_table.table.name
}

output "kke_iam_role_name" {
  value = aws_iam_role.role.name
}

output "kke_iam_policy_name" {
  value = aws_iam_policy.policy.name
}
```

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
# Outputs:
# kke_dynamodb_table  = "xfusion-table"
# kke_iam_policy_name = "xfusion-readonly-policy"
# kke_iam_role_name   = "xfusion-role"

terraform plan
# No changes. Your infrastructure matches the configuration.
```

## Why

| Piece | Why |
|:--|:--|
| Variables with no `default`, values in `terraform.tfvars` | Terraform auto-loads `terraform.tfvars`, so no `-var` flag is needed. Leaving the defaults out is what forces the values to come from the file the task asks for, unlike Day 98. |
| `billing_mode = "PAY_PER_REQUEST"` | This is what "minimal configuration" means in practice. On-demand needs no capacity numbers, while `PROVISIONED` makes `read_capacity` and `write_capacity` required arguments. |
| `Resource = aws_dynamodb_table.table.arn` | Satisfies requirement 8. Reading the ARN off the resource scopes the policy to this one table and tells Terraform the table has to exist first. |
| `aws_iam_role_policy_attachment` | A role and a policy are separate objects that know nothing about each other. Neither grants anything until this third resource binds them. |

## Notes

- Dropped the wildcards from `dynamodb:GetItem*`, `Scan*`, and `Query*`. They happen to match only those three actions today, so the grant was correct, but a wildcard silently adopts any future action sharing the prefix. The task names three actions and least privilege is the entire point of it, so the exact three are the safer answer.
- `description = "My test policy"` and `Sid = ""` were both registry-example leftovers. The description now says what the policy does, and the empty `Sid` is gone since it carries no meaning.
- The ARN covers the table but not its indexes. Add `"${aws_dynamodb_table.table.arn}/index/*"` to `Resource` as soon as a GSI exists, or a `Query` against the index is denied while the same query on the table succeeds, which is a confusing failure to debug.
- The task never says who assumes the role, so `ec2.amazonaws.com` is a choice rather than a requirement. A role cannot be created without a trust policy at all, and that is what separates a role from a user.
