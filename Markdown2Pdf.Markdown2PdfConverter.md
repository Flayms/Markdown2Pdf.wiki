# <a id="Markdown2Pdf_Markdown2PdfConverter"></a> Class Markdown2PdfConverter

Namespace: [Markdown2Pdf](Markdown2Pdf)  
Assembly: Markdown2Pdf.dll  

The main <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/class">class</a> for converting markdown to PDF.<br />

```csharp
public class Markdown2PdfConverter : IConvertionEvents
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Markdown2PdfConverter](Markdown2Pdf.Markdown2PdfConverter)

#### Implements

[IConvertionEvents](Markdown2Pdf.IConvertionEvents)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Examples

The following code example shows how to convert a file "README.md" in the current directory to PDF.
The output will be saved as "README.pdf" in the same directory.

```csharp
var converter = new Markdown2PdfConverter();
var resultPath = await converter.Convert("README.md");
```

To further specify the conversion process, `Markdown2PdfOptions` can be passed to the converter.

```csharp
var options = new Markdown2PdfOptions {
  HeaderHtml = File.ReadAllText("header.html"),
  FooterHtml = File.ReadAllText("footer.html"),
  DocumentTitle = "Example PDF",
};
var converter = new Markdown2PdfConverter(options);
```


## Constructors

### <a id="Markdown2Pdf_Markdown2PdfConverter__ctor_Markdown2Pdf_Options_Markdown2PdfOptions_"></a> Markdown2PdfConverter\(Markdown2PdfOptions?\)

Instantiates a new `Markdown2PdfConverter`.

```csharp
public Markdown2PdfConverter(Markdown2PdfOptions? options = null)
```

#### Parameters

`options` [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)?

Optional options to specify how to convert the markdown.

## Properties

### <a id="Markdown2Pdf_Markdown2PdfConverter_ContentTemplate"></a> ContentTemplate

The template used for generating the HTML which then gets converted into PDF.

```csharp
public string ContentTemplate { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Remarks

Modify this to get more control over the HTML generation (e.g. to add your own JS-Scripts).

### <a id="Markdown2Pdf_Markdown2PdfConverter_Options"></a> Options

Contains all options this converter uses for generating the PDF.

```csharp
public Markdown2PdfOptions Options { get; }
```

#### Property Value

 [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

#### Remarks

Can be set with the constructor `Markdown2PdfOptions)`.

### <a id="Markdown2Pdf_Markdown2PdfConverter_OutputFileName"></a> OutputFileName

The PDF file name without extension.

```csharp
public string? OutputFileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Markdown2PdfConverter_PipelineBuilder"></a> PipelineBuilder

The <a href="https://github.com/xoofx/markdig">Markdig</a> `MarkdownPipelineBuilder` used for the markdown to HTML conversion.

```csharp
public MarkdownPipelineBuilder PipelineBuilder { get; }
```

#### Property Value

 MarkdownPipelineBuilder

#### Remarks

This `MarkdownPipelineBuilder` has the following extensions enabled by default:
<br> * </br>`MarkdownPipelineBuilder)`
<br> * </br>`MarkdownPipelineBuilder)`
<br> * </br>`Boolean)`
<br> * </br>`AutoLink`

## Methods

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_IO_FileInfo_"></a> Convert\(FileInfo\)

Converts the given markdown-file to PDF.

```csharp
public Task<FileInfo> Convert(FileInfo markdownFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

`FileInfo` containing the markdown.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)\>

The newly created PDF file.

#### Remarks

The PDF will be saved in the same location as the markdown file with the naming convention "markdownFileName.pdf".

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_IO_FileInfo_System_IO_FileInfo_"></a> Convert\(FileInfo, FileInfo\)

Converts the given markdown-file to PDF.

```csharp
public Task Convert(FileInfo markdownFile, FileInfo outputFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

`FileInfo` containing the markdown.

`outputFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

`FileInfo` for saving the generated PDF.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_String_"></a> Convert\(string\)

Converts the given markdown file to PDF.

```csharp
public Task<string> Convert(string markdownFilePath)
```

#### Parameters

`markdownFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the markdown file.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Filepath to the generated pdf.

#### Remarks

The PDF will be saved at the path specified in <code class="paramref">outputFilePath</code>.

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_String_System_String_"></a> Convert\(string, string\)

Converts the given markdown file to PDF.

```csharp
public Task<string> Convert(string markdownFilePath, string outputFilePath)
```

#### Parameters

`markdownFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the markdown file.

`outputFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

File path for saving the PDF to.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Filepath to the generated pdf.

#### Remarks

The PDF will be saved at the path specified in <code class="paramref">outputFilePath</code>.

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_Collections_Generic_IEnumerable_System_String__"></a> Convert\(IEnumerable<string\>\)

Converts the given enumerable of markdown files to PDF.

```csharp
public Task<string> Convert(IEnumerable<string> markdownFilePaths)
```

#### Parameters

`markdownFilePaths` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Enumerable with paths of the markdown files.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

#### Remarks

The PDF will be saved in the same location of the first markdown file with the naming convention "markdownFileName.pdf".

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_Collections_Generic_IEnumerable_System_String__System_String_"></a> Convert\(IEnumerable<string\>, string\)

Converts the given enumerable of markdown files to PDF.

```csharp
public Task<string> Convert(IEnumerable<string> markdownFilePaths, string outputFilePath)
```

#### Parameters

`markdownFilePaths` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Enumerable with paths of the markdown files.

`outputFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

File path for saving the PDF to.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="Markdown2Pdf_Markdown2PdfConverter_CreateWithInlineOptionsFromFile_System_String_"></a> CreateWithInlineOptionsFromFile\(string\)

Instantiates a new `Markdown2PdfConverter`. 
The `Markdown2PdfOptions` are loaded from a <i>YAML front matter block</i> 
at the start of the given markdown document.

```csharp
public static Markdown2PdfConverter CreateWithInlineOptionsFromFile(string markdownFilePath)
```

#### Parameters

`markdownFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the markdown file containing the <i>YAML front matter</i>.

#### Returns

 [Markdown2PdfConverter](Markdown2Pdf.Markdown2PdfConverter)

The new `Markdown2PdfConverter`.

#### Examples

Use this at the beginning of the markdown file:

```markdown
---
document-title: myDocumentTitle
metadata-title: myMetadataTitle
module-options: Remote # or None or path to node_module directory
theme: Github # or Latex or None or path to css file
code-highlight-theme: Github
enable-auto-language-detection: true
header-html: "&lt;div class='document-title' style='background-color: #5eafed; width: 100%; padding: 5px'&gt;&lt;/div&gt;"
# footer-html: "&lt;div&gt;hello world&lt;/div&gt;"
# custom-head-content: "&lt;style&gt;h2 { page-break-before: always; }&lt;/style&gt;"
# chrome-path: "C:\Program Files\Google\Chrome\Application\chrome.exe"
keep-html: false
margin-options:
  top: 80px
  bottom: 50px
  left: 50px
  right: 50px
is-landscape: false
format: A4
scale: 1
table-of-contents:
  list-style: decimal
  min-depth-level: 2
  max-depth-level: 6
  page-number-options:
    tab-leader: dots
---

# Here the normal markdown content starts
```


#### Remarks

Instead of three dashes (---) an HTML comment (&lt;!-- --&gt;) can also be used to wrap the YAML.

### <a id="Markdown2Pdf_Markdown2PdfConverter_CreateWithInlineOptionsFromFile_System_IO_FileInfo_"></a> CreateWithInlineOptionsFromFile\(FileInfo\)

Instantiates a new `Markdown2PdfConverter`. 
The `Markdown2PdfOptions` are loaded from a <i>YAML front matter block</i> 
at the start of the given markdown document.

```csharp
public static Markdown2PdfConverter CreateWithInlineOptionsFromFile(FileInfo markdownFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

Markdown file containing the <i>YAML front matter</i>.

#### Returns

 [Markdown2PdfConverter](Markdown2Pdf.Markdown2PdfConverter)

The new `Markdown2PdfConverter`.

#### Examples

Use this at the beginning of the markdown file:

```markdown
---
document-title: myDocumentTitle
metadata-title: myMetadataTitle
module-options: Remote # or None or path to node_module directory
theme: Github # or Latex or None or path to css file
code-highlight-theme: Github
enable-auto-language-detection: true
header-html: "&lt;div class='document-title' style='background-color: #5eafed; width: 100%; padding: 5px'&gt;&lt;/div&gt;"
# footer-html: "&lt;div&gt;hello world&lt;/div&gt;"
# custom-head-content: "&lt;style&gt;h2 { page-break-before: always; }&lt;/style&gt;"
# chrome-path: "C:\Program Files\Google\Chrome\Application\chrome.exe"
keep-html: false
margin-options:
  top: 80px
  bottom: 50px
  left: 50px
  right: 50px
is-landscape: false
format: A4
scale: 1
table-of-contents:
  list-style: decimal
  min-depth-level: 2
  max-depth-level: 6
  page-number-options:
    tab-leader: dots
---

# Here the normal markdown content starts
```


#### Remarks

Instead of three dashes (---) an HTML comment (&lt;!-- --&gt;) can also be used to wrap the YAML.

### <a id="Markdown2Pdf_Markdown2PdfConverter_BeforeHtmlConversion"></a> BeforeHtmlConversion

Gets invoked before the markdown to HTML conversion.

```csharp
public event EventHandler<MarkdownArgs>? BeforeHtmlConversion
```

#### Event Type

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[MarkdownArgs](Markdown2Pdf.MarkdownArgs)\>?

### <a id="Markdown2Pdf_Markdown2PdfConverter_OnTempPdfCreatedEvent"></a> OnTempPdfCreatedEvent

Gets invoked after a temporary PDF file is created.

```csharp
public event EventHandler<PdfArgs>? OnTempPdfCreatedEvent
```

#### Event Type

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[PdfArgs](Markdown2Pdf.PdfArgs)\>?

#### Remarks

This only happens if a parsing of the generated PDF is needed, e.g. for generating page numbers.

### <a id="Markdown2Pdf_Markdown2PdfConverter_OnTemplateModelCreating"></a> OnTemplateModelCreating

Gets invoked when the template model is created.

```csharp
public event EventHandler<TemplateModelArgs>? OnTemplateModelCreating
```

#### Event Type

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[TemplateModelArgs](Markdown2Pdf.TemplateModelArgs)\>?

#### Remarks

This can be used to add custom content to the html template.


