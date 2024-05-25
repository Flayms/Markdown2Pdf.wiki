# <a id="Markdown2Pdf_IConvertionEvents"></a> Interface IConvertionEvents

Namespace: [Markdown2Pdf](Markdown2Pdf)  
Assembly: Markdown2Pdf.dll  

Interface for events that occur during the conversion process.

```csharp
public interface IConvertionEvents
```

## Properties

### <a id="Markdown2Pdf_IConvertionEvents_OutputFileName"></a> OutputFileName

Name of the output file.

```csharp
string? OutputFileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_IConvertionEvents_BeforeHtmlConversion"></a> BeforeHtmlConversion

Gets invoked before the markdown to HTML conversion.

```csharp
event EventHandler<MarkdownArgs> BeforeHtmlConversion
```

#### Event Type

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[MarkdownArgs](Markdown2Pdf.MarkdownArgs)\>

### <a id="Markdown2Pdf_IConvertionEvents_OnTempPdfCreatedEvent"></a> OnTempPdfCreatedEvent

Gets invoked after a temporary PDF file is created.

```csharp
event EventHandler<PdfArgs> OnTempPdfCreatedEvent
```

#### Event Type

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[PdfArgs](Markdown2Pdf.PdfArgs)\>

#### Remarks

This only happens if a parsing of the generated PDF is needed, e.g. for generating page numbers.

### <a id="Markdown2Pdf_IConvertionEvents_OnTemplateModelCreating"></a> OnTemplateModelCreating

Gets invoked when the template model is created.

```csharp
event EventHandler<TemplateModelArgs> OnTemplateModelCreating
```

#### Event Type

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[TemplateModelArgs](Markdown2Pdf.TemplateModelArgs)\>

#### Remarks

This can be used to add custom content to the html template.


