## Named placeholders
*String.Format* references all args by index:  
`String.Format("{0} {1}", person.FirstName, person.LastName)`  

*Smart.Format* takes this a step further, and lets you use named placeholders instead:  
`Smart.Format("{FirstName} {LastName}", person)`  
In fact, *Smart.Format* supports certain kinds of expressions:  
`Smart.Format("{FirstName.ToUpper} {LastName.ToLower}", person)`  

## Types of Expressions

| Data type  | What does it evaluate?                       | Examples |
| ---------- | -------------------------------------------- | -------- |
| Any object | Properties, Fields, or parameterless methods | `Smart.Format("{Prop}", new{ Prop = 999 })` |
| Dictionary | Keys                                         | `Smart.Format("{SomeKey}", new Dictionary<string, object>(){ { "SomeKey", 999 } } )` |
| Dynamics   | Works just like Dictionary                   | `Smart.Format("{Prop}", (dynamic)(new { Prop = 999 }))` |
| XML        | Finds child elements by name                 | `Smart.Format("{NodeName}", someXElement)` |
| Default    | Looks up arguments by index                  | `Smart.Format("{0}", 999)` |


## Nesting
