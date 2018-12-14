The appsettings.json file on the Service Side specifies what Service Bus Relay entities
it must listen to. The ports and host names which you want to project a configured in
the corresponding entities' metadata. Each instance can listen to multiple entities
and each entity can be projected to multiple services. The entity metadata key should
correspond to configured values on the Client Agent side and the value is in format:
'tcp:host-name:port'. The value must be no longer than 75 characters long. It's possible
to use pattern matching to insert the entity path to the host name - e.g. if the entity
path is 'contoso' then the host in the value 'tcp:api.$(e).com:80' will be expanded as 
'api.contoso.com'. That will help to get around the limit f 75 characters in some cases. 

![Relay metadata](https://github.com/alexey-kadyrov/hybridportbridge/blob/master/Doc/metadata.png?raw=true)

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
    "ServiceNamespace" : {
        "ServiceNamespace": "mynamespace.servicebus.windows.net",
        "AccessRuleName": "RootManageSharedAccessKey",
        "AccessRuleKey": "xxxxxxxx"
    },
    "EntityPaths": [
      "sql"
    ]
  }
}
```

The ServiceBusNamespace attribute takes your Service Bus namespace name, and the
serviceBusAccessRuleName and serviceBusAccessRuleKey attributes are set to the
SAS rule you want to use. 

The EntityPaths contains a list of entity names which should be listened to.

As the executables are using Microsoft Configuration Extensions the settings can be
supplied using the environment variables or command line arguments as well as the
executables are looking for the '/settings/appsettings.json' and
'/secrets/appsettings.json' files so you can map a volumes in Docker at runtime.
