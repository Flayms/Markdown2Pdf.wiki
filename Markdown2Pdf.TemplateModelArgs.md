# <a id="Markdown2Pdf_TemplateModelArgs"></a> Class TemplateModelArgs

Namespace: [Markdown2Pdf](Markdown2Pdf)  
Assembly: Markdown2Pdf.dll  

`EventArgs` containing the model for the HTML template.

```csharp
public class TemplateModelArgs : EventArgs
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EventArgs](https://learn.microsoft.com/dotnet/api/system.eventargs) ← 
[TemplateModelArgs](Markdown2Pdf.TemplateModelArgs)

#### Inherited Members

[EventArgs.Empty](https://learn.microsoft.com/dotnet/api/system.eventargs.empty), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="Markdown2Pdf_TemplateModelArgs__ctor_System_Collections_Generic_Dictionary_System_String_System_String__"></a> TemplateModelArgs\(Dictionary<string, string\>\)

`EventArgs` containing the model for the HTML template.

```csharp
public TemplateModelArgs(Dictionary<string, string> templateModel)
```

#### Parameters

`templateModel` [Dictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

The model for the HMTml template.

## Properties

### <a id="Markdown2Pdf_TemplateModelArgs_TemplateModel"></a> TemplateModel

The model for the HTML template.

```csharp
public IDictionary<string, string> TemplateModel { get; }
```

#### Property Value

 [IDictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.idictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>


