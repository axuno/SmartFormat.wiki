## SmartFormat.NET
A lightweight templating library, with an emphasis on grammar.  
**SmartFormat.NET** makes it easy for a data-driven template to have proper pluralization, gender conjugation, lists, and conditional language logic.

> **Note:** Most of the examples in this Wiki are using "Smart.Format(...)". This for a good reason: Smart.Format() automatically initializes the SmartFormatter with default extensions. If you're using SmartFormatter.Format() directly, then it's your job to initialize. So normally just leave SmartFormatter.Format() alone.

#### [[Pluralization]]
```c#
Smart.Format("You have {0} new {0:message|messages}", emails.Count)
```
#### [Gender Conjugation](Choose)
```c#
Smart.Format("{Name} commented on {Gender:his|her|their} photo", user)
```
#### [[Lists]]
```c#
Smart.Format("{Users:{Name}|, | and } liked your comment", users)
// Outputs: "Jim, Pam, Dwight and Michael liked your comment"
```
#### [[Choose]] (conditional logic)
```c#
Smart.Format("You have {Messages.Count:choose(0|1):no new messages|a new message|{} new messages}", messages)
```
#### [Named placeholders](Expressions and Nesting)
```c#
Smart.Format("{Name} from {Address.City}, {Address.State}", user)
```

#### Extra features

* Fully compatible with, and fully replaces, `String.Format`  
  `String.Format("{0} {0:N2} {1:yyyy-MM-dd}", 5, new DateTime())`  outputs the same results as  
  `Smart.Format("{0} {0:N2} {1:yyyy-MM-dd}", 5, new DateTime())`  
* Extensible plugin architecture.  **Pluralization**, **Conditionals**, **Lists**, and **Named Placeholders** are all bundled plugins.  Creating your own is easy, too.
* Pure C# library, no dependencies.  Compatible with .NET 3.5, .NET 4.0+.  
* Fast, small, lightweight.  Even with all these features, `Smart.Format` performs nearly as well as `String.Format` -- creating output in *micro*seconds.  
  It can even out-perform `String.Format`: parsing results can be cached, plugins can be disabled, output can be streamed.  It's **FAST**.
* Available via Nuget: `Install-Package SmartFormat.NET`