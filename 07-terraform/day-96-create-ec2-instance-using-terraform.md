# Day 96: Create EC2 Instance Using Terraform

## Question

The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the
AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in
incremental steps rather than as a single massive transition. To achieve this, they have segmented
large tasks into smaller, more manageable units.

For this task, create an EC2 instance using `Terraform` with the following requirements:

1. The EC2 instance must use the value `xfusion-ec2` as its Name tag, which defines the instance
   name in AWS.
2. Use the `Amazon Linux` `ami-0c101f26f147fa7fd` to launch this instance.
3. The Instance type must be `t2.micro`.
4. Create a new RSA key named `xfusion-kp`.
5. Attach the default (available by default) security group.

The Terraform working directory is `/home/bob/terraform`. Create the `main.tf` file (do not create
a different `.tf` file) to provision the instance.

> `Note:` Right-click under the `EXPLORER` section in `VS Code` and select
> `Open in Integrated Terminal` to launch the terminal.

## Solution

Registry docs:
[`aws_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance),
[`aws_key_pair`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair),
[`aws_security_group` data source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/security_group)

Generate the key pair first, since the config needs the public half:

```bash
cd /home/bob/terraform
ssh-keygen -t rsa -f xfusion-kp
# writes xfusion-kp (private) and xfusion-kp.pub (public)

cat xfusion-kp.pub
```

```bash
vi main.tf
```

```hcl
data "aws_security_group" "default" {
  name = "default"
}

resource "aws_key_pair" "xfusion_kp" {
  key_name   = "xfusion-kp"
  public_key = file("${path.module}/xfusion-kp.pub")
}

resource "aws_instance" "xfusion_ec2" {
  ami                    = "ami-0c101f26f147fa7fd"
  instance_type          = "t2.micro"
  key_name               = aws_key_pair.xfusion_kp.key_name
  vpc_security_group_ids = [data.aws_security_group.default.id]

  tags = {
    Name = "xfusion-ec2"
  }
}
```

Pasting the key text inline also works, if you prefer it visible in the config:

```hcl
  public_key = "ssh-rsa AAAAB3NzaC1yc2EAAAAD...Cc= bob@iac-server"
```

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
# type yes at the prompt

terraform state list
# aws_instance.xfusion_ec2
# aws_key_pair.xfusion_kp
```

## Why

| Piece | Why |
|:--|:--|
| `key_name = aws_key_pair.xfusion_kp.key_name` | Referencing the resource rather than typing `"xfusion-kp"` creates the dependency edge, so Terraform builds the key pair before the instance that needs it. |
| `aws_key_pair` plus `ssh-keygen` | AWS imports a public key, it does not generate the pair for you. You make it locally and hand over only the `.pub` half. |
| `vpc_security_group_ids` | The id-based argument, correct for any instance in a VPC. The older `security_groups` takes names and forces the instance to be replaced when it changes. |
| `data "aws_security_group" "default"` | The task says attach the group that already exists, so it is looked up with `data` rather than created. |

## Notes

- Typo in the draft: `ssh-keyen` should be `ssh-keygen`. The command silently never ran, which means the `.pub` file was missing.
- `file("${path.module}/xfusion-kp.pub")` beats pasting the key inline. The config stops carrying a 700 character string, and regenerating the key needs no edit to `main.tf`.
- The private half never leaves the machine. AWS only ever stores the public key, so losing `xfusion-kp` locally means losing SSH access to anything launched with it.
- `data.aws_security_group` matching on `name = "default"` alone fails with a multiple-match error once the account has more than one VPC, since every VPC gets a group called `default`. Add `vpc_id` to pin it.
