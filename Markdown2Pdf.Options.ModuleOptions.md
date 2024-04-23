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

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="Markdown2Pdf_Options_ModuleOptions__ctor_Markdown2Pdf_Options_ModuleLocation_"></a> ModuleOptions\(ModuleLocation\)

Creates a new instance of ModuleOptions.

```csharp
protected ModuleOptions(ModuleLocation moduleLocation)
```

#### Parameters

`moduleLocation` [ModuleLocation](Markdown2Pdf.Options.ModuleLocation)

Location from where to load the modules.

## Properties

### <a id="Markdown2Pdf_Options_ModuleOptions_Global"></a> Global

Loads the node_modules from the systems global npm node_module directory (needs npm installed and in path).

```csharp
public static ModuleOptions Global { get; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

### <a id="Markdown2Pdf_Options_ModuleOptions_ModuleLocation"></a> ModuleLocation

Provides information from where to load modules.

```csharp
public ModuleLocation ModuleLocation { get; }
```

#### Property Value

 [ModuleLocation](Markdown2Pdf.Options.ModuleLocation)

### <a id="Markdown2Pdf_Options_ModuleOptions_ModuleLocation"></a> ModuleLocation

```csharp
public ModuleLocation ModuleLocation { get; }
```

#### Property Value

 [ModuleLocation](Markdown2Pdf.Options.ModuleLocation)

### <a id="Markdown2Pdf_Options_ModuleOptions_ModulePath"></a> ModulePath

```csharp
public string? ModulePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="Markdown2Pdf_Options_ModuleOptions_None"></a> None

Don't load any additional modules.

```csharp
public static ModuleOptions None { get; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

### <a id="Markdown2Pdf_Options_ModuleOptions_Remote"></a> Remote

Loads the node_modules over remote http-requests.

```csharp
public static ModuleOptions Remote { get; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

#### Remarks

This option requires an internet connection.

### <a id="Markdown2Pdf_Options_ModuleOptions_Remote"></a> Remote

Loads the node_modules over remote http-requests.

```csharp
public static ModuleOptions Remote { get; }
```

#### Property Value

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

#### Remarks

This option requires an internet connection.

## Methods

### <a id="Markdown2Pdf_Options_ModuleOptions_FromLocalPath_System_String_"></a> FromLocalPath\(string\)

Loads the node_modules from the given (local) npm directory.

```csharp
public static ModuleOptions FromLocalPath(string modulePath)
```

#### Parameters

`modulePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

The path to the node_module directory.

#### Returns

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)

### <a id="Markdown2Pdf_Options_ModuleOptions_FromLocalPath_System_String_"></a> FromLocalPath\(string\)

Loads the node_modules from the given (local) path.

```csharp
public static ModuleOptions FromLocalPath(string modulePath)
```

#### Parameters

`modulePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

The path to the node_module directory.

#### Returns

 [ModuleOptions](Markdown2Pdf.Options.ModuleOptions)


