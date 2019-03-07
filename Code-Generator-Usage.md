The code generator is key to rapid development. It is included in this project so that the developer may gain the benefit of having consistent design, location and name of objects to help provide a predictable place to do work focused around a specific entity.
Important Facts

    The application resides here: \pcg-project-template\Tools
    The best way to run it is to execute this PowerShell script \pcg-project-template\Tools\generateCode.ps1
    Please see the configuration guide. It will need to be set up before usage.
    The Code Generator uses the Razor Engine to process templates.

Razor Engine

The Razor Engine provides the generator with a ubiquitous template engine. Although I have made many templates that output a variety of languages (predominantly SQL, HTML, JavaScript, C#), the engine was not designed to do this the way I'm using it.
The S Tag

You may see this pattern in the templates from time to time:
<s>@myValue</s>

The Razor Engine wants to see the @ symbol as a variable delimiter. If you need the @ symbol to be in the code (think SQL), then you may run into issues. I invented a syntax that allows the Razor Engine to ignore the @ symbol, by wrapping it in the 's' tag. This tag is meaningless and will be removed after template processing. It may be ugly, but it was a low-effort way to get around some limitations of the templating engine.
