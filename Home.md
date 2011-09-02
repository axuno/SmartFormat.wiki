# What is SmartFormat?

**SmartFormat** is a **string composition** library written in [[C# (.NET 3.5)|Project Information]] that allows you to easily compose **natural-language text** from data:
```c#
    var result = Smart.Format("{Name} is {Age} {Age:year|years} old and {Gender:he|she} knows {Friends.Count} {Friends.Count:person|people}.", user);
    // Result: "Scott is 28 years old and he knows 2 people." or "Jennie is 1 year old and she knows 1 person."
```

**SmartFormat** makes it very easy to achieve internationalization (I18N) in your application, while easily maintaining **proper grammar** for all kinds of phrases.  Phrases that contain "grammatical numbers" are normally very difficult to localize due to the wide range of language rules.  Therefore, it is quite common to see ugly phrases such as "There *are* 1 item*(s)* remaining".  
However, with **SmartFormat**, proper grammar can be achieved very easily:
```c#
    var result = Smart.Format("There {0:is|are} {0} {0:item|items} remaining", items.Count);
    // Result: "There is 1 item remaining" or "There are 2 items remaining"
```
**SmartFormat** includes dozens of "plural rules" for many common languages, and new rules can also be easily defined.  But it has much more to offer!

It boasts numerous features, including **named placeholders** and **conditional formatting**.  It has great **extensibility**, so additional features can be [[added very easily|Plugins]].  It is lightweight, efficient, and has [[amazing performance|Performance]]!

## What features does it have?

* **Compatibility**: `Smart.Format` contains [[a superset of the syntax supported|Compatibility]] by `String.Format`, and can completely replace it: <pre>  var output = Smart.Format("{0} is {1} years old and he has {2:N0} friends.", user.Name, user.Age, user.Friends.Count);</pre>


* **Named Placeholders** (Reflection): Property names can be used as placeholders.  This enhances the readability and manageability of the template. <pre>  var output = Smart.Format("{Name} is {Age} years old and he has {Friends.Count:N0} friends.", user);</pre>

* **Plural Localization** (Grammatical Numbers): Gives you the power to easily use **correct grammar** in your application. Plural rules are defined for dozens of languages, and can be added very easily.  This eliminates phrases like "There are 1 items remaining".  <pre>  var output = Smart.Format("{Name} is {Age} {Age:year|years} old and {Gender:he|she} has {Friends.Count} {Friends.Count:friend|friends}.", user);</pre>

This would result in `"Scott is 28 years old and he has 2 friends."` or `"Jennie is 1 year old and she has 1 friend."`.

* **List Formatting**: Outputs collections of items using a template and joins them naturally: <pre>  Smart.Format("{Name}'s friends: {Friends:{Name}|, |, and}", user)</pre> would output `Scott's friends: Michael, Jim, Pam, and Dwight`

* **Extensibility**: **SmartFormat** uses plenty of abstraction and has an **extension model** that allows it to be easily extended to support additional features.  Reflection, Conditional Formatting, and List Formatting are actually just built-in extensions!  Extensions are simple to create and can add a lot of functionality to your templates.  For more information, please read [[Creating Extensions|Extensions]].

* **Performance**: Even with all these features, **SmartFormat** remains [[lightweight and performs extremely well|Performance]].  Features and extensions can be added or removed at runtime, and parsing results can even be cached for ultimate performance.  At its core, `Smart.Format` performs nearly as well as `String.Format` -- creating output in mere *microseconds*.


## How do I use SmartFormat in my code?

The simple answer is: Import the `SmartFormat` namespace and call the static function `Smart.Format`, the same as you would do with `String.Format`. <pre>  var result = Smart.Format("{Name} {Age}", user);</pre>

There are also extension methods that allow an alternative syntax:<pre>  var result = "{Name} {Age}".FormatSmart(user); </pre>

For more detailed usage instructions, please read [[How Do I Use SmartFormat?|Using SmartFormat]].

Also, you can [[read more at the original article on CodeProject|http://www.codeproject.com/KB/string/Custom_Formatting.aspx]].