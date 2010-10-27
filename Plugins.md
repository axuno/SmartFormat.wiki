# How Do I Write A Plugin?

First of all, there are 2 types of plugins: _Source plugins_ and _Formatter plugins_.
Source plugins are applied to the selector strings of a placeholder, and Formatter plugins are applied to the format strings of a placeholder.  If you are unfamiliar with this terminology, see [format string terminology](format string terminology).

Let's create a Formatter plugin.  This plugin will override the formatting of boolean values, so that instead of outputting `"True"` or `"False"`, they will output `"Yes"` or `"No"`.

To begin, let's create a class that implements `IFormatterPlugin`.
<pre>public class BooleanFormatterPlugin : IFormatterPlugin
{
    public void EvaluateFormat(SmartFormatter formatter, object[] args, object current, Format format, ref bool handled, IOutput output)
    {
    }
}</pre>

First, we need to check if the current object being formatted is a `boolean`.  If it isn't, we just `return;` and that's it.
<pre>        if (!current is bool) return; </pre>
Next, we will determine our output:
<pre>        string outputText;
        if ((bool)current == true)
        {
            outputText = "Yes";
        }
        else
        {
            outputText = "No";
        }
</pre>
Lastly, we write the output to the result, and set the `handled` flag:
<pre>        output.Write(outputText);
        handled = true;
</pre>
Setting the `handled` flag is always necessary for each plugin, because it prevents the remaining plugins from outputting the same object.

Here's the completed code:
<pre>
public class BooleanFormatterPlugin : IFormatterPlugin
{
    public void EvaluateFormat(SmartFormatter formatter, object[] args, object current, Format format, ref bool handled, IOutput output)
    {
        if (!current is bool) return; 
        string outputText;
        if ((bool)current == true)
        {
            outputText = "Yes";
        }
        else
        {
            outputText = "No";
        }
        output.Write(outputText);
        handled = true;
    }
}
</pre>
Obviously, this example could be simplified to about 3 lines of code, but it's easier to understand the long-hand version.

Finally, to use the plugin, you need to add the plugin to your formatter.
Here's an example of how to do that:
<pre> public void Test_BooleanFormatterPlugin()
{
    // Add the plugin to the default formatter:
    Smart.Default.AddFormatterPlugins(new BooleanFormatterPlugin());

    // Let's try it out:
    var format = "Arg0: {0}, Arg1: {1}, Arg2: {2:this format is ignored}";
    var args = new object[]{ "Zero", true, false };
    var expected = "Arg0: Zero, Arg1: Yes, Arg2: No";
    var actual = Smart.Format(format, args);
    
    Assert.AreEqual(expected, actual);
}
</pre>

That's all there is to a simple plugin!

This simple example doesn't make use of the `format` parameter, so in the example the text `"this format is ignored"` doesn't do anything.  To enhance the plugin, we could analyze the `format` parameter to get alternate "Yes" and "No" text.

For now, I will leave that as an exercise to the reader!