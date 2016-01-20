Write any message inside a log file. By default, it will create a log file inside ProgramData/Roggle called roggle.log.

## Initialization

FileRoggle can be initialized without any parameters, that gives you the possibility to start immediately with no configuration needed.

```csharp
GRoggle.Use(new FileRoggle());
```

You can also configure FileRoggle to write logs in the file of your choice.

```csharp
GRoggle.Use(new FileRoggle(logFilePath: "C:/myfolder/myfile.log"));
```

By default, FileRoggle limit the size of the log file by 10,485,760 bytes. It means that if an entry will make the size of the file larger than this limit, it will start to erase the oldest line of log until the file go below the limit. You can configure the limit in FileRoggle initialization.

```csharp
GRoggle.Use(new FileRoggle(maxFileLength : 1024)); // A very little file...
```

To be continued...
