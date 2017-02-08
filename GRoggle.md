G for Global, GlobalRoggle allows you to write log everywhere in your application with no effort. It's the easiest way to go.

Usage
-----

You must configure GRoggle at least once, at the beginning of your application.

```csharp
GRoggle.Use(new EventLogRoggle());
```

Then write inside !

```csharp
GRoggle.Write("Outch something goes wrong"); // Directly write to EventLog
```