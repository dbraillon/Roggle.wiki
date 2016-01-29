Write any message inside a log file. By default, it will create a log file inside ProgramData/Roggle called roggle.log.

## Initialization

### Basics

FileRoggle can be initialized without any parameters, that gives you the possibility to start immediately with no configuration needed.

```csharp
GRoggle.Use(new FileRoggle());
```

You can also configure FileRoggle to write logs in the file of your choice. Be warned, FileRoggle won't create any folders in the path just the file.

```csharp
GRoggle.Use(new FileRoggle(logFilePath: "C:/myfolder/myfile.log"));
```

By default, FileRoggle limit the size of the log file by 10,485,760 bytes. It means that if an entry will make the size of the file larger than that limit, it will start to erase the oldest line of log until the file go below the limit. You can configure the limit in FileRoggle initialization.

```csharp
GRoggle.Use(new FileRoggle(maxFileLength : 1024)); // A very little file...
```

Like any other Roggles, FileRoggle can be limited to log only some level of logs and can log un-handled errors for you (this is the default settings). If you want, for example, limit the level of log to Debug and Info and do not care about unhandled exception, this is how you should do :

```csharp
GRoggle.Use(new FileRoggle(
	false, // Do not handle unhandled exceptions
	acceptedLogLevels: RoggleLogLevel.Debug | RoggleLogLevel.Info)); // Limit level of logs
```

### Advanced uses

You can initialize more than one FileRoggle inside GRoggle. That means who can split debug and error logs between two or more files.

```csharp
GRoggle.Use(new FileRoggle(logFilePath: "C:/myfolder/errors.log", acceptedLogLevels: RoggleLogLevel.Error));
GRoggle.Use(new FileRoggle(logFilePath: "C:/myfolder/debugs.log", acceptedLogLevels: RoggleLogLevel.Debug));
```

# Uses

Write in FileRoggle the same way you write in other log.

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