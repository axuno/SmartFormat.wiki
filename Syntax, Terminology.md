## General Template Syntax

> Literal text { *selector(s)* [, *align* ] [: *name*(*options*) ] [: *format* ] }  

Parts within square braces `[` and `]` are optional.

Latest Changes


### Usage:  

```Csharp
var data = new { Item = 9 };
Smart.Format("There are {Item,7:default:000} items", data);
// Outputs: "There are     009 items"
```
* *placeholder* is everything between `{` and `}` curly braces.
* *selector(s)* is `Item`, which evaluates `data.Item` and gives us `9`. Selectors can be concatenated with a dot `.` operator between them ("dot notation").
* *align* is `7`, which causes the output to be padded with 4 extra `FormatterSettings.AlignmentFillCharacter`s, which defaults to blank.
* *name* is `"default"`, which explicitly uses the `DefaultFormatter`.  If omitted, a matching formatter flagged with `CanAutoDetect=true` will be chosen implicitly.
* *format* is `"000"`, which causes the number `9` to be padded with zeros.
* *options* are used as arguments to a format extension.  *options* may be surrounded by paranthesis or by colons. See the example below.

### Examples
It's as simple as:
```Csharp
using SmartFormat;
Smart.Format("{0} {1}", "Hello", "World") 
// outputs "Hello World"
Smart.Format("{h} {w}", new{ h = "Hello", w = "World" }) 
// outputs "Hello World"

// More than 1 selector
Smart.Format("{0.ToUpper} {1.ToLower}", "Hello", "World") 
// outputs "HELLO world"
```
Using *options* with and without paranthesis as arguments to the `PluralLocalizationFormatter`:
```Csharp
Smart.Format("{0:plural(en):zero|one|many}", 1);
// same as:
Smart.Format("{0:plural:en:zero|one|many}", 1);
// outputs "one"
```

## Output a List Element

> Literal text { *selector[n]* }

or

> Literal text { *selector.n* }

Example:

```Csharp
var data = new {Numbers = new List<int>{0,1,2,3};
Smart.Format("Numbers[1]", data);
Smart.Format("Numbers.1", data);
// both output "1"
```

* *placeholder* is everything between `{` and `}` curly braces.
* *selector* is `Number`, which evaluates `data.Number`
* *operator*s are either `[` `]` or `.` to access an item in the list, where 1 for "n" is the list index.

## Nullable Notation

Nullable notation syntax is equivalent to C# `Nullable<T>`.
Use it in the format string, whenever a *selector* may be `null`. By default `null` will output `string.Empty`.

> Literal text { *selector?.selector* }

If any of the *selector*s is `null`, the *placeholder* is evaluated as `null`.

> Literal text { *selector?[n]* }

If the *selector* is `null`, the *placeholder* is evaluated as `null`.

#### Examples:

```Csharp
public class Person
{ 	
    public string? Name {get; set;}
    public DateTime? Birthday {get; set;}
}
```

##### *With* nullable notation in the format string:
```Csharp
var data = new Person { Name = "Joe", Birthday = new DateTime(2000, 6, 30) };
Smart.Format("Name: {Name?.ToUpper} - Birthday: {Birthday?.Date:yyyy-MM-dd}", data);
// Outputs: "Name: JOE - Birthday: 2000-06-30"

data = new Person { Name = null, Birthday = null };
Smart.Format("Name: {Name?.ToUpper} - Birthday: {Birthday?.Date:yyyy-MM-dd}", data);
// Outputs: "Name:  - Birthday:"

// Or nicer by using the IsNullFormatter:
Smart.Format("Name: {Name?.ToUpper:isnull:n/a|{}} - Birthday: {Birthday?.Date:isnull:n/a|{:yyyy-MM-dd}}", data)
// Outputs: "Name: n/a - Birthday: n/a"
```

##### *Without* nullable notation in the format string:
```Csharp
Smart.Format("Name: {Name.ToUpper} - Birthday: {Birthday.Date:yyyy-MM-dd}", data);
// Throws a FormattingException
// Name: {Name.ToUpper} 
// ------------^
```
