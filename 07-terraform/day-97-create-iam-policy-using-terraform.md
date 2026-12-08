# Day 97: Create IAM Policy Using Terraform

## Question

When establishing infrastructure on the AWS cloud, Identity and Access Management (IAM) is among
the first and most critical services to configure. IAM facilitates the creation and management of
user accounts, groups, roles, policies, and other access controls. The Nautilus DevOps team is
currently in the process of configuring these resources and has outlined the following requirements.

Create an IAM policy named `iampolicy_yousuf` in `us-east-1` region using Terraform. It must allow
read-only access to the EC2 console, i.e., this policy must allow users to view all instances, AMIs,
and snapshots in the Amazon EC2 console.

The Terraform working directory is `/home/bob/terraform`. Create the `main.tf` file (do not create a
different `.tf` file) to accomplish this task.

> `Note:` Right-click under the `EXPLORER` section in `VS Code` and select
> `Open in Integrated Terminal` to launch the terminal.

## Solution

Registry docs:
[`aws_iam_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy).
The document itself is AWS's own example for read-only EC2 console access.

```bash
cd /home/bob/terraform
vi main.tf
```

```hcl
resource "aws_iam_policy" "policy" {
  name        = "iampolicy_yousuf"
  path        = "/"
  description = "EC2ReadOnlyAccess Policy"

  policy = jsonencode({
    "Version" : "2012-10-17",
    "Statement" : [
      {
        "Effect" : "Allow",
        "Action" : [
          "ec2:Describe*",
          "ec2:GetSecurityGroupsForVpc"
        ],
        "Resource" : "*"
      },
      {
        "Effect" : "Allow",
        "Action" : "elasticloadbalancing:Describe*",
        "Resource" : "*"
      },
      {
        "Effect" : "Allow",
        "Action" : [
          "cloudwatch:ListMetrics",
          "cloudwatch:GetMetricStatistics",
          "cloudwatch:Describe*"
        ],
        "Resource" : "*"
      },
      {
        "Effect" : "Allow",
        "Action" : "autoscaling:Describe*",
        "Resource" : "*"
      }
    ]
  })
}
```

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
# type yes at the prompt

terraform state show aws_iam_policy.policy | grep -E 'name|arn'
```

## Why

| Piece | Why |
|:--|:--|
| `jsonencode({ ... })` | Lets you write the document as HCL instead of a quoted JSON string. Terraform catches a malformed policy at plan time and you escape nothing by hand. |
| `"ec2:Describe*"` | One wildcard covers `DescribeInstances`, `DescribeImages`, `DescribeSnapshots` and the rest, which is the whole read-only requirement in a single action. |
| `"Resource" : "*"` | EC2 `Describe*` actions do not support resource-level permissions. Naming an ARN there produces a statement that grants nothing. |
| `"Version" : "2012-10-17"` | The policy language version, a fixed identifier and not a date you choose. The older `2008-10-17` does not support policy variables. |

## Notes

- Only the `ec2:Describe*` statement is needed to satisfy the task. The ELB, CloudWatch, and Auto Scaling statements are in AWS's example because the EC2 console reads those services to draw its pages, so a user without them sees broken panels rather than a denied action.
- IAM is a global service, so the `us-east-1` in the task only decides which endpoint the provider talks to. The policy itself is not regional, and the console shows it without a region.
- A policy grants nothing on its own. It takes an `aws_iam_user_policy_attachment`, `aws_iam_role_policy_attachment`, or group equivalent before anyone gets the access. This task stops at creating the document.
- `path = "/"` is already the default and can be dropped. It only matters once you start grouping policies by path for organisational filtering.
