# <a id="Markdown2Pdf_Services_TemplateFiller"></a> Class TemplateFiller

Namespace: [Markdown2Pdf.Services](Markdown2Pdf.Services)  
Assembly: Markdown2Pdf.dll  

Simple templating service.

```csharp
public class TemplateFiller
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TemplateFiller](Markdown2Pdf.Services.TemplateFiller)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="Markdown2Pdf_Services_TemplateFiller_FillTemplate_System_String_System_Collections_Generic_Dictionary_System_String_System_String__"></a> FillTemplate\(string, Dictionary<string, string\>\)

Replaces all tokens of the form <i>@(key)</i> with the given values in the <code class="paramref">model</code>.

```csharp
public static string FillTemplate(string template, Dictionary<string, string> model)
```

#### Parameters

`template` [string](https://learn.microsoft.com/dotnet/api/system.string)

The template to replace in.

`model` [Dictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

The model, containg the keys and values.

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The filled template.


