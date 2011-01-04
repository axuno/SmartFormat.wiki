# How Do I Use SmartFormat in my code?

The simple answer is: call the static function `Smart.Format` in the `SmartFormat` namespace.

`Smart.Format` takes a template and some arguments, and returns the formatted string:
<pre>string result = Smart.Format("{Name} {Age}", user);</pre>

There are also extension methods that allow an alternative syntax:
<pre>string result = "{Name} {Age}".FormatSmart(user); </pre>

## How do I use the included plugins?

* **Reflection**: Properties, fields, and even parameterless methods can be used as selectors for a placeholder, and selectors can be chained using dot-notation.  See  [[Reflection Syntax]].    <pre>var result = Smart.Format("{User.FirstName.ToLower} {User.LastName.ToUpper}", arg); // result: "scott RIPPEY"</pre>

* **Conditional Formatting**: One option is chosen, depending on the selected value.  Options are separated with the pipe `|` character.  If the value equals 1, the first option is chosen; otherwise the second option is chosen.  This works on many types of objects as well, including specific rules for `DateTime`, `Enum` values, and `String`.  See [[Conditional Formatting Syntax]].       <pre>var result = Smart.Format("There {0:is|are} {0} {0:item|items}", 1 or 2); // result: "There is 1 item" or "There are 2 items"</pre>

* **Array Formatting**: Uses a template to format each item in the collection, and joins the items together with a separator.  You can even use a different separator for the final item.  See [[Array Formatting Syntax]].       <pre>var result = Smart.Format("{0:N2|, } ... {1:|, |, and }", new []{ 1,2,3 }, new[]{"A","B","C"}); // result: "1, 2, 3 ... A, B, and C" </pre>


## How to change default formatting options

Internally, the static `Smart` class contains a default instance of `SmartFormatter` that does the formatting. The default instance can be accessed at `Smart.Default`.  You can use this instance to add plugins or change parsing options, or you can replace it with a new `SmartFormatter`.  Calling `Smart.Format()` is merely a shortcut for calling `Smart.Default.Format()`
