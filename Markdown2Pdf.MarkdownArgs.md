# <a id="Markdown2Pdf_MarkdownArgs"></a> Class MarkdownArgs

Namespace: [Markdown2Pdf](Markdown2Pdf)  
Assembly: Markdown2Pdf.dll  

`EventArgs` containing the markdown content before the HTML conversion.

```csharp
public class MarkdownArgs : EventArgs
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EventArgs](https://learn.microsoft.com/dotnet/api/system.eventargs) ← 
[MarkdownArgs](Markdown2Pdf.MarkdownArgs)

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

### <a id="Markdown2Pdf_MarkdownArgs__ctor_System_String_"></a> MarkdownArgs\(string\)

`EventArgs` containing the markdown content before the HTML conversion.

```csharp
public MarkdownArgs(string markdownContent)
```

#### Parameters

`markdownContent` [string](https://learn.microsoft.com/dotnet/api/system.string)

The current markdown content.

## Properties

### <a id="Markdown2Pdf_MarkdownArgs_MarkdownContent"></a> MarkdownContent

The current markdown content, available to be modified.

```csharp
public string MarkdownContent { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)


