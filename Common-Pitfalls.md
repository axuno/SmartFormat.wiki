### Smart.Format vs. SmartFormatter.Format
Most of the examples in this Wiki are using "Smart.Format(...)". This is for a good reason: Smart.Format() automatically initializes the SmartFormatter with default extensions. If you're using SmartFormatter.Format() directly, then it's your job to initialize. So for the beginning just leave SmartFormatter.Format() alone.

### Error Handling
By default, SmartFormat sets ```ErrorAction``` for formatter and parser to ```ErrorAction.Ignore```. This can lead to confusing results. It's highly recommended, to turn exceptions on while developing and debugging the code:
```C#
Smart.Default.ErrorAction = ErrorAction.ThrowError;
Smart.Default.Parser.ErrorAction = ErrorAction.ThrowError;
```

### Error Tracking
Besides throwing exceptions it is possible, to trace any formatting or parsing errors by subscribing to the corresponding events:
```C#
var badPlaceholders = new HashSet<string>();
Smart.Default.OnFormattingFailure += (sender, args) => { badPlaceholders.Add(args.Placeholder); };

var parsingErrorText = new HashSet<string>();
Smart.Default.Parser.OnParsingFailure += (sender, args) => { parsingErrorText.Add(args.RawText); };
```
These events fire no matter how ```ErrorAction``` of the formatter or parser are set. Opposed to exceptions, **all errors** will be reported, not only the first failure. Going this way you can decide in your code more fine grained, how to deal with errors.

