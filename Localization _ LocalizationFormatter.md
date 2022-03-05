The `LocalizationFormatter` localizes *literals* and *placeholders*.

### Syntax Details

> { **:L** ( *lang* ) **: literal** }

| Any value | *:formatter-name* | *(lang)* | *literal* |
|--------|-----------|--------|----------|
| Any value | "L" | *language code* | the literal to localize |

> { **Any value** **: L** *(lang)* **: { *placeholder* }** }

| Any value | *:formatter-name* | *(lang)* | *placeholder* |
|--------|-----------|--------|----------|
| Any value | "L" | *language code* | the nested placeholder |

### Configuration in `SmartSettings.Localization`
> `ILocalizationProvider? LocalizationProvider`: default is `null`. <br/>
> Can be set to the standard `LocalizationProvider`, which handles `resx` resource files.


### Features
  *  The standard `LocalizationProvider`, handles `resx` resource files. A fallback culture can be set. It will be used, in case no item for a certain culture could be found in any of the resources. `LocalizationProvider` can search an unlimited number of resoures.
  * All `IFormatter`s can also make use of localization, if needed.
  * Issues with localization throw a `LocalizationFormattingException`, which is derived from `FormattingException`.

### Examples

The culture-specific results shown here are included in embedded resource files, which are omitted for brevity. Full source code: see *LocalizationFormatterTests*.

#### Localize pure literals into Spanish:
```CSharp
// "WeTranslateText" and its translations
// are entries in the resource file

// culture supplied as a format option
Smart.Format(culture, "{:L(es):WeTranslateText}");

// culture supplied as an argument to the formatter
var culture = CultureInfo.GetCultureInfo("es");
Smart.Format(culture, "{:L:WeTranslateText}");

// outputs for both: "Traducimos el texto"
```
#### Localized strings may contain placeholders
```CSharp
// "has {:#,#} inhabitants}" and its translations
// are entries in the resource file

Smart.Format("{0} {1:L(en):has {:#,#} inhabitants}", "X-City", 8900000);
// outputs: "X-City has 8,900,000 inhabitants"

Smart.Format("{0} {1:L(es):has {:#,#} inhabitants}", "X-City", 8900000);
// outputs: "X-City tiene 8.900.000 habitantes"
```
#### Use Localization together with other formatters
By example of *pluralization*
```CSharp
// "{} item", "{} items" and its translations
// are entries in the resource file

Smart.Format("{0:plural:{:L(en):{} item}|{:L(en):{} items}}", 0);
// outputs for English: 0 items

Smart.Format("{0:plural:{:L(fr):{} item}|{:L(fr):{} items}}", 0);
// outputs for French: 0 élément

Smart.Format("{0:plural:{:L(fr):{} item}|{:L(fr):{} items}}", 200);
// outputs for French: 200 éléments
```
