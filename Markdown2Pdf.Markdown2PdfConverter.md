# <a id="Markdown2Pdf_Markdown2PdfConverter"></a> Class Markdown2PdfConverter

Namespace: [Markdown2Pdf](Markdown2Pdf)  
Assembly: Markdown2Pdf.dll  

Use this to parse markdown to PDF.

```csharp
public class Markdown2PdfConverter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Markdown2PdfConverter](Markdown2Pdf.Markdown2PdfConverter)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="Markdown2Pdf_Markdown2PdfConverter__ctor_Markdown2Pdf_Options_Markdown2PdfOptions_"></a> Markdown2PdfConverter\(Markdown2PdfOptions?\)

Instantiate a new Markdown2PdfConverter.

```csharp
public Markdown2PdfConverter(Markdown2PdfOptions? options = null)
```

#### Parameters

`options` [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)?

Optional options to specify how to convert the markdown.

### <a id="Markdown2Pdf_Markdown2PdfConverter__ctor_Markdown2Pdf_Options_Markdown2PdfOptions_"></a> Markdown2PdfConverter\(Markdown2PdfOptions?\)

Instantiate a new Markdown2PdfConverter.

```csharp
public Markdown2PdfConverter(Markdown2PdfOptions? options = null)
```

#### Parameters

`options` [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)?

Optional options to specify how to convert the markdown.

## Properties

### <a id="Markdown2Pdf_Markdown2PdfConverter_ContentTemplate"></a> ContentTemplate

The template used for generating the html which then gets converted into PDF.

```csharp
public string ContentTemplate { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Markdown2Pdf_Markdown2PdfConverter_Options"></a> Options

All the options this converter uses for generating the PDF.

```csharp
public Markdown2PdfOptions Options { get; }
```

#### Property Value

 [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

### <a id="Markdown2Pdf_Markdown2PdfConverter_Options"></a> Options

All the options this converter uses for generating the PDF.

```csharp
public Markdown2PdfOptions Options { get; }
```

#### Property Value

 [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

### <a id="Markdown2Pdf_Markdown2PdfConverter_OutputFileName"></a> OutputFileName

Pdf file name without extension.

```csharp
public string? OutputFileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

## Methods

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_IO_FileInfo_"></a> Convert\(FileInfo\)

Converts the given markdown-file to PDF.

```csharp
public Task<FileInfo> Convert(FileInfo markdownFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

FileInfo containing the markdown.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)\>

The newly created PDF-file.

#### Remarks

The PDF will be saved in the same location as the markdown file with the naming convention "markdownFileName.pdf".

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_IO_FileInfo_System_IO_FileInfo_"></a> Convert\(FileInfo, FileInfo\)

Converts the given markdown-file to PDF.

```csharp
public Task Convert(FileInfo markdownFile, FileInfo outputFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

FileInfo containing the markdown.

`outputFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

FileInfo for saving the generated PDF.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_String_"></a> Convert\(string\)

Converts the given markdown-file to PDF.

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

Converts the given markdown-file to PDF.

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

#### Remarks

The PDF will be saved at the path specified in <code class="paramref">outputFilePath</code>.

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_Collections_Generic_IEnumerable_System_String__"></a> Convert\(IEnumerable<string\>\)

Converts the given enumerable of markdown-files to PDF.

```csharp
public Task<string> Convert(IEnumerable<string> markdownFilePaths)
```

#### Parameters

`markdownFilePaths` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Enumerable with paths to the markdown files.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

#### Remarks

The PDF will be saved in the same location of the first markdown file with the naming convention "markdownFileName.pdf".

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_Collections_Generic_IEnumerable_System_String__System_String_"></a> Convert\(IEnumerable<string\>, string\)

Converts the given enumerable of markdown-files to PDF.

```csharp
public Task<string> Convert(IEnumerable<string> markdownFilePaths, string outputFilePath)
```

#### Parameters

`markdownFilePaths` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Enumerable with paths to the markdown files.

`outputFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

File path for saving the PDF to.

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_IO_FileInfo_"></a> Convert\(FileInfo\)

Converts the given markdown-file to PDF.

```csharp
public FileInfo Convert(FileInfo markdownFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

FileInfo containing the markdown.

#### Returns

 [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

The newly created PDF-file.

#### Remarks

The PDF will be saved in the same location as the markdown file with the naming convention "markdownFileName.pdf".

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_IO_FileInfo_System_IO_FileInfo_"></a> Convert\(FileInfo, FileInfo\)

Converts the given markdown-file to PDF.

```csharp
public void Convert(FileInfo markdownFile, FileInfo outputFile)
```

#### Parameters

`markdownFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

FileInfo containing the markdown.

`outputFile` [FileInfo](https://learn.microsoft.com/dotnet/api/system.io.fileinfo)

FileInfo for saving the generated PDF.

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_String_"></a> Convert\(string\)

Converts the given markdown-file to PDF.

```csharp
public string Convert(string markdownFilePath)
```

#### Parameters

`markdownFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the markdown file.

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

Filepath to the generated pdf.

#### Remarks

The PDF will be saved in the same location as the markdown file with the naming convention "markdownFileName.pdf".

### <a id="Markdown2Pdf_Markdown2PdfConverter_Convert_System_String_System_String_"></a> Convert\(string, string\)

Converts the given markdown-file to PDF.

```csharp
public void Convert(string markdownFilePath, string outputFilePath)
```

#### Parameters

`markdownFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the markdown file.

`outputFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

File path for saving the PDF to.

#### Remarks

The PDF will be saved in the same location as the markdown file with the naming convention "markdownFileName.pdf".


