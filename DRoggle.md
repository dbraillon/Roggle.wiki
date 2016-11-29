D for Disposable, DisposableRoggle allows you to write log in memory and flush it when it disposes or whenever you want to.

Usage
-----

You must configure DRoggle each time you are using a new one. You can do that in DRoggle constructor.

```csharp
// Instantiate with a Roggle
using (var droggle = new DRoggle(new EventLogRoggle())
{
} 

// Instantiate with an already configured DRoggleConfiguration
var conf = new DRoggleConfiguration();
conf.Use<EventLogRoggle>();

using (var droggle = new DRoggle(conf))
{
}

// Instantiate and configure in line
using (var droggle = new DRoggle(
    (conf) =>
    {
        conf.Use<EventLogRoggle>();
    }
))
{
}
```