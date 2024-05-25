# <a id="Markdown2Pdf_Services_InlineOptionsParser"></a> Class InlineOptionsParser

Namespace: [Markdown2Pdf.Services](Markdown2Pdf.Services)  
Assembly: Markdown2Pdf.dll  

Parser for YAML front matter blocks within markdown files.

```csharp
public class InlineOptionsParser
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InlineOptionsParser](Markdown2Pdf.Services.InlineOptionsParser)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="Markdown2Pdf_Services_InlineOptionsParser_ParseYamlFrontMatter_System_String_"></a> ParseYamlFrontMatter\(string\)

Parses the YAML front matter block at the beginning of the given markdown file.

```csharp
public static Markdown2PdfOptions ParseYamlFrontMatter(string markdownFilePath)
```

#### Parameters

`markdownFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

The path to the markdown file.

#### Returns

 [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

The parsed `Markdown2PdfOptions` from the markdown file.

#### Exceptions

 [Exception](https://learn.microsoft.com/dotnet/api/system.exception)


