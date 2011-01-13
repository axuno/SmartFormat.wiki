# What is SmartFormat?

**SmartFormat** is a **string composition** library written in [[C# (.NET 3.5)|Project Information]] that allows you to easily compose **natural-language text** from data:
```c#
    var result = Smart.Format("{Name} is {Age} {Age:year|years} old and {Sex:he|she} knows {Friends} {Friends:person|people}.", user);
    // Result: "Scott is 28 years old and he knows 2 people." or "Jennie is 1 year old and she knows 1 person."
```

**SmartFormat** has an emphasis on the usage of **proper grammar** throughout an application.  For example, phrases like "There *are* 1 item*s* remaining" are common in applications, due to the tedious nature of conditional formatting.  However, with **SmartFormat**, proper grammar can be achieved very easily:
```c#
    var result = Smart.Format("There {0:is|are} {0} {0:item|items} remaining", items.Count);
    // Result: "There is 1 item remaining" or "There are 2 items remaining"
```

It boasts numerous features, including **named placeholders** and **conditional formatting**.  It has great **extensibility**, so additional features can be [[added very easily|Plugins]].  It is lightweight, efficient, and has [[amazing performance|Performance]]!

## What features does it have?

* **Compatibility**: `Smart.Format` is [[fully backwards-compatible|Compatibility]] with `String.Format`, and can completely replace it: <pre>  var output = Smart.Format("{0} is {1} years old and he has {2:N0} friends.", user.Name, user.Age, user.Friends.Count);</pre>


* **Named Placeholders** (Reflection): Property names can be used as placeholders.  This enhances the readability and manageability of the template. <pre>  var output = Smart.Format("{Name} is {Age} years old and he has {Friends.Count:N0} friends.", user);</pre>

* **Conditional Formatting**: Gives you the power to easily use **correct grammar** in your output.  Conditional formatting can be used to select the correct gender or plural form of any word.  This eliminates phrases like "There are 1 items remaining".  <pre>  var output = Smart.Format("{Name} is {Age} {Age:year|years} old and {Sex:he|she} has {Friends.Count} {Friends.Count:friend|friends}.", user);</pre>

This would result in `"Scott is 28 years old and he has 2 friends."` or `"Jennie is 1 year old and she has 1 friend."`.

* **Array Formatting**: Outputs collections of items using a template and joins them naturally: <pre>  Smart.Format("{Name}'s friends: {Friends:{Name}|, |, and}", user)</pre> would output `Scott's friends: Michael, Jim, Pam, and Dwight`

* **Extensibility**: **SmartFormat** uses plenty of abstraction and a **plugin model** that allows it to be easily extended to support additional features.  Reflection, Conditional Formatting, and Array Formatting are actually just built-in plugins!  Plugins are simple to create and can add a lot of functionality to your templates.  For more information, please read [[Creating Plugins|Plugins]].

* **Performance**: Even with all these features, **SmartFormat** remains [[lightweight and performs extremely well|Performance]].  Features and plugins can be added or removed at runtime, and parsing results can even be cached for ultimate performance.  At its core, `Smart.Format` performs nearly as well as `String.Format` -- creating output in mere *microseconds*.


## How do I use SmartFormat in my code?

The simple answer is: Import the `SmartFormat` namespace and call the static function `Smart.Format`, the same as you would do with `String.Format`. <pre>  var result = Smart.Format("{Name} {Age}", user);</pre>

There are also extension methods that allow an alternative syntax:<pre>  var result = "{Name} {Age}".FormatSmart(user); </pre>

For more detailed usage instructions, please read [[How Do I Use SmartFormat?|Using SmartFormat]].

Also, you can [[read more at the original article on CodeProject|http://www.codeproject.com/KB/string/Custom_Formatting.aspx]].