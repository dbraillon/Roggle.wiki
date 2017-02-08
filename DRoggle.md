D for Disposable, DisposableRoggle allows you to write log in memory and flush it when it disposes or whenever you want to.

Usage
-----

You must configure DRoggle each time you are using a new one. You can do that in DRoggle constructor.

```csharp
// Instantiate with a Roggle
using (var droggle = new DRoggle(new EventLogRoggle()))
{
} 

// Instantiate with an already configured DRoggleConfiguration
var conf = new DRoggleConfiguration();
conf.Use<EventLogRoggle>();

using (var droggle = new DRoggle(conf))
{
}

// Instantiate and configure in line
using (var droggle = new DRoggle((conf) =>
    {
        conf.Use<EventLogRoggle>();
    }
))
{
}
```

Then write inside !

```csharp
using (var droggle = new DRoggle(new EventLogRoggle()))
{
    droggle.Write("Outch something goes wrong"); // Not yet write to EventLog
    droggle.Write("Outch something else goes wrong"); // Still not flushed
    droggle.Flush(); // Flushed

    droggle.Write("Hey something finally goes right", level: RoggleLogLevel.Info); // Wow, when this will be flushed ?
} // Here, when DRoggle get disposed
```