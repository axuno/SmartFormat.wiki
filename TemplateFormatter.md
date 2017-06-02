Template Formatter allows you to register reusable templates, and use them by name.

## Registering Templates
```c#
var smart = Smart.CreateDefaultSmartFormat();
var templates = new TemplateFormatter(smart);
smart.AddExtensions(templates);

templates.Register("firstLast", "{First} {Last}");
templates.Register("lastFirst", "{Last}, {First}");
templates.Register("FIRST", "{First.ToUpper}");
templates.Register("last", "{Last.ToLower}");
templates.Register("NESTED", "{:template(FIRST)} {:template(last)}");
```

## Using Registered Templates

```c#
Smart.Format("{user:template(firstLast)}", new { user })
// Uses the "{First} {Last}" template
Smart.Format("{user:template(NESTED)}", new { user ])
// Uses the "{:template(FIRST)} {:template(last)}" template,
// which will then render "{First.ToUpper} {Last.ToLower}"
```

## Alternative Syntax

The following are equivalent:  
`{user:template:FIRST}`  
`{user:template(FIRST)}`  
