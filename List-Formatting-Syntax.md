# List Formatting Syntax
The `ListFormatter` easily outputs the contents of an array (or any object that implements IEnumerable).

#### Syntax
`{[propertyName]:|[separatorString]|[finalSeparatorString]}`  
The Pipe `|`character is used to separate the parameters.  
Note the colon `:`after the property name that triggers the list formatting extension.  
#### Syntax parts
`[propertyName]` is the placeholder for the property that should be used.  
This follows the usual property logic as documented in [named arguments](https://github.com/scottrippey/SmartFormat.NET/wiki#named-arguments).  
`[separatorString]` is the separator that is used between all but the last items.  
`[finalSeparatorString]` is the separator that is used only to separate the last item from the rest of the collection.  
The final separator is an optional parameter.

#### Examples:

    var character = new Character{Name = "Count von Count", Items = new[] {"one", "two", "three"}}
    
    Smart.Format("{Items:| hahaha, }", character) 							//one hahaha, two hahaha, three hahaha
    Smart.Format("{Name} says: {Items:| hahaha, }", character) 				//Count von Count says: one hahaha, two hahaha, three hahaha
    Smart.Format("{Name} says: {Items:| hahaha, | and finaly}", character) 	//Count von Count says: one hahaha, two hahaha and finaly three hahaha