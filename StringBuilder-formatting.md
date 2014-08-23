SmartFormat also extends StringBuilder to allow for enhanced formatting options.

```c#
var builder = new StringBuilder();

builder.AppendSmart("Name: {FirstName} {LastName} \n", 
                    new { FirstName = "bob", LastName = "builder" });
```
