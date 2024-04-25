# <a id="Markdown2Pdf_Options_ModuleLocation"></a> Enum ModuleLocation

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

Provides information from where to load modules.

```csharp
public enum ModuleLocation
```

## Fields

`None = 0` 

Don't load any additional modules. With this only basic markdown features are enabled.



`Remote = 1` 

Loads the <i>node_modules</i> over a CDN e.g. <a href="https://cdn.jsdelivr.net">https://cdn.jsdelivr.net</a>.

This option requires an internet connection.

`Custom = 2` 

Loads the <i>node_modules</i> from the given (local) <i>npm</i> directory.

For this to work, following <i>npm</i> packages need to be installed:

```bash
npm i mathjax@3
npm i mermaid@10
npm i font-awesome
npm i @highlightjs/cdn-assets@11
npm i github-markdown-css
npm i latex.css
```



