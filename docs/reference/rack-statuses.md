---
title: "Rack Statuses"
description: "Reference for Convox Rack lifecycle statuses including installing, running, converging, updating, rollback, and failed."
---

# Rack Statuses

As you interact with your Rack, you will notice a variety of statuses displayed in the Console web interface and in the output of CLI commands like `convox rack`. Here is what they mean.

## converging

Your Rack is running, but it is rearranging itself. For example, you might see the _converging_ status during a routine instance replacement, or when deploying an App to the Rack. If it seems like your Rack is _converging_ for a long time, you can run `convox apps` to see if any of your applications are still updating.

## deleting

The Rack's CloudFormation stack is being deleted. For an uninstall started from Console, Console shows [_uninstalling_](#uninstalling) instead.

This can correspond to `DELETE_IN_PROGRESS` in the AWS CloudFormation console.

## failed

An update failed and CloudFormation could not roll it back, or an uninstall started from Console ended with an error. To complete the uninstall, see [Finishing an Uninstall That Stopped](/reference/cli-commands/rack-uninstall#finishing-an-uninstall-that-stopped).

For an update, this can correspond to `UPDATE_ROLLBACK_FAILED` in the AWS CloudFormation console.

## incomplete

An install started from Console failed. See [Troubleshooting](/help/troubleshooting#i-got-an-error-while-installing-convox).

## installing

After you install a Rack from Console, it remains in the _installing_ status while resources are created and configured in your AWS account. A Rack installed with `convox rack install` appears in `convox racks` once the install completes.

## rollback

If a Rack update fails to complete, or is canceled, the Rack will display a status of _rollback_ while it reverts to the last known good state.

This can correspond to `UPDATE_ROLLBACK_IN_PROGRESS`, `UPDATE_ROLLBACK_COMPLETE_CLEANUP_IN_PROGRESS` or `ROLLBACK_IN_PROGRESS` in the AWS CloudFormation console.

## running

Most of the time, your Rack should display the _running_ status and be fully operational.

This can correspond to `CREATE_COMPLETE`, `UPDATE_COMPLETE` or `UPDATE_ROLLBACK_COMPLETE` in the AWS CloudFormation console.

## uninstalling

Console is uninstalling the Rack and deleting its AWS resources.

## unknown

When Console or your CLI are unable to communicate with a Rack, that Rack will have a status of _unknown_. This includes a Rack that is being removed with `convox rack uninstall`, once its instances are deleted.

## updating

When you [update a Rack](/management/rack-updates), the Rack will display a status of _updating_ until the update completes and transitions to a _running_ status or fails and transitions to a _rollback_ status.

This can correspond to `UPDATE_IN_PROGRESS` or `UPDATE_COMPLETE_CLEANUP_IN_PROGRESS` in the AWS CloudFormation console.

## See Also

- [Rolling Updates](/deployment/rolling-updates)
- [Rack Parameters](/reference/rack-parameters)
- [Troubleshooting](/help/troubleshooting)
