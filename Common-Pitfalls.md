## string.Format Compatibility

The section [[string.Format Compatibility]] is a "must read".

## Smart.Format vs. SmartFormatter.Format

Most of the examples in this Wiki are using "Smart.Format(...)". This is for a good reason: Smart.Format(..) automatically initializes the `SmartFormatter` with default extensions. If you're using `SmartFormatter.Format(...)` directly, then it's your job to initialize the `SmartFormatter` before. So for the beginning just leave `SmartFormatter.Format(...)` alone.

> Note: `Smart.Format(...)` is just the short version for `Smart.Default.Format(...)`.

## Error Handling

By default, SmartFormat sets `ParseErrorAction.ThrowError` for the `Parser` and `FormatErrorAction.ThrowError` for the `SmartFormatter`. 

If you change it to `Ignore`, this can lead to confusing results. It's highly recommended, to turn exceptions on at least while developing and debugging the code:
```CSharp
Smart.Default.Settings.FormatErrorAction = FormatErrorAction.ThrowError;
Smart.Default.Settings.ParseErrorAction = ParseErrorAction.ThrowError;
```

## Error Tracking

Besides throwing and ```catch```ing exceptions it is possible, to trace any formatting or parsing errors by subscribing to the corresponding `event`s. 

You can subscribe to the `SmartFormatter.OnFormattingFailure` and `Parser.OnParsingFailure` events:

```CSharp
// Smart.Default returns a SmartFormatter
var badPlaceholders = new HashSet<string>();
Smart.Default.OnFormattingFailure += (sender, args) => { badPlaceholders.Add(args.Placeholder); };

var parsingErrorText = new HashSet<string>();
Smart.Default.Parser.OnParsingFailure += (sender, args) => { parsingErrorText.Add(args.RawText); };
```
These `event`s fire no matter how `FormatErrorAction` and `ParseErrorAction` are assigned in `SmartSettings`: Opposed to exceptions, **all errors** will be reported, not only the first failure. Going this way you can decide in your code very finely grained, how to react on errors.


## Formatting Numbers, DateTime, TimeSpan, Currency etc. Culture-aware
Same as with ```string.Format``` it may be necessary to supply the ```CultureInfo``` in order to generate properly formatted output strings. Example:

```Csharp
Smart.Format(new CultureInfo("en-US"), "{0:C}", 1234) 
// Result: "$1,234.00"
```

## The Template Formatter
Keeping the following steps is important.
1. Have a formatter

```Csharp
var formatter = Smart.CreateDefaultSmartFormat();
```
2. Create a ```TemplateFormatter``` object.

```Csharp
var templates = new TemplateFormatter(formatter);
```
3. Add the ```TemplateFormatter``` to the formatter extensions

```Csharp
formatter.AddExtensions(templates);
```
4. Finally register the templates

```Csharp
templates.Register("SomeTemplate", "The template content: {variable}");
```
Why? When adding a template, it will be parsed using all registered extensions. At this stage the ```TemplateFormatter``` should already be part of the extensions. Only then it will be possible to have nested templates.

## Parameterless methods
Only parameterless instance methods of a type can be used in a placeholder, **extension methods cannot**.
