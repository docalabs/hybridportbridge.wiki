The appsettings.json file on the Client Agent side specifies which ports you want to project
into the Service Agent machine.

``` JSON
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.RollingFile" ],
    "MinimumLevel": {
      "Default": "Verbose",
      "Override": {
        "Microsoft": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": { "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff} [{Level}] <{SourceContext}> {Message}{NewLine}{Exception}" }
      },
      {
        "Name": "RollingFile",
        "Args": {
          "pathFormat": "./logs/log-{Date}.txt",
          "fileSizeLimitBytes": "10240",
          "retainedFileCountLimit": 5,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level}] [{SourceContext}] {Message}{NewLine}{Exception}"
        }
      }
    ],
    "Properties": {
      "Application": "Azure.Relay.ReverseProxy"
    }
  },

  "PortBridge": {
    "PortMappings": {
        "ServiceNamespace" : {
            "ServiceNamespace": "mynamespace.servicebus.windows.net",
            "AccessRuleName": "RootManageSharedAccessKey",
            "AccessRuleKey": "xxxxxxxx"
        },
        "1433": {
            "EntityPath": "sql",
            "RelayChannelCount": 1,
            "RemoteConfigurationKey": "1433",
            "AcceptFromIpAddresses": [
              "127.0.0.1"
            ]
        }
    }
  }
}
```

Again, the ServiceBusNamespace attribute takes your Service Bus namespace name,
and serviceBusAccessRuleName plus serviceBusAccessRuleKey the SAS rule information.

The portMappings dictionary holds the individual ports you want to
bring onto the local machine. Once Service and Client Agents are running,
you can connect to the Client Agent machine on port 1433 using any SQL client.
RemoteConfigurationKey must correspond to the metadata key in the corresponding entity.

The AcceptFromIpAddresses collection allows (un-)constraining the TCP clients that may
connect to the projected port. By default, only connections from the same
machine are permitted.
