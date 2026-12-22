---
title: "PlaceLambdaInVpc"
description: "Place Convox-managed Lambda functions inside the VPC of a Private Rack."
---

# PlaceLambdaInVpc

VPC placement for the Lambda functions that Convox runs for the Rack and its Apps. It takes effect only when the Rack's [Private](/reference/rack-parameters/Private) parameter is `Yes`.

| Setting | Value |
|:--|:--|
| Default value  | `No`        |
| Allowed values | `Yes`, `No` |

## Use Cases

- Meeting security requirements that mandate Lambda functions run within the VPC
- Sending the functions' outbound traffic through the Rack's NAT gateways

## Additional Information

When set to `Yes` on a Private Rack, these functions run in the Rack's private subnets with the instances security group:

| Function | Used for |
|:--|:--|
| `CustomTopic` | Rack updates and App scaling |
| `InstancesLifecycleHandler` | Draining an instance before it is terminated |
| `InstancesAutoscaler` | [Autoscale](/reference/rack-parameters/Autoscale) |
| `TimerLauncher`, in each App that runs timers on Fargate | [Timers on Fargate](/reference/app-parameters/FargateTimers), from the App's next deploy or promote. See the App parameter [PlaceLambdaInVpc](/reference/app-parameters/PlaceLambdaInVpc) |

The parameter does not change the functions of [Rack Resources](/management/rack-resources) or of Apps that use `docker-compose.yml`. A `webhook` always sends from outside the VPC. A `syslog` forwarder runs in the Rack's private subnets whenever [Private](/reference/rack-parameters/Private) or [PrivateBuild](/reference/rack-parameters/PrivateBuild) is `Yes`.

Lambda functions placed in a VPC do not have internet access by default unless the VPC has a NAT Gateway configured. If your Rack is private, this is typically already the case.

Enabling this parameter increases Lambda cold start times slightly because ENI (Elastic Network Interface) attachment is required.

```bash
$ convox rack params set PlaceLambdaInVpc=Yes
```

## See Also

- [Private](/reference/rack-parameters/Private)
- [PrivateApi](/reference/rack-parameters/PrivateApi)
- [ExistingVpc](/reference/rack-parameters/ExistingVpc)
