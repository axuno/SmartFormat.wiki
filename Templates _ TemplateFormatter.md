*TemplateFormatter* allows you to register reusable templates which contain literal text and placeholders, and include the templates by their name.

### Syntax Details

> { **Any Value** **: template(*option*)** }

or

> **{ Any Value : template : *option* }**

| Value | *formatter name* | option |
|-------|-------|------------|----------|---------------|
| Any value  | "template" | name of the template to use | 

### Configuration:
> `void Register(string templateName, string template)`: Register a template with its name
> 
> `public bool Remove(string templateName)`: Remove a template by its name
>
> `public void Clear()`: Clear all templates


### How to Use The TemplateFormatter

When adding a template, it will be parsed immediately.

Best practice step by step:

##### 1. Have a formatter

```Csharp
var formatter = Smart.CreateDefaultSmartFormat();
```
##### 2. Create a `TemplateFormatter` object.

```Csharp
var templates = new TemplateFormatter(formatter);
```
##### 3. Add the `TemplateFormatter` to the formatter extensions

```Csharp
formatter.AddExtensions(templates);
```
##### 4. Finally register the templates

```Csharp
templates.Register("SomeTemplate", "The template content: {variable}");
```

### Registering Templates
```CSharp
var smart = Smart.CreateDefaultSmartFormat();
var templates = new TemplateFormatter(smart);
smart.AddExtensions(templates);

templates.Register("firstLast", "{First} {Last}");
templates.Register("lastFirst", "{Last}, {First}");
templates.Register("FIRST", "{First.ToUpper}");
templates.Register("last", "{Last.ToLower}");
templates.Register("NESTED", "{:template(FIRST)} {:template(last)}");
```

### Using Registered Templates

```CSharp
var user = new {First = "First", Last = "Last"};
smart.Format("{:template(firstLast)}", user);
// Uses the "{First} {Last}" template
smart.Format("{:template(NESTED)}", user);
// Uses the "{:template(FIRST)} {:template(last)}" template,
// which will then render "{First.ToUpper} {Last.ToLower}"
```

