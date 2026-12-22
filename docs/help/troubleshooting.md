---
title: "Troubleshooting"
description: "Common issues and solutions when deploying and running applications on Convox"
---

# Troubleshooting

## I got an error while installing Convox

`convox rack install` prints the resources that failed and the reason for each. See [When an Install Fails](/reference/cli-commands/rack-install#when-an-install-fails).

For an install from Console, open the [AWS CloudFormation console](https://console.aws.amazon.com/cloudformation/home) in the Rack's region, select the stack with the Rack's name, and look for `CREATE_FAILED` on the **Events** tab. After you fix the cause, remove the failed stack with [convox rack uninstall](/reference/cli-commands/rack-uninstall#finishing-an-uninstall-that-stopped) before you install again.

If the reason does not tell you what to fix, post it in the [Community Forum](https://community.convox.com/).

## My Rack uninstall failed or stopped partway

Run `convox rack uninstall aws <name>` on your machine, with credentials for the Rack's AWS account and the Rack's region set. It deletes the stacks that are left, whether the uninstall was started from the CLI or from Console. It requires CLI version 20261222164735 or newer. See [Finishing an Uninstall That Stopped](/reference/cli-commands/rack-uninstall#finishing-an-uninstall-that-stopped).

## I get an error when I deploy my App to Convox

During a deployment, CloudFormation will not complete an update until the ECS Services stabilize. If newly deployed processes crash or fail to pass health checks, eventually the update will time out and roll back. To figure out what's going wrong, you can look at the [App logs](/management/logs) via `convox logs` to check for crashes and [health check](/application/health-checks) failures.

ECS events can be found in the application logs as well. Use `convox logs --filter=ECS` to find them.

When you know there is an issue and want to stop a deployment, you can run the `convox apps cancel` command. This will trigger an immediate CloudFormation rollback so you can fix the problem and try another deployment.

### I get a `CREATE_FAILED BalancerListenerRule443Internal Priority 'xxxx' is currently in use`

As ALB routing rules must have a unique priority, Convox will generate a random one for each Service in the range 1-50000 (the range allowed by AWS). This is generated from a checksum of the app name, service name, domain name, and a couple of other tweaks. It is very unlikely, but it is possible to have a collision between two separate Services on the same Rack. To solve this, amend your app or service name to generate a different checksum.

## My App deployed but I cannot access it

Run `convox services` to find the load balancer endpoints for your application.

Run `convox ps` to determine if your application is booting successfully.

Run `convox logs` to inspect your application logs and cluster events for problems placing your container, starting your App, or registering with the load balancer.

## My App stopped working and I want to restart it

You can perform a remote restart of an entire App (all running processes) from the CLI with:

```bash
$ convox restart -a app1
```

Or alternatively to restart the `web` service processes, you can perform:

```bash
$ convox services restart web -a app1
```

## ECS

If you're encountering problems like any of the following:

- deployments seem stuck in `UPDATE_IN_PROGRESS` CloudFormation state
- your Rack seems stuck in `converging`
- your deploys seem stuck with Services continuously being killed via SIGKILL and restarted

check out the logs for your application. You will see messages from CloudFormation and ECS about the current rollout of your application.

If the listed reason is `Instance has failed at least the UnhealthyThreshold number of health checks consecutively`, this means your App is failing its [health checks](/deployment/rolling-updates#health-checks). Often this is because your App is not actually listening on the port(s) specified for the Service in your `convox.yml`. Or your Rack might be missing an environment variable defined in your `convox.yml`. It might also be an error from your application itself (check the [App logs with `convox logs`](/management/debugging#convox-logs), or use [`convox instances ssh`](/management/debugging#convox-instances-ssh) to check docker logs).

Once you've found the reason, you can run `convox apps cancel -a app_name` to cancel this deployment. Once it rolls back, you can fix the error and try to deploy again.

## Not enough memory or CPU to place tasks

If you see errors like `not enough memory available to start process` or your deployments fail with ECS placement errors (`RESOURCE:MEMORY`, `RESOURCE:CPU`, or `RESOURCE:PORTS`), your cluster does not have enough capacity to run the requested tasks.

**Solutions:**

- Use a larger [InstanceType](/reference/rack-parameters/InstanceType), or with [Autoscale](/reference/rack-parameters/Autoscale) set to `No`, increase [InstanceCount](/reference/rack-parameters/InstanceCount) ([NoHaInstanceCount](/reference/rack-parameters/NoHaInstanceCount) on a Rack with [HighAvailability](/reference/rack-parameters/HighAvailability) set to `false`)
- Reduce the `cpu` and `memory` values in your `convox.yml` service definitions
- Enable [Autoscale](/reference/rack-parameters/Autoscale) to allow the cluster to grow automatically
- Consider [FargateServices](/reference/app-parameters/FargateServices) to avoid instance capacity constraints entirely

## Build failures

Common build errors and their causes:

- **`no such file: convox.yml`**: Your application directory does not contain a `convox.yml` (or `docker-compose.yml`). Ensure the manifest file exists in the root of your build context. Convox uses the [`convox.yml`](/application/convox-yml) manifest for current (gen2) applications, not a `docker-compose.yml`. The `docker-compose.yml` filename is only read for legacy gen1 apps.
- **`reading manifest` or `loading manifest`**: Your `convox.yml` has syntax errors. Validate the YAML before deploying.
- **ECR authentication failures** (`ecr auth token`, `empty authorization data`): AWS credentials are missing, expired, or lack ECR permissions. ECR tokens expire after 12 hours, so long-running build environments may encounter this.
- **Image pull failures** (`could not pull <image>`): The base image in your Dockerfile is unavailable. Verify the image name/tag and that your build environment has network access to the registry.

```bash
$ convox builds -a myapp
$ convox builds logs <build-id> -a myapp
```

## CloudFormation rollback

If a Rack update or App deployment triggers a CloudFormation rollback, check the stack events for the specific failure reason:

```bash
$ convox rack
```

Common rollback causes:

- **Resource limit exceeded**: AWS account limits for ALB rules (100 per listener), security groups, or ECS services. Request a limit increase via the AWS console.
- **Invalid parameter values**: A Rack or app parameter was set to a value that CloudFormation rejected.
- **Permission errors**: The Rack's IAM role lacks permission for a new resource type. This can happen after a Rack update introduces new AWS resources.

If a rollback fails (stack stuck in `UPDATE_ROLLBACK_FAILED`), you may need to manually resolve the issue in the AWS CloudFormation console by continuing the rollback with resources to skip.

## Fargate

To have ECS use Fargate instead of regular EC2 you will need the following:

- have a Rack installed in [a region where Fargate is available](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/)
- specify `cpu` and `memory` in [convox.yml](/application/convox-yml) that is [compatible with Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-cpu-memory-error.html)
- either
   - run _all_ your Services and/or tasks in Fargate by setting the relevant [App Parameters](/reference/app-parameters)
   - enable Fargate on a _per Service_ basis via the `<Service>Formation` parameter
      - e.g. `convox apps params set WebFormation=2,256,512,FARGATE` for running on Fargate
      - e.g. `convox apps params set WebFormation=2,256,512,FARGATE_SPOT` for running on Fargate Spot

On an App that is already deployed, see [Moving a Deployed App](/reference/app-parameters/FargateServices#moving-a-deployed-app).

## Fargate logging not available

If you see `cloudwatch disabled and ecs-exec not enabled; unable to stream logs for fargate task`, it means the Fargate task has no logging path configured. Ensure [LogDriver](/reference/rack-parameters/LogDriver) is set to `CloudWatch` (the default), or enable ECS Exec for the task.

## Private registry authentication failures

If builds fail with `unable to authenticate` when pulling from a private registry, verify your registry credentials are configured correctly:

```bash
$ convox registries
$ convox registries add <server> <username> <password>
```

## Environment variable decryption errors

If you see `failed decryption` errors, the Rack's KMS key cannot decrypt stored environment variables. This can happen if the KMS key was deleted or access was revoked. Check the Rack's KMS key status in the AWS KMS console.

## Commands are slow or fail with ThrottlingException

When AWS throttles a call, the Rack API retries it with short waits. If AWS keeps throttling the call for more than 21 to 42 seconds, the command fails with the AWS error, usually `ThrottlingException: Rate exceeded`, and `convox ps` can report `timeout`. To list the AWS calls the Rack API retried in the last hour:

```bash
$ convox rack logs --no-follow --since 1h --filter '"at=retry"'
2026-10-21T21:09:37Z service/web/0a1b2c3d4e5f60718293a4b5c6d7e8f9 ns=aws at=retry service=ecs operation=DescribeTasks code=ThrottlingException status=400 attempt=1 delay=734
```

The inner double quotes are required because the filter contains `=`. Each line names the AWS service, the operation, the error, the retry number and the wait in milliseconds:

| Lines | Meaning |
|:------|:--------|
| An occasional line on a Rack with no problems | A transient AWS error that was retried, for example a dropped connection |
| `service=logs operation=FilterLogEvents` | Log readers on this Rack or other Racks in the account are being throttled. This slows only log reads |
| `service=CredentialsEndpoint operation=GetCredentials` | The instance's ECS agent is limiting credential requests during a burst of Rack API requests |
| Many lines for one service, or lines in the same minute as a slow command | The AWS API that slowed that command |

With [LogDriver](/reference/rack-parameters/LogDriver) set to `Syslog`, the lines go to the syslog destination. With a blank `LogDriver`, they stay in the instance's Docker logs and do not appear in `convox rack logs`. Retry lines require rack version 20261021234916 or newer.

## Rack logs say certificates need DNS records

While certificates for your own domains are waiting for a DNS record, the Rack logs this line every hour. These are certificates that still use email validation, and certificates from `convox certs generate` whose records are not in place yet:

```text
2 certificates need DNS records: run convox certs dns
```

ACM stops renewing email-validated certificates on 2027-09-30. Run `convox certs dns`, add the records it lists, then run `convox certs migrate --wait`. See [Certificate DNS Validation](/deployment/certificate-dns-validation).

## My CLI commands take a long time to return

`convox racks`, `convox switch` and `convox start` look for [local Racks](/development/running-locally) in the cluster of your current `kubectl` context. When that cluster does not answer, they wait 5 seconds and then go on as if there were no local Racks. On CLI versions older than 20261222164735 the wait can take a minute or longer, so [update the CLI](/introduction/installation#updating-the-cli).

If you do not use a local Rack, turn the lookup off:

```bash
$ export CONVOX_LOCAL=disable
```

## AWS says a Lambda function uses a deprecated runtime

AWS sends a notice when a Lambda function in your account uses a runtime that is close to the end of its support ([Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)). From rack version 20261222164735, the Node.js functions that Convox creates use `nodejs24.x`. Each one keeps its old runtime until you run the step that moves it. The part of the name before the function can be cut off when the Rack, App or webhook name is long:

| Function name | Used for | Moves with |
|:------|:------|:------|
| `<rack>-CustomTopic-...` | Rack updates and App scaling | `convox rack update` |
| `<rack>-<app>-TimerLauncher-...` | [Timers on Fargate](/reference/app-parameters/FargateTimers) | The App's next deploy, or promoting its current Release |
| `<rack>-<webhook>-Forwarder-...` | [Webhooks](/management/rack-resources#webhook), including the `console-v1-<id>` webhook that Console creates | `convox rack resources update <webhook>` |
| `<rack>-<app>-CustomTopic-...`, `<rack>-<app>-CronFunction-...` | Apps that use `docker-compose.yml` | The App's next deploy, or a rollback to its current Release |
| `convox-<id>-NotifierHandler-...` | Console's [AWS integration](/console/aws-integration) | [Updating the integration](/console/aws-integration#updating-the-integration) in Console. No Rack update is needed |

Update the Rack to version 20261222164735 or newer first, and wait for it to finish. `convox rack` shows the version. If it is older, the update stopped at a [required version](/management/rack-updates#required-updates), so run it again. Then update the functions that the notice names, for example:

```bash
$ convox rack update --wait
$ convox releases promote RABCDEFGHIJ -a myapp --wait
$ convox rack resources update console-v1-1a2b3c4d5e6f --wait
```

`convox apps info -a myapp` shows the App's current Release. For an App that uses `docker-compose.yml`, run `convox releases rollback` with that Release instead, since promoting it again does not change its functions.

If the notice names the `TimerLauncher` of an App whose timers run on EC2, the function is left over from an older rack version and the timers do not use it. The App's next deploy or promote removes it.

Do not change the runtime of these functions in AWS or delete them there. CloudFormation manages them together with their code, and Rack and App updates can fail without them.

## Migrating to Convox v3

For cloud-agnostic deployments across AWS (EKS), Google Cloud (GKE), Azure (AKS), and DigitalOcean (DOKS), consider migrating to [Convox v3](https://docs.convox.com/getting-started/introduction). See the [v2 to v3 migration guide](https://www.convox.com/blog/convox-v2-to-v3-migration-guide) for details.

## Still having trouble?

Some good places to search are:

- this site, via the search box in the sidebar
- visit our [Community Forum](https://community.convox.com/)

If you still need help, feel free to:

- post a question on the [Community Forum](https://community.convox.com/)
- open a ticket via the Support section [in the Convox web console](https://console.convox.com/)

## See Also

- [Logs](/management/logs)
- [Debugging](/management/debugging)
- [Health Checks](/application/health-checks)
- [Support Plans](/console/support-plans)
- [Convox v3 Documentation](https://docs.convox.com/getting-started/introduction)
