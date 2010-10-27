# Is Smart.Format compatible with String.Format?

Absolutely.  The core of `Smart.Format` supports all the following features:

* **Numbered Placeholders**: Numbers correspond to the argument index: <pre>var result = Smart.Format("{0} {1}", "Hello", "World"); // result: "Hello World"</pre>

* **Item formats**: Determines how to format the item <pre>var result = Smart.Format("{0:yyyy MM-dd}", new DateTime(2222,3,4)); // result: "2222 03-04"

* **Alignment**: Inserts spaces before or after the item, aligning it with other items: <pre>var result = Smart.Format("|{0,-10}|{1,10}|", "Left", "Right"); // result: "|Left      |     Right|"

* **Brace Escaping**: Escape braces using double-braces: <pre>var result = Smart.Format("{{0}} {{{0}}} {{}}", "Zero"); // result: "{0} {Zero} {}"

* **Localization**: `Smart.Format` uses the current culture info for formatting, but also has an overload that allows you to provide your own `IFormatProvider` for localization.