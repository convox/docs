---
title: "Running Locally"
description: "Run your Convox application locally using Docker and a local Rack for development and testing."
---

# Running Locally

This page covers the V2 engine. V3 version: [Running Locally](https://docs.convox.com/development/running-locally).

Convox can boot your application locally using Docker in an environment identical to production.

## Installing Docker

### MacOS

Install [Docker Desktop](https://www.docker.com/products/docker-desktop) for MacOS.

Under Docker's settings, change the following configuration:

* On the **Resources** tab, increase CPUs to the halfway mark and Memory as high as you are comfortable with on your environment.
* On the **Kubernetes** tab check **Enable Kubernetes**.

### Linux

Install the `microk8s` snap:

```bash
$ sudo snap install microk8s --classic
```

Once it is running, enable a few additional services:

```bash
$ microk8s.enable dns storage
```

> **Warning:** Running this command quickly after installing the `microk8s` snap has been known to fail. If you encounter errors, wait a few minutes and try running it again.

Create an alias for the `kubectl` binary:

```bash
$ sudo snap alias microk8s.kubectl kubectl
```

### Windows

Install [Docker Desktop](https://www.docker.com/products/docker-desktop) for Windows.

Under Docker's settings, change the following configuration:

* On the **Resources** tab, increase CPUs to the halfway mark and Memory as high as you are comfortable with on your environment.
* On the **Kubernetes** tab check **Enable Kubernetes**.

## Local Rack

### Installation

```bash
$ sudo convox rack install local
```

### Running Applications

Use `convox start` to run applications against your local Rack.

You can use `convox switch local` to point your CLI at the local Rack and use all `convox` commands normally.

> **Note:** To find local Racks, the CLI queries the cluster of your current `kubectl` context. If that cluster does not answer within 5 seconds, commands such as `convox racks` and `convox switch` continue without local Racks. CLI versions older than 20261222164735 wait until `kubectl` gives up. If you do not use a local Rack, run `export CONVOX_LOCAL=disable` to skip the lookup.

## See Also

- [Code Sync](/development/code-sync)
- [convox.yml Reference](/application/convox-yml)
- [Builds](/deployment/builds)
- [One-off Commands](/management/one-off-commands)