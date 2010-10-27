# How well does Smart.Format perform?

Even with all its features, `SmartFormat` is efficient and has amazing performance.  It has several features that make it as fast as possible.

* **Fast Parser**: The parsing engine is written from scratch to maximize speed and efficiency.

* **Plugin System**: You can easily select the set of "plugins" that are used in formatting, and unused plugins can be removed.  Multiple formatters can be created, each with a specific set of plugins.  For example, if you only use the conditional formatting plugin, you can remove the Reflection plugin to increase performance.

* **FormatWithCache**: SmartFormatter even has a method called `FormatWithCache` that caches parsing results, resulting in the fastest performance possible!  Plugins can also take advantage of the cache if they need to.

* **IOutput**: SmartFormat uses a custom interface for output, meaning that the results could be directly output to a stream without creating intermediate strings.

# Performance Comparisons

## Compared to `String.Format`

Due to its caching ability, in some scenarios `Smart.Format` can actually outperform `String.Format`!  For example, a lengthy email template would benefit greatly from the `FormatWithCache` method and could easily outperform `String.Format` by about 25%.
Even without caching, the basic `Smart.Format` method takes only about 50% longer than `String.Format`.  

## Compared to other "Named Placeholder" methods

There is a collection of other "Named Placeholder" methods, available at [[]].
While these methods all have good performance, `Smart.Format` is the fastest of them all, beating Henri's method by a small fraction.
To see the results, add the following line to the Main method in the console application:
<pre>                MeasureFormatTime("SmartFormat", output, () => format.SmartFormat(o));</pre>
