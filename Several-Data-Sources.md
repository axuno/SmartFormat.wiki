Like with ```string.Format``` it is possible to use several data sources as parameters to SmartFormat. The conecept however is a bit different:
```C#
var dict1 = new Dictionary<string, string>() { {"Name", "John"} };
var dict2 = new Dictionary<string, string>() { { "City", "Washington" } };
var result = Smart.Format("First dictionary: {0:{Name}}, second dictionary: {1:{City}}", dict1, dict2);
// Outputs: "First dictionary: John, second dictionary: Washington"
```
In the same manner other types than Dictionaries can be used as data sources.
