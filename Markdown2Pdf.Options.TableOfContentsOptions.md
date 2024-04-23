# <a id="Markdown2Pdf_Options_TableOfContentsOptions"></a> Class TableOfContentsOptions

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options.md)  
Assembly: Markdown2Pdf.dll  

Options to create a Table of Contents for the PDF, generated from all headers. 
The TOC will be inserted into all <code>[TOC]</code>, <code>[[_TOC_]]</code> or <code>&lt;!-- toc --&gt;</code> comments within the markdown document.

```csharp
public class TableOfContentsOptions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TableOfContentsOptions](Markdown2Pdf.Options.TableOfContentsOptions.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Markdown2Pdf_Options_TableOfContentsOptions__ctor"></a> TableOfContentsOptions\(\)

```csharp
public TableOfContentsOptions()
```

## Properties

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_HasColoredLinks"></a> HasColoredLinks

Determines if the TOC links should have the default link color (instead of looking like normal text).

```csharp
public bool HasColoredLinks { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_ListStyle"></a> ListStyle

Decides which characters to use before the TOC items.

```csharp
public ListStyle ListStyle { get; set; }
```

#### Property Value

 [ListStyle](Markdown2Pdf.Options.ListStyle.md)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_MaxDepthLevel"></a> MaxDepthLevel

The maximum level of heading depth to include in the TOC 
(e.g. <code>3</code> will include headings less than or equal to <code>&lt;h3&gt;</code>).
Range: <code>1</code> to <code>6</code>.

```csharp
public int MaxDepthLevel { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_MinDepthLevel"></a> MinDepthLevel

The minimum level of heading depth to include in the TOC
(e.g. <code>1</code> will only include headings greater than or equal to <code>&lt;h1&gt;</code>).
Range: <code>1</code> to <code>6</code>.

```csharp
public int MinDepthLevel { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_PageNumberOptions"></a> PageNumberOptions

If set, the TOC will be generated with page numbers.

```csharp
public PageNumberOptions? PageNumberOptions { get; set; }
```

#### Property Value

 [PageNumberOptions](Markdown2Pdf.Options.PageNumberOptions.md)?

#### Remarks

This causes the PDF to be generated twice to calculate the page numbers.

