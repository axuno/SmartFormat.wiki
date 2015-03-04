SmartFormat has a few extension methods for `StringBuilder` and `TextWriter` (which works with `Console` too).  

Signatures:
```c#
StringBuilder.AppendSmart("format", args...);
StringBuilder.AppendLineSmart("format", args...);

Console.Out.WriteSmart("format", args...);
Console.Out.WriteLineSmart("format", args...);
```
