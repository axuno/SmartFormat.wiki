# Format String Terminology

A **Format string** is a template that defines how the data is formatted.

Let's analyze the following example: <pre>"The user {Name} was born in {Birthday:MMMM}, is {Age:000} {Age:year|years} old, and lives in {Address.City}."</pre>

**Placeholders** are defined by `{` and `}`, so this example has 5 placeholders: `{Name}`, `{Birthday:MMMM}`, `{Age:000}`, `{Age:year|years}`, and `{Address.City}`.

**Literal text** is the area in-between placeholders: `The user `, ` was born in `, `, is `, ` `, ` old, and lives in `.

Each placeholder starts with a list of **selectors**, such as `Name` and `Birthday`.  

Selectors are separated by a period `.`, known as an **operator**, such as `Address`.`City`.

Finally, if the placeholder contains a colon `:`, the remaining text is known as the **format**.  For example, `MMMM`, `000`, and `year|years`.
Please note that there is a distinction between the entire *format string* and the placeholder's *format*.