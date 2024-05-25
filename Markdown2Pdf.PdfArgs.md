# <a id="Markdown2Pdf_PdfArgs"></a> Class PdfArgs

Namespace: [Markdown2Pdf](Markdown2Pdf)  
Assembly: Markdown2Pdf.dll  

`EventArgs` containing the path to the temporary PDF file.

```csharp
public class PdfArgs : EventArgs
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EventArgs](https://learn.microsoft.com/dotnet/api/system.eventargs) ← 
[PdfArgs](Markdown2Pdf.PdfArgs)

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

### <a id="Markdown2Pdf_PdfArgs__ctor_System_String_"></a> PdfArgs\(string\)

`EventArgs` containing the path to the temporary PDF file.

```csharp
public PdfArgs(string pdfPath)
```

#### Parameters

`pdfPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the temporary PDF.

## Properties

### <a id="Markdown2Pdf_PdfArgs_PdfPath"></a> PdfPath

Path to the temporary PDF.

```csharp
public string PdfPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)


