# <a id="Markdown2Pdf_Options_Markdown2PdfOptions"></a> Class Markdown2PdfOptions

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

All the options for the conversion.

```csharp
public class Markdown2PdfOptions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Properties

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_ChromePath"></a> ChromePath

Path to chrome or chromium executable. If set to <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a> downloads chromium by itself.

```csharp
public string? ChromePath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_ChromePath"></a> ChromePath

Path to chrome or chromium executable or self-downloads it if <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.

```csharp
public string? ChromePath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_CodeHighlightTheme"></a> CodeHighlightTheme

The theme to use for highlighting code blocks. Default: Github.

```csharp
public CodeHighlightTheme CodeHighlightTheme { get; set; }
```

#### Property Value

 [CodeHighlightTheme](Markdown2Pdf.Options.CodeHighlightTheme)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_CustomHeadContent"></a> CustomHeadContent

A <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/reference-types">string</a> containing any content valid inside a html <code>&lt;head&gt;</code> 
to apply extra scripting / styling to the document.

```csharp
public string? CustomHeadContent { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_DocumentTitle"></a> DocumentTitle

The title of this document. Can be injected into the header / footer by adding the class <code>document-title</code> to the element.

```csharp
public string? DocumentTitle { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_EnableAutoLanguageDetection"></a> EnableAutoLanguageDetection

Auto detect the language for code blocks without specfied language.

```csharp
public bool EnableAutoLanguageDetection { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_FooterHtml"></a> FooterHtml

An html string to use as the document-footer.

```csharp
public string? FooterHtml { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_FooterUrl"></a> FooterUrl

Path to an html-file to use as the document-footer.

```csharp
public string? FooterUrl { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_Format"></a> Format

The paper format for the PDF.

```csharp
public PaperFormat Format { get; set; }
```

#### Property Value

 PaperFormat

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_HeaderHtml"></a> HeaderHtml

An html string to use as the document-header.

```csharp
public string? HeaderHtml { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_HeaderUrl"></a> HeaderUrl

Path to an html-file to use as the document-header.

```csharp
public string? HeaderUrl { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_IsLandscape"></a> IsLandscape

Paper orientation. Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

```csharp
public bool IsLandscape { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_KeepHtml"></a> KeepHtml

Doesn't delete the html-file used for generating the PDF if set to <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a>. Default: <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

```csharp
public bool KeepHtml { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_KeepHtml"></a> KeepHtml

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the created html should not be deleted.

```csharp
public bool KeepHtml { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_MarginOptions"></a> MarginOptions

Css-margins for the sides of the document.

```csharp
public MarginOptions? MarginOptions { get; set; }
```

#### Property Value

 [MarginOptions](Markdown2Pdf.Options.MarginOptions)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_MarginOptions"></a> MarginOptions

Css-margins for the sides of the document.

```csharp
public MarginOptions? MarginOptions { get; set; }
```

#### Property Value

 [MarginOptions](Markdown2Pdf.Options.MarginOptions)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_ModuleOptions"></a> ModuleOptions

Options that decide from where to load additional modules. Default: Remote.

```csharp
public ModuleOptions ModuleOptions { get; set; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_ModuleOptions"></a> ModuleOptions

Options that decide from where to load additional modules. Default: Remote.

```csharp
public ModuleOptions ModuleOptions { get; set; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_Scale"></a> Scale

Scale of the webpage rendering. Defaults to <code>1</code>. Scale amount must be between 0.1 and 2.

```csharp
public decimal Scale { get; set; }
```

#### Property Value

 [decimal](https://learn.microsoft.com/dotnet/api/system.decimal)

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_TableOfContents"></a> TableOfContents

Options to create a Table of Contents for the PDF, generated from all headers. 
The TOC will be inserted into all <code>[TOC]</code>, <code>[[_TOC_]]</code> or <code>&lt;!-- toc --&gt;</code> comments within the markdown document.

```csharp
public TableOfContentsOptions? TableOfContents { get; set; }
```

#### Property Value

 [TableOfContentsOptions](Markdown2Pdf.Options.TableOfContentsOptions)?

### <a id="Markdown2Pdf_Options_Markdown2PdfOptions_Theme"></a> Theme

The styling to apply to the document. Default: Github.

```csharp
public Theme Theme { get; set; }
```

#### Property Value

 [Theme](Markdown2Pdf.Options.Theme)


