# Project Information

# Language Specifics
**SmartFormat** is written purely in C# and uses the .NET 3.5 Framework.

# Compatibility with the .NET 2.0 Framework
**SmartFormat** takes advantage of several features of .NET 3.5:

1. Extension methods (in the file <code>SmartExtensions.cs</code>)
2. LINQ extension methods are used in several places (example: <code>.FirstOrDefault()</code>)
3. Automatically implemented properties (example: <code>public string Format { get; private set; }</code>)
4. Implicitly typed local variables (using <code>var</code> keyword)

The majority of these features simply provide a cleaner syntax than .NET 2.0.  

If you are familiar with both C# 2.0 and C# 3.5, it should be pretty trivial to convert this project to pure C# 2.0.  The extension methods can be removed, the LINQ methods used are very simple to reproduce, and auto-implemented properties and implicitly-typed variables can easily be refactored.  

Alternatively, the original version of this project was created in VB.NET with the .NET 2.0 framework.  Please see "Project History" below for details and download links.

# Project History
The **SmartFormat** project originally started as *CustomFormat* and was written in VB.NET with the .NET 2.0 framework.  It is still available on CodeProject: [[CustomFormat|http://www.codeproject.com/KB/string/Custom_Formatting.aspx]].

The majority of the *CustomFormat* project was ported to C# by Quentin Starin.  However, the need to reorganize and refactor the project became painfully apparent.  The core was rewritten, simplified, properly split into namespaces with a matching folder structure, and finally renamed to **SmartFormat**.