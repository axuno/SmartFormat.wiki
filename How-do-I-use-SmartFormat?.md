`Smart.Format` is a full replacement for `String.Format`.  Therefore, it can be used in place of `String.Format` in your existing code.

If you aren't familiar with `String.Format`, here is the run-down:

`String.Format` is a function that converts data into text, based on a template.  It inputs a template, followed by a list of arguments.  A simple example would be:

<pre>var message = String.Format("Hello. My name is {0} and I am {1} years old.", "Scott", 28);
var result = "Hello. My name is Scott and I am 28 years old.";</pre>

In this example, the template contains 2 placeholders: `{0}` and `{1}`.  The `{0}` refers to the first argument, `"Scott"`, and the `{1}` refers to the second argument, `28`.

To use **SmartFormat**, you follow the exact same syntax:

<pre>var message = **Smart**.Format("Hello. My name is {0} and I am {1} years old.", "Scott", 28);
var result = "Hello. My name is Scott and I am 28 years old.";</pre>

