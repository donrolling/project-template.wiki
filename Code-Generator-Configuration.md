Location: \pcg-project-template\Tools\CodeGenerator\config.json
{
"ConnectionString": "",
"ProcessTemplateStubs": false,
"OutputDirectory": "",
"IncludeTheseTablesOnly": [],
"IncludeTheseTemplatesOnly": [],
"ExcludeTheseTables": [],
"ExcludeTheseTemplates": [],
"PostProcessScripts": [ "UpdateSQLProject.ps1" ],
"Templates": [],
"Symbols": []
}

Connection String: one of the most important values in the configuration. The code generator is currently running under the assumption that we are doing database-first development.

ProcessTemplateStubs: The classes that inherit from a BaseService or BaseRepository class are known as 'stubs' they would typically be generated only the first time that you run the generator for an entity. The purpose of the stubs is to provide a place to write your code where it won't be intermingled with base class functionality. This 'stub' code won't get overwritten by the post-processing scripts if you set ProcessTemplateStubs to false.

OutputDirectory: The disk location to which the generated file will be copied as they are created.

IncludeTheseTablesOnly: When this value is set, the only tables that will be processed are the ones whose names appear here. The schema name is not necessary.

IncludeTheseTemplatesOnly: When this value is set, the only templates that will be processed are the ones whose names appear here.

ExcludeTheseTables: When this value is set, the table names that appear here will not get processed.

ExcludeTheseTemplates: When this value is set, the template names that appear here will not get processed.

PostProcessScripts: An array of strings that contains the names scripts located inside of the "\pcg-project-template\Tools\CodeGenerator\Scripts" directory that will be run after the processing of the templates.

Templates: A list of the templates that will be run during template processing. Each template can have a output path relative to the OutputDirectory value.

Symbols: I have completely forgotten what this was supposed to do.