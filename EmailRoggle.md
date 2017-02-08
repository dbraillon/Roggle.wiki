Write any message inside an email and send it right away. You must configure EmailRoggle in order to use it.

```csharp
GRoggle.Use(new EmailRoggle("smtp.myapp.io", 25, "mylogin", "mypassword", "fromaddress", "toaddress", "emailsubject", useSsl: true));
GRoggle.Write("Something goes wrong!");
```