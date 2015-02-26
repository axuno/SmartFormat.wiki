The `ChooseFormatter` lets you add simple logic to your templates.  
### Examples
```c#
Smart.Format("{0:choose(1,2,3):one|two|three|other}", number)
Smart.Format("{0:choose(Male,Female):his|her|their}", genderEnum)
Smart.Format("{0:choose(null): N/A | {} }", valueOrNull)
```

### Syntax Details
> { **Any Value** **: choose(*1,2,3*) :** choice 1 | 2 | 3 *| default* }

| Any Value | choose | (1,2,3) | choice 1 .. 2 .. 3 | *default* |
| --------- | ------ | ----- | -------- | -------- | --------- |
| Any value | "choose" or "c" | comma-separated list of values | result if value is 1 .. 2 .. 3 | optional |

* The value can be anything.  It will be converted to string, and then matched against the values.  This works great for numbers, strings, and enums:  
  `Smart.Format("{0:choose(1,Male,hello):one|man|{} world}", 1, Gender.Male, "hello" )` 
* `null` is supported too: `{0:choose(null): NULL | NOT NULL }`
