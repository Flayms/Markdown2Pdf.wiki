# <a id="Markdown2Pdf_Options_TableOfContentsOptions"></a> Class TableOfContentsOptions

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

Options to create a Table of Contents for the PDF, generated from all headers. 
The TOC will be inserted into all <code>[TOC]</code>, <code>[[_TOC_]]</code> or <code>&lt;!-- toc --&gt;</code> comments within the markdown document.<br />
<example>
Example Markdown document with a TOC:

```markdown
# My Document
[TOC]
...
```

</example>
<example>
</example>
Example creating a TOC:

```csharp
options.TableOfContents = new TableOfContentsOptions {
ListStyle = ListStyle.Decimal,

// Include all heading levels from 2 to 4.
MinDepthLevel = 2,
MaxDepthLevel = 4
};
```

<example>
A header can be omitted from the toc by ending it with <code>&lt;!-- omit from toc --&gt;</code>:

```markdown
## This header won't be displayed in the TOC &lt;!-- omit from toc --&gt;
```

</example>

```csharp
public class TableOfContentsOptions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TableOfContentsOptions](Markdown2Pdf.Options.TableOfContentsOptions)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Remarks

The TOC gets generated within a <code>&lt;nav class="table-of-contents"&gt;</code>. This can be used to apply extra custom styles.

## Properties

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_HasColoredLinks"></a> HasColoredLinks

Determines if the TOC links should have the default link color (instead of looking like normal text).
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.</returns>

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

 [ListStyle](Markdown2Pdf.Options.ListStyle)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_MaxDepthLevel"></a> MaxDepthLevel

The maximum level of heading depth to include in the TOC 
(e.g. <code>3</code> will include headings less than or equal to <code>&lt;h3&gt;</code>).
Range: <code>1</code> to <code>6</code>.
<returns>Default: <code>6</code>.</returns>

```csharp
public int MaxDepthLevel { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_MinDepthLevel"></a> MinDepthLevel

The minimum level of heading depth to include in the TOC
(e.g. <code>1</code> will only include headings greater than or equal to <code>&lt;h1&gt;</code>).
Range: <code>1</code> to <code>6</code>.
<returns>Default: <code>1</code>.</returns>

```csharp
public int MinDepthLevel { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Markdown2Pdf_Options_TableOfContentsOptions_PageNumberOptions"></a> PageNumberOptions

If set, the TOC will be generated with page numbers.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public PageNumberOptions? PageNumberOptions { get; set; }
```

#### Property Value

 [PageNumberOptions](Markdown2Pdf.Options.PageNumberOptions)?

#### Remarks

This causes the PDF to be generated twice to calculate the page numbers.


