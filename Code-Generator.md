Whilst not strictly needed, the code generator allows for more performant, compact code. For example the default Android templates include all of the necessary code to ensure that full linking can be used, significantly reducing the size of the application.

The code generator has two distinct modes of operation:

* Specification file generation
* Code generation

The specification file is a Json file which tells the code generator which classes/properties/methods and events are to have code generated for them. The specification file can be automatically generated for a specified assembly, so all the user has to do is edit this file and then re-use it with the code generator.

Code generation takes a specification file and generate the relevant code. To provide for flexible code generation **handlebars** is used for the code generation templates.

The commands currently available are:

~~~~
Birch.Generator:
  Creates MVU code for an assembly.

Usage:
  Birch.Generator [options] [command]

Options:
  --version         Show version information
  -?, -h, --help    Show help and usage information

Commands:
  code             Generate code from a specification file and an assembly
  specification    Generate a sample specification file from an assembly
~~~~

Code generation options:

~~~~
code:
  Generate code from a specification file and an assembly

Usage:
  Birch.Generator code [options]

Options:
  --a, --assembly <assembly> (REQUIRED)    The source assembly
  --o, --output <output>                   The optional output file
  --s, --specification <specification>     The specification file path
  -?, -h, --help                           Show help and usage information
~~~~



Specification generation options:
~~~~
specification:
  Generate a sample specification file from an assembly

Usage:
  Birch.Generator specification [options]

Options:
  --a, --assembly <assembly> (REQUIRED)    The source assembly
  --o, --output <output>                   The optional output file
  --t, --typeFilter <typeFilter>           The optional type filter e.g. 'typeDefinition.FullName.Contains(".Widget")'
                                           to only include types that have .Widget in its full type name.
  --m, --methodFilter <methodFilter>       The optional method filter e.g. 'method.Name.StartsWith("On")'
  --te, --templateExport <Embed|File>      The way in which templates are exported, either 'Embed' or 'File'.
  --templates <templates>                  The default platform templates to be included in the specification file:
                                           Android,iOS or XamarinForms.
  -?, -h, --help                           Show help and usage information
~~~~

Sample handlebars template file

~~~~
    {{! Template expects content to be defined by a ExtensionMethodModel instance}}
    public static partial class Primitives
    {
        public static AndroidViewGroup<{{Type}}> {{Name}}(IEnumerable<IPrimitive> children,{{#each Arguments}}{{Type}} {{argumentCase Name}}{{#if DefaultValue}}={{DefaultValue}}{{/if}}, {{/each}}Dimensions dimensions=default,int?id=default)
        {
            if (Components.Primitives.NeverInclude)   
            {
                var instance = new {{Type}}(default);
            }

            var control = ViewGroup<{{Type}}>(children,(dimensions) => new {{Type}}.LayoutParams(dimensions.Width, dimensions.Height), dimensions, id);
            {{#each Arguments}}
            control.{{Name}}({{argumentCase name}});
            {{/each}}
            return control;
        }    
    }

    {{! For each attribute, write out the attributes content}}
    {{#each Attributes}}
    {{> (lookup Template) }}
    {{/each}}

    {{! For each event, write out the event content}}
    {{#each Events}}
    {{> (lookup Template) }}
    {{/each}}

    {{! For each method, write out the method content}}
    {{#each Methods}}
    {{> (lookup Template) }}
    {{/each}}
~~~~

Sample specification file (part):

~~~~
{
  "configuration": {
    "namespace": "Birch.Views",
    "templates": [
      {
        "name": "main",
        "type": "Basic",
        "source": "File",
        "path": "Templates\\main.hbs"
      },
      {
        "name": "layout",
        "type": "Partial",
        "source": "File",
        "path": "Styles\\Extension\\Templates\\androidLayout.hbs"
      },
      {
        "name": "extension",
        "type": "Partial",
        "source": "File",
        "path": "Styles\\Extension\\Templates\\extension.hbs"
      },
      {
        "name": "attributeByReflection",
        "source": "File",
        "type": "Partial",
        "path": "Styles\\Extension\\Templates\\attributeByReflection.hbs"
      },
      {
        "name": "eventByReflection",
        "source": "File",
        "type": "Partial",
        "path": "Styles\\Extension\\Templates\\eventByReflection.hbs"
      },
      {
        "name": "methodByReflection",
        "source": "File",
        "type": "Partial",
        "path": "Styles\\Extension\\Templates\\methodByReflection.hbs"
      }
    ],
    "rootTemplate": "main",
    "defaultOutputType": "Extension",
    "outputTypes": [
      {
        "name": "Extension",
        "type": "Birch.Generator.Styles.Extension.ModelFactory",
        "assembly": "Birch.Generator, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
      }
    ]
  },
  "types": [
    {
      "type": "Android.Widget.GridLayout",
      "output": {
        "methodArguments": [],
        "methodName": "GridLayout",
        "generationType": "Extension",
	"template" : "layout"
      },
      "properties": [
        {
          "source": "AlignmentMode"
        },
        {
          "source": "ColumnCount"
        },
        {
          "source": "ColumnOrderPreserved"
        },
        {
          "source": "Orientation"
        },
        {
          "source": "RowCount",
          "isCollection": false
        },

~~~~

Sample specification and template files for the core native Android controls and Xamarin Forms are provided in the solution.
