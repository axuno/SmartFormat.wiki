The `ListFormatter` repeats the contents of any ```IEnumerable```, e.g. an Array.

#### Example

```c#
var items = new[] { "one", "two", "three" };
// important: do not use only "items" as the parameter
var result = Smart.Format("{0:list:{}|, |, and }", new object[] { items }); 
// Outputs: "one, two, and three"
```

#### Syntax details
> { **IEnumerable** *: alias* : **template** | **spacer** *| finalSpacer* }

| IEnumerable | *alias* | template | spacer | *finalSpacer* |
|-------|-------|------------|----------|---------------|
| Any `IEnumerable` | "list" or "l" or implicit | required | required | *optional* |

* **template** will be repeated for each item
* **spacer** will be added after each item except the last
* *finalSpacer* if supplied, will replace the very final **spacer**


