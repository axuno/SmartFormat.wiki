*Added in v1.5*

The `ChooseFormatter` lets you add simple logic to your templates.  

### Examples
```c#
Smart.Format("{0:choose(1,2,3):one|two|three|other}", number)
Smart.Format("{0:choose(true,false):yes|no}", boolean)
Smart.Format("{0:choose(Male,Female):his|her|their}", genderEnum)
Smart.Format("{0:choose(null): N/A | {} }", valueOrNull)
```

### Syntax Details
> { **Any Value** **: choose(*1,2,3*) :** choice 1 | 2 | 3 *| default* }

| Any Value | choose | (1,2,3) | choice 1 .. 2 .. 3 | *default* |
| --------- | ------ | ----- | -------- | -------- | --------- |
| Any value | "choose" or "c" | comma-separated list of values | output if value matches 1 .. 2 .. 3 | (optional) output if nothing matched |

* The value can be anything.  It will be converted to string, and then matched against the values.  This works great for numbers, booleans, strings, enums, and most simple types.
* `null` is supported too: `{0:choose(null): NULL | NOT NULL }`
