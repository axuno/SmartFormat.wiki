*SmartFormat* has a few extension methods for `StringBuilder` and `TextWriter` (which works with `Console`, too).  

Signatures:
```CSharp
StringBuilder.AppendSmart("template", args...);
StringBuilder.AppendLineSmart("template", args...);

Console.Out.WriteSmart("template", args...);
Console.Out.WriteLineSmart("template", args...);
```
