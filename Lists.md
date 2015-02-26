The `ListFormatter` repeats the contents of an array (or any `IEnumerable`).

#### Syntax
> { **IEnumerable** : *alias* : **template** | **spacer** | *finalSpacer* }

| IEnumerable | *alias* | template | spacer | *finalSpacer* |
|-------|-------|------------|----------|---------------|
| Any `IEnumerable` | optional: "list" or "l" | required | required | *optional* |

* **template** will be repeated for each item
* **spacer** will be added after each item except the last
* *finalSpacer* if supplied, will replace the very final **spacer**


#### Examples

```c#
var character = new { Name = "The Count", Items = new[] {"one", "two", "three"} }

Smart.Format("{Name} says: {Items:{} ah ah ah|, }", character)
// "The Count says: one ah ah ah, two ah ah ah, three ah ah ah"

Smart.Format("{Name} says: {Items:{} ah ah ah|, |, and, finally, }", character)
// "The Count says: one ah ah ah, two ah ah ah, and, finally, three ah ah ah"
```
