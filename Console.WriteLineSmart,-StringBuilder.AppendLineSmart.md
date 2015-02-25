SmartFormat has a few extension methods for `StringBuilder` and `TextWriter` (which works with `Console` too).  

Signatures:
```c#
StringBuilder.AppendSmart("format", args...);
StringBuilder.AppendLineSmart("format", args...);

Console.WriteSmart("format", args...);
Console.WriteLineSmart("format", args...);
```
