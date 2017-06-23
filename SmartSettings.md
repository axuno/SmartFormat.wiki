```SmartSettings``` contain the following properties:

* ```ConvertCharacterStringLiterals``` - see description in chapter [[Character Literals in Format Strings]]
* ```FormatErrorAction```: The way to control how the formatter should deal with errors. The property ```ErrorAction``` of class ```SmartFormatter``` is depreciated. The same applies for the CTOR with an ```ErrorAction``` argument.
* ```ParseErrorAction```: The way to control how the parser should deal with errors. The property ```ErrorAction``` of class ```Parser``` is depreciated. The same applies for the CTOR with an ```ErrorAction``` argument.
* ```CaseSensitivity```: Determines whether placeholders are case-sensitive or not.

```SmartSettings``` are accessible in all parsing and formatting classes. ```SmartSettings``` have the scope for each ```SmartFormatter``` instance (meaning they are not static).