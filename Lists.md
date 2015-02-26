The `ListFormatter` repeats the contents of an array (or any `IEnumerable`).

#### Syntax
> { **IEnumerable** : *alias* : **repeated template** | **spacer** | *finalSpacer* }

| IEnumerable | *alias* | repeated template | spacer | *finalSpacer* |
|-------|-------|------------|----------|---------------|
| Any `IEnumerable` | optional: *list* or *l* | required | required | *optional* |


#### Examples

```c#
var character = new { Name = "Count von Count", Items = new[] {"one", "two", "three"} }

Smart.Format("{Name} says: {Items:{} ah ah ah|, }", character)
//Count von Count says: one ah ah ah, two ah ah ah, three ah ah ah

Smart.Format("{Name} says: {Items:{} ah ah ah|, |, and, finally, }", character)
//Count von Count says: one ah ah ah, two ah ah ah, and, finally, three ah ah ah
```
