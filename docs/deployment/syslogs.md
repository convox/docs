---
title: "Syslogs"
description: "Route Convox application and Rack logs to third-party syslog destinations such as Papertrail, Datadog, and Mezmo."
---

# Syslogs

Native Convox logging information can be found [here](/management/logs).

## Routing Logs to a 3rd Party

Convox supports routing your logs to any third party that can accept data from a syslog forwarder. You have two options, using the **Resource Syslog** or configuring the **LogDriver** to `Syslog`.

### Resource Syslog

Using the resource Syslog, it will create a Lambda function that will gather logs from CloudWatch and forward them to your Syslog. It will enable `convox logs` and `convox rack logs`.

You can create a syslog forwarder with the following command:

```bash
$ convox rack resources create syslog Url=<destination>
```

For example:

```bash
$ convox rack resources create syslog Url=tcp+tls://logs1.papertrailapp.com:12345
Creating resource... OK, syslog-3785
```

Additionally, you can pass a `Format` parameter to amend the default logging format to match the requirements of your receiving service.

For example for Datadog:

```bash
$ convox rack resources update syslog-3785 Format="123457890abcdef1234567890 <22>1 {DATE} {GROUP} {SERVICE} {CONTAINER} - - [metas ddsource=\"{GROUP}\" ddtags=\"container_id:{CONTAINER}\"] {MESSAGE}" Url=tcp+tls://intake.logs.datadoghq.com:10516
```

The `{DATE} / {GROUP} / {SERVICE} / {CONTAINER} / {MESSAGE}` variables within the format are dynamically replaced with the correct values and injected into the log output in the required format.


You can view the forwarder setup at any time using `convox rack resources info`

```bash
$ convox rack resources info syslog-3785
Name     syslog-3785
Status   running
Options  Format=<22>1 {DATE} {GROUP} {SERVICE} {CONTAINER} - - {MESSAGE}
         Url=tcp+tls://logs1.papertrailapp.com:12345
URL      tcp+tls://logs1.papertrailapp.com:12345
```

In order to start sending logs from an App to the forwarder you need to link it to the App with `convox rack resources link`

```bash
$ convox rack resources link syslog-3785 --app example
Linked syslog-3785 to example
```

`convox rack update` does not update existing forwarders. After a Rack update completes, move a forwarder to the Rack's version with:

```bash
$ convox rack resources update syslog-3785 --wait
Updating resource... OK
```

Some common 3rd party logging services include:

* [Papertrail](https://papertrailapp.com)

  * Go to [Log Destinations](https://papertrailapp.com/account/destinations) to get the forwarding destination
  * The Default `Format` is suggested. (`<22>1 {DATE} {GROUP} {SERVICE} {CONTAINER} - - {MESSAGE}`)

* [Datadog](https://www.datadoghq.com)

  * Go to [Syslog-Ng Integration](https://docs.datadoghq.com/integrations/syslog_ng/?tab=datadogussite) to check the forwarding destination.  This currently differs between the US site (`intake.logs.datadoghq.com:10516`) and the EU site (`tcp-intake.logs.datadoghq.eu:443`)
  * Suggested `Format="INSERT-YOUR-API-KEY-HERE <22>1 {DATE} {GROUP} {SERVICE} {CONTAINER} - [metas ddsource=\"{GROUP}\" ddtags=\"container_id:{CONTAINER}\"] {MESSAGE}"` where you replace `INSERT-YOUR-API-KEY-HERE` with your Datadog API key

* [Mezmo](https://www.mezmo.com/) (formerly LogDNA)

  * Go to [https://app.mezmo.com/pages/add-source](https://app.mezmo.com/pages/add-source), select Syslog as your provider and then use the provided url as the syslog resource Url (with `tcp+tls://`)
  * Suggested `Format="<22>1 {DATE} {GROUP} {SERVICE} {CONTAINER} {MESSAGE}"`

* [Loggly](https://www.loggly.com/)

  * Syslog configuration is documented [here](https://www.loggly.com/docs/syslog-ng-manual-configuration/)
  * Suggested `Format="<22>1 {DATE} {GROUP} {SERVICE} {CONTAINER} - [INSERT-YOUR-CUSTOMER-TOKEN-HERE@41058 tag=\"INSERT-YOUR-TAG-HERE\" ] {MESSAGE}"` and replacing `INSERT-YOUR-CUSTOMER-TOKEN-HERE` with your Loggly [customer token](https://www.loggly.com/docs/customer-token-authentication-token/) and `INSERT-YOUR-TAG-HERE` with a [tag](https://www.loggly.com/docs/tags/) that describes your source

### Syslog as the LogDriver

Using Syslog as the LogDriver will disable CloudWatch, all Rack and App logs will be redirected directly to your Syslog destination, be aware that `convox logs` and `convox rack logs` will not work if CloudWatch is not enabled. You must provide `SyslogDestination` when enabling Syslog as `LogDriver`. You can create a Rack with:

```bash
$ convox rack install aws -n ${rack-name} LogDriver=Syslog SyslogDestination="tcp+tls://logsX.syslog.com:1234"
```

Or you can set on an existing Rack by setting the parameters:

```bash
$ convox rack params set LogDriver=Syslog SyslogDestination="tcp+tls://logsX.syslog.com:1234"
```

You can change the Syslog format using `SyslogFormat`:

```bash
$ convox rack params set SyslogFormat=rfc5424micro
```

## See Also

- [Logs](/management/logs)
- [Datadog Integration](/integrations/datadog)
- [Rack Parameters](/reference/rack-parameters)
