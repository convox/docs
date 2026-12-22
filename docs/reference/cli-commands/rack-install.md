---
title: "rack install"
description: "Install a new Rack on a cloud provider."
---

# rack install

Install a new Rack. The type specifies the cloud provider (e.g., `aws`). Parameters can be set during installation to configure the Rack infrastructure.

The CLI saves the new Rack's API host and password on this machine. [racks](/reference/cli-commands/racks) then lists the Rack under its name, and `convox switch <name>` or `-r <name>` selects it (see [switch](/reference/cli-commands/switch#racks-installed-with-the-cli)). If the CLI is not logged in yet, it also logs in to the new Rack.

## Syntax

```bash
$ convox rack install <type> [Parameter=Value]...
```

## AWS Credentials and Region

The CLI installs the Rack with the AWS credentials on your machine:

| Source | Credentials | Region |
|:-------|:------------|:-------|
| `AWS_ACCESS_KEY_ID` is set | The `AWS_*` environment variables | `AWS_DEFAULT_REGION`, then `AWS_REGION`, then `us-east-1` |
| `AWS_ACCESS_KEY_ID` is not set | The access key or `role_arn` of your AWS CLI profile. The `aws` command must be installed | The profile's `region`, which must be set. `AWS_DEFAULT_REGION` overrides it |

A profile that uses IAM Identity Center (SSO) or an `aws_session_token` does not work here. Export its credentials as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`, and set `AWS_REGION`, before you run the command.

[rack uninstall](/reference/cli-commands/rack-uninstall) reads them the same way.

## Flags

| Flag | Short | Description |
|:-----|:------|:------------|
| `--name` | `-n` | Rack name (default: `convox`) |
| `--raw` | | Print progress as JSON lines |
| `--version` | `-v` | Rack version (default: the latest published version) |

## Example Usage

```bash
$ convox rack install aws -n production InstanceType=t3.medium
Preparing... OK
Installing...  98.91% 7m17s
Starting... OK, rack.production-1234567890.us-east-1.convox.site
```

## When an Install Fails

The CLI prints the status of the Rack's CloudFormation stack, then up to five of the resources that failed, oldest first, with the reason for each. It exits with status 1.

```bash
$ convox rack install aws -n production Subnet0CIDR=10.0.1.0/24 Subnet1CIDR=10.0.1.0/24
Preparing... OK
Installing...   7.61% 31s
ERROR: installation failed: ROLLBACK_IN_PROGRESS
  Subnet0 (AWS::EC2::Subnet): Resource handler returned message: "The CIDR '10.0.1.0/24' conflicts with another subnet (Service: Ec2, Status Code: 400, ...)"
```

If the stack's change set fails, before CloudFormation creates any resource, the error starts with `change set failed:`, followed by the reason.

After either error, the failed stack stays in your AWS account. Fix the cause, remove the stack, then install again. You can remove the stack while it is still rolling back:

```bash
$ convox rack uninstall aws production
```

> **Warning:** An error that starts with `ValidationError:` means that CloudFormation did not accept the request, for example because a parameter does not exist or a stack with that name already exists. No new stack was created. Do not run `rack uninstall` in this case: if another Rack has that name, the command deletes that Rack.

The failure reasons, and removing a failed install with `rack uninstall`, require CLI version 20261222164735 or newer. [Update the CLI](/introduction/installation#updating-the-cli) first if yours is older.

## See Also

- [rack uninstall](/reference/cli-commands/rack-uninstall)
- [rack update](/reference/cli-commands/rack-update)
- [rack params set](/reference/cli-commands/rack-params-set)
- [Getting Started](/introduction/getting-started)
