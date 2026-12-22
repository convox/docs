---
title: "update"
description: "Update the Convox CLI to the latest or a specific version."
---

# update

Update the Convox CLI to the latest available version. If a specific version is provided, the CLI is updated to that version instead. Use `sudo` when the CLI is in a directory your user cannot write to, such as `/usr/local/bin`.

`convox update` always downloads the x86_64 / amd64 CLI, which does not run on arm64 Linux. On arm64, use the arm64 commands in [CLI Installation](/introduction/installation) to update.

## Syntax

```bash
$ convox update [version]
```

## Flags

| Flag | Short | Description |
|:-----|:------|:------------|
| `--rack` | `-r` | Rack name |

## Example Usage

```bash
$ sudo convox update
Updating to 20261222164735... OK
```

## See Also

- [version](/reference/cli-commands/version)
- [rack update](/reference/cli-commands/rack-update)
- [CLI Installation](/introduction/installation)
