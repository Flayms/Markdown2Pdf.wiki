# <a id="Markdown2Pdf_Options"></a> Namespace Markdown2Pdf.Options

### Classes

 [CustomTheme](Markdown2Pdf.Options.CustomTheme)

A theme from a CSS file.

 [MarginOptions](Markdown2Pdf.Options.MarginOptions)

Margin values with units.

 [Markdown2PdfOptions](Markdown2Pdf.Options.Markdown2PdfOptions)

All the options for the conversion.

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

Options that decide from where to load additional modules.

 [NodeModuleOptions](Markdown2Pdf.Options.NodeModuleOptions)

Load modules from a local <i>node_module</i> directory.

 [PageNumberOptions](Markdown2Pdf.Options.PageNumberOptions)

Options for the page numbers in the Table of Contents.

 [SerializableOptions](Markdown2Pdf.Options.SerializableOptions)

The `Markdown2PdfOptions` in a serializable format.

 [TableOfContentsOptions](Markdown2Pdf.Options.TableOfContentsOptions)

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

 [Theme](Markdown2Pdf.Options.Theme)

The theme to use for styling the document.

### Structs

 [CodeHighlightTheme](Markdown2Pdf.Options.CodeHighlightTheme)

The theme to use for styling the markdown code blocks.

### Enums

 [Leader](Markdown2Pdf.Options.Leader)

The character to use to lead from the TOC title to the page number.

 [ListStyle](Markdown2Pdf.Options.ListStyle)

Decides which characters to use before the TOC items.

 [ModuleLocation](Markdown2Pdf.Options.ModuleLocation)

Provides information from where to load modules.

 [ThemeType](Markdown2Pdf.Options.ThemeType)

All predefined themes.


