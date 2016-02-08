Write any message inside Windows Logs. By default, it will write inside Applications log with no Source. Due to internal limit, a log entry will be truncated to 30,000 characters if it exceeds that limit.

## Initialization

### Basics

EventLogRoggle can be initialized without any parameters, that gives you the possibility to start immediately with no configuration needed.

```csharp
GRoggle.Use(new EventLogRoggle());
```

You can also configure EventLogRoggle to write logs in the log of your choice and with any source. Be warned, EventLogRoggle will try to create log and source if they does not already exist and most of the time that action will need admin privilege. It is recommended to create those log and source outside your application.

```csharp
GRoggle.Use(new EventLogRoggle(eventSourceName: "MySolution", eventLogName: "MyProject"));
```

Like any other Roggles, EventLogRoggle can be limited to log only some level of logs and can log un-handled errors for you (this is the default settings). If you want, for example, limit the level of log to Debug and Info and do not care about unhandled exception, this is how you should do :

```csharp
GRoggle.Use(new EventLogRoggle(
	false, // Do not handle unhandled exceptions
	acceptedLogLevels: RoggleLogLevel.Debug | RoggleLogLevel.Info)); // Limit level of logs
```

### Advanced

You can initialize more than one EventLogRoggle inside GRoggle. That means who can split debug and error logs between two or more log/source.

```csharp
GRoggle.Use(new EventLogRoggle(eventSourceName: "AllErrors", eventLogName: "MyProject", acceptedLogLevels: RoggleLogLevel.Error));
GRoggle.Use(new EventLogRoggle(eventSourceName: "AllDebugs", eventLogName: "MyProject", acceptedLogLevels: RoggleLogLevel.Debug));
```

# Uses

Write in EventLogRoggle the same way you write in other log.

```csharp
GRoggle.Write("My error message");
GRoggle.Write("My debug message", level: RoggleLogLevel.Debug);

try
{
   // Code that can throw...
}
catch (Exception e)
{
   GRoggle.Write(e);
   GRoggle.Write("Error in some function.", e);
}
```