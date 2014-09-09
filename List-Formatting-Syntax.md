The `ListitemFormatter` easily outputs the contents of an array (or any object that implements IEnumerable).

#### Syntax
```c#
{[selector]:[itemFormat]|[spacer]|[finalSpacer]}
```
The Pipe `|`character is used to separate the parameters.
Note the colon `:`after the property name that triggers the list itemFormatting extension.
#### Syntax parts
`[selector]` is the placeholder for the property that should be used.
This follows the usual property logic as documented in [named arguments](Home#named-arguments).
`itemFormat` is the itemFormat to be applied to every item of the collection.
This parameter is optional
`[spacer]` is the separator that is used between all but the last items.
`[finalSpacer]` is the separator that is used only to separate the last item from the rest of the collection.
The final separator is an optional parameter.

#### Examples

```c#
    var character = new Character{ Name = "Count von Count", 
                                   Items = new[] {"one", "two", "three"} }

    Smart.Format("{Items:|}", character)
    //one two three

    Smart.Format("{Items:|,}", character)
    //one, two, three

    Smart.Format("{Items:| ah ah ah, }", character)
    //one ah ah ah, two ah ah ah, three ah ah ah

    Smart.Format("{Name} says: {Items:| ah ah ah, }", character)
    //Count von Count says: one ah ah ah, two ah ah ah, three ah ah ah

    Smart.Format("{Name} says: {Items:| ah ah ah, | and finally}", character)
    //Count von Count says: one ah ah ah, two ah ah ah and finally three ah ah ah
```

#### Advanced
Composite Formatting is allowed in the format by using nested braces.
If a nested item is detected, Composite formatting will be used.

Example:

```c#
    CustomFormat("{Sizes:{Width}x{Height}|, }", {new Size(4,3), new Size(16,9)})
    //4x3, 16x9
```

In this example, format = "{Width}x{Height}".  Notice the nested braces.