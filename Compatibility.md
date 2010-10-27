# Is Smart.Format compatible with String.Format?

Absolutely.  The core of `Smart.Format` supports **all** the features of `String.Format`.  
You can read about the standard features of `String.Format` [[at Microsoft's Composite Formatting reference page.|http://msdn.microsoft.com/en-us/library/txafckwd.aspx]].  The main features are:

* **Numbered Placeholders**: Numbers correspond to the argument index: <pre>var result = Smart.Format("{0} {1}", "Hello", "World"); // result: "Hello World"</pre>

* **Item Formats**: Determines how to format items, such as numbers and dates: <pre>var result = Smart.Format("{0:N3} | {1:MMMM, yyyy}", 5.5, new DateTime(2010,3,4)); // result: "5.500 | March, 2010"

* **Alignment**: Inserts spaces before or after the item, aligning it with other items: <pre>var result = Smart.Format("|{0,-10}|{1,10}|", "Left", "Right"); // result: "|Left      |     Right|"

* **Brace Escaping**: Escape braces using double-braces: <pre>var result = Smart.Format("{{0}} {{{0}}} {{}}", "Zero"); // result: "{0} {Zero} {}"

* **Localization**: `Smart.Format` uses the current culture info for formatting, but also has an overload that allows you to provide your own `IFormatProvider` for localization.