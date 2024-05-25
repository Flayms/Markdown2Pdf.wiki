# <a id="Markdown2Pdf_Options_ModuleOptions"></a> Class ModuleOptions

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

Options that decide from where to load additional modules.

```csharp
public class ModuleOptions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

#### Derived

[NodeModuleOptions](Markdown2Pdf.Options.NodeModuleOptions)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Remarks

For the option `String)` the <i>npm</i> packages specified in the <i>README</i> need to be installed.

## Properties

### <a id="Markdown2Pdf_Options_ModuleOptions_ModuleLocation"></a> ModuleLocation

Provides information from where to load modules.

```csharp
public ModuleLocation ModuleLocation { get; }
```

#### Property Value

 [ModuleLocation](Markdown2Pdf.Options.ModuleLocation)

### <a id="Markdown2Pdf_Options_ModuleOptions_None"></a> None

Don't load any additional modules. With this only basic markdown features are enabled.

```csharp
public static ModuleOptions None { get; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

### <a id="Markdown2Pdf_Options_ModuleOptions_Remote"></a> Remote

Loads the <i>node_modules</i> over a CDN e.g. <a href="https://cdn.jsdelivr.net">https://cdn.jsdelivr.net</a>.

```csharp
public static ModuleOptions Remote { get; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

#### Remarks

This option requires an internet connection.

## Methods

### <a id="Markdown2Pdf_Options_ModuleOptions_FromLocalPath_System_String_"></a> FromLocalPath\(string\)

Loads the <i>node_modules</i> from the given (local) <i>npm</i> directory.

```csharp
public static ModuleOptions FromLocalPath(string modulePath)
```

#### Parameters

`modulePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

The path to the <i>node_module</i> directory.

#### Returns

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

#### Remarks

For this to work, following <i>npm</i> packages need to be installed:

```bash
npm i mathjax@3
npm i mermaid@10
npm i font-awesome
npm i @highlightjs/cdn-assets@11
npm i github-markdown-css
npm i latex.css
```



