# How Do I Use SmartFormat?







`Smart.Format` is a full replacement for `String.Format`.  Therefore, it can be used in place of `String.Format` in your existing code.

If you aren't familiar with `String.Format`, here is the run-down:

`String.Format` is a function that converts data into text, based on a template.  It inputs a template, followed by a list of arguments.  A simple example would be:

<pre>var message = String.Format("My name is {0} and I am {1} years old.", user.Name, user.Age);</pre>
This would result in `"My name is Scott and I am 28 years old."`.

In this example, the template contains 2 placeholders: `{0}` and `{1}`.  The `{0}` refers to the first argument, `user.Name`, and the `{1}` refers to the second argument, `user.Age`.

To use **SmartFormat**, you could follow the exact same syntax:

<pre>var message = Smart.Format("My name is {0} and I am {1} years old.", user.Name, user.Age);</pre>

However, `SmartFormat` supports named placeholders, so you could write:
<pre>var message = Smart.Format("My name is {Name} and I am {Age} years old.", user);</pre>
