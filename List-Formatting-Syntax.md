The `ListFormatter` easily outputs the contents of an array (or any object that implements IEnumerable).

#### Syntax
`{[propertyName]:[format]|[separatorString]|[finalSeparatorString]}`  
The Pipe `|`character is used to separate the parameters.  
Note the colon `:`after the property name that triggers the list formatting extension.  
#### Syntax parts
`[propertyName]` is the placeholder for the property that should be used.  
This follows the usual property logic as documented in [named arguments](Home#named-arguments).  
`format` is the format to be applied to every item of the collection.
This parameter is option
`[separatorString]` is the separator that is used between all but the last items.  
`[finalSeparatorString]` is the separator that is used only to separate the last item from the rest of the collection.  
The final separator is an optional parameter.

#### Examples:

    var character = new Character{Name = "Count von Count", Items = new[] {"one", "two", "three"}}
    
    Smart.Format("{Items:| ah ah ah, }", character) 							//one ah ah ah, two ah ah ah, three ah ah ah
    Smart.Format("{Name} says: {Items:| ah ah ah, }", character) 				//Count von Count says: one ah ah ah, two ah ah ah, three ah ah ah
    Smart.Format("{Name} says: {Items:| ah ah ah, | and finaly}", character) 	//Count von Count says: one ah ah ah, two ah ah ah and finaly three ah ah ah