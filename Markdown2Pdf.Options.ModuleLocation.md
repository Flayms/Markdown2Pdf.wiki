# <a id="Markdown2Pdf_Options_ModuleLocation"></a> Enum ModuleLocation

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

Provides information from where to load modules.

```csharp
public enum ModuleLocation
```

## Fields

`Custom = 2` 

Loads the node_modules from the given (local) npm directory.



`None = 0` 

Don't load any additional modules.



`Remote = 1` 

Loads the node_modules over remote http-requests.

This option requires an internet connection.


