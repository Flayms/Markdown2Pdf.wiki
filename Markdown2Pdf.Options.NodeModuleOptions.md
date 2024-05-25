# <a id="Markdown2Pdf_Options_NodeModuleOptions"></a> Class NodeModuleOptions

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options)  
Assembly: Markdown2Pdf.dll  

Load modules from a local <i>node_module</i> directory.

```csharp
public class NodeModuleOptions : ModuleOptions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModuleOptions](Markdown2Pdf.Options.ModuleOptions) ← 
[NodeModuleOptions](Markdown2Pdf.Options.NodeModuleOptions)

#### Inherited Members

[ModuleOptions.ModuleLocation](Markdown2Pdf.Options.ModuleOptions.md\#Markdown2Pdf\_Options\_ModuleOptions\_ModuleLocation), 
[ModuleOptions.None](Markdown2Pdf.Options.ModuleOptions.md\#Markdown2Pdf\_Options\_ModuleOptions\_None), 
[ModuleOptions.Remote](Markdown2Pdf.Options.ModuleOptions.md\#Markdown2Pdf\_Options\_ModuleOptions\_Remote), 
[ModuleOptions.FromLocalPath\(string\)](Markdown2Pdf.Options.ModuleOptions.md\#Markdown2Pdf\_Options\_ModuleOptions\_FromLocalPath\_System\_String\_), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="Markdown2Pdf_Options_NodeModuleOptions__ctor_System_String_"></a> NodeModuleOptions\(string\)

Load modules from a local <i>node_module</i> directory.

```csharp
public NodeModuleOptions(string modulePath)
```

#### Parameters

`modulePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the node_module directory.

## Properties

### <a id="Markdown2Pdf_Options_NodeModuleOptions_ModulePath"></a> ModulePath

The path to the module directory.

```csharp
public string ModulePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)


