# What is SmartFormat?

**SmartFormat** is a string composition tool for .NET that allows you to easily compose natural-language text from data.

SmartFormat uses a familiar and easy to learn **template** syntax, replacing and enhancing .NET's built-in `String.Format`.  A simple example: <pre>Smart.Format("User {0} is {1} years old and he has {2} friends.", user.Name, user.Age, user.Friends.Count)</pre>
would result in `User Scott is 28 years old and he has 1 friends.`

## What features does it have?

`Smart.Format` is fully compatible with `String.Format`, but aims to replace it by boasting numerous additional features:

* **Reflection**: The above example can be rewritten <pre>Smart.Format("User {Name} is {Age} years old and he has {Friends.Count} friends.", user)</pre>

* **Conditional Formatting**: Gives you the power to easily use correct grammar in your output: <pre>Smart.Format("User {Name} is {Age} {Age:year|years} old and {Sex:he|she} has {Friends.Count} {Friends.Count:friend|friends}.", user)</pre>

* **Array Formatting**: Outputs collections of items using sub-templates and joins them naturally: <pre>Smart.Format("{Name}'s friends: {Friends:{Name}|, |, and}", user)</pre> would output `Scott's friends: Michael, Jim, Pam, and Dwight`

* **Extensibility**: SmartFormat uses a plugin model that allows it to be easily extended to support additional features.  Reflection, Conditional Formatting, and Array Formatting are actually just built-in plugins!  Plugins are simple to create and can add a lot of functionality to your templates.  For more information, please read [[How do I write a plugin?]].

* **Performance**: Even with all these features, SmartFormat remains lightweight and performs extremely well.  Features and plugins can be added or removed at runtime, and parsing results can even be cached for ultimate performance.  At its core, `Smart.Format` performs nearly as well as `String.Format` -- creating output in mere *microseconds*.



For format string information - that is, all the cool extra stuff you can do over System.String.Format - see [[http://www.codeproject.com/KB/string/Custom_Formatting.aspx]]

## How do I use SmartFormat in my code?

Please read [[How do I use SmartFormat?]].