# <a id="Markdown2Pdf_Options_SerializableOptions"></a> Class SerializableOptions

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

The `Markdown2PdfOptions` in a serializable format.

```csharp
public class SerializableOptions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SerializableOptions](Markdown2Pdf.Options.SerializableOptions)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Properties

### <a id="Markdown2Pdf_Options_SerializableOptions_ChromePath"></a> ChromePath

Path to chrome or chromium executable. If set to <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a> downloads chromium by itself.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public string? ChromePath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_SerializableOptions_CodeHighlightTheme"></a> CodeHighlightTheme

The theme to use for highlighting code blocks.
<returns>Default: `Github`.</returns>

```csharp
public string? CodeHighlightTheme { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_SerializableOptions_CustomHeadContent"></a> CustomHeadContent

A <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/reference-types">string</a> containing any content valid inside a HTML <code>&lt;head&gt;</code> 
to apply extra scripting / styling to the document.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public string? CustomHeadContent { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

#### Examples

Example adding PDF pagebreaks:

```csharp
options.CustomHeadContent = "h1, h2, h3 { page-break-before: always; }";
```


### <a id="Markdown2Pdf_Options_SerializableOptions_DocumentTitle"></a> DocumentTitle

The title of this document. Can be injected into the header / footer by adding the class <code>document-title</code> to the element.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public string? DocumentTitle { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_SerializableOptions_EnableAutoLanguageDetection"></a> EnableAutoLanguageDetection

Auto detect the language for code blocks without specfied language.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.</returns>

```csharp
public bool? EnableAutoLanguageDetection { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)?

### <a id="Markdown2Pdf_Options_SerializableOptions_FooterHtml"></a> FooterHtml

An HTML string to use as the document-header.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public string? FooterHtml { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

#### Remarks

Html-elements with the classes <code>date</code>, <code>title</code>, <code>document-title</code>, <code>url</code>, <code>pageNumber</code> will get their content replaced based on the information.
Note that <code>document-title</code> can be set with the option `DocumentTitle`.

### <a id="Markdown2Pdf_Options_SerializableOptions_Format"></a> Format

The paper format for the PDF.
<returns>Default: `A4`.</returns>

```csharp
public string? Format { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_SerializableOptions_HeaderHtml"></a> HeaderHtml

An HTML string to use as the document-header.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public string? HeaderHtml { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

#### Remarks

Html-elements with the classes <code>date</code>, <code>title</code>, <code>document-title</code>, <code>url</code>, <code>pageNumber</code> will get their content replaced based on the information.
Note that <code>document-title</code> can be set with the option `DocumentTitle`.

### <a id="Markdown2Pdf_Options_SerializableOptions_IsLandscape"></a> IsLandscape

Paper orientation.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.</returns>

```csharp
public bool? IsLandscape { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)?

### <a id="Markdown2Pdf_Options_SerializableOptions_KeepHtml"></a> KeepHtml

Doesn't delete the HTML-file used for generating the PDF if set to <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a>.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.</returns>

```csharp
public bool? KeepHtml { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)?

### <a id="Markdown2Pdf_Options_SerializableOptions_MarginOptions"></a> MarginOptions

Css-margins for the sides of the document.
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public MarginOptions? MarginOptions { get; set; }
```

#### Property Value

 [MarginOptions](Markdown2Pdf.Options.MarginOptions)?

### <a id="Markdown2Pdf_Options_SerializableOptions_MetadataTitle"></a> MetadataTitle

The title in the metadata (PDF properties).
<returns>Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.</returns>

```csharp
public string? MetadataTitle { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

#### Remarks

If not set, first `DocumentTitle` and then the Output-Filename are used as fallback values.

### <a id="Markdown2Pdf_Options_SerializableOptions_ModuleOptions"></a> ModuleOptions

Options that decide from where to load additional modules.
<returns>Default: `Remote`.</returns>

```csharp
public string? ModuleOptions { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_SerializableOptions_Scale"></a> Scale

Scale of the webpage rendering. Defaults to <code>1</code>. Scale amount must be between 0.1 and 2.

```csharp
public decimal? Scale { get; set; }
```

#### Property Value

 [decimal](https://learn.microsoft.com/dotnet/api/system.decimal)?

### <a id="Markdown2Pdf_Options_SerializableOptions_TableOfContents"></a> TableOfContents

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
public TableOfContentsOptions? TableOfContents { get; set; }
```

#### Property Value

 [TableOfContentsOptions](Markdown2Pdf.Options.TableOfContentsOptions)?

#### Remarks

The TOC gets generated within a <code>&lt;nav class="table-of-contents"&gt;</code>. This can be used to apply extra custom styles.

### <a id="Markdown2Pdf_Options_SerializableOptions_Theme"></a> Theme

The styling to apply to the document. Default: `Github`.

```csharp
public string? Theme { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

## Methods

### <a id="Markdown2Pdf_Options_SerializableOptions_ToMarkdown2PdfOptions"></a> ToMarkdown2PdfOptions\(\)

Converts this serializable options into proper `Markdown2PdfOptions`.

```csharp
public Markdown2PdfOptions ToMarkdown2PdfOptions()
```

#### Returns

 [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

The deserialized `Markdown2PdfOptions`.


