## Getting Started
Install via Nuget: `Install-Package SmartFormat.NET`  
Or, download the release manually: [Releases](https://github.com/scottrippey/SmartFormat.NET/tree/master/releases)

## Template syntax overview

> Literal text { *expression* [, *align* ] [: *name*(*options*) ] [: *format* ] }  

Example:  `Smart.Format("There are {Length,7:default:000} items", items)`  
Outputs: `"There are    099 items"`

* *expression* is `Length`, which evaluates `items.Length` and gives us `99`
* *align* is `7`, which causes the output to be padded with 4 extra spaces
* *name* is `"default"`, which explicitly uses the `DefaultFormatter`.  If omitted, the formatter will be chosen implicitly.
* *format* is `"000"`, which causes the number `99` to be padded with zeros.

