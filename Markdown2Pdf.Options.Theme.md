# <a id="Markdown2Pdf_Options_Theme"></a> Class Theme

Namespace: [Markdown2Pdf.Options](Markdown2Pdf.Options.md)  
Assembly: Markdown2Pdf.dll  

The theme to use for styling the document.

```csharp
public abstract class Theme
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Theme](Markdown2Pdf.Options.Theme.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Markdown2Pdf_Options_Theme__ctor"></a> Theme\(\)

```csharp
protected Theme()
```

## Properties

### <a id="Markdown2Pdf_Options_Theme_Github"></a> Github

Githubs markdown theme.

```csharp
public static Theme Github { get; }
```

#### Property Value

 [Theme](Markdown2Pdf.Options.Theme.md)

#### Remarks

If the option <xref href="Markdown2Pdf.Options.ModuleOptions.FromLocalPath(System.String)" data-throw-if-not-resolved="false"></xref> is being used, 
            the npm-package <code>github-markdown-css</code> needs to be installed in the corresponding location.

### <a id="Markdown2Pdf_Options_Theme_Latex"></a> Latex

Latex like document styling.

```csharp
public static Theme Latex { get; }
```

#### Property Value

 [Theme](Markdown2Pdf.Options.Theme.md)

#### Remarks

If the option <xref href="Markdown2Pdf.Options.ModuleOptions.FromLocalPath(System.String)" data-throw-if-not-resolved="false"></xref> is being used, 
            the npm-package <code>latex.css</code> needs to be installed in the corresponding location.

### <a id="Markdown2Pdf_Options_Theme_None"></a> None

Don't apply any theme to the document.

```csharp
public static Theme None { get; }
```

#### Property Value

 [Theme](Markdown2Pdf.Options.Theme.md)

## Methods

### <a id="Markdown2Pdf_Options_Theme_Custom_System_String_"></a> Custom\(string\)

Define your own theme.

```csharp
public static Theme Custom(string cssPath)
```

#### Parameters

`cssPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to the css containing the styles.

#### Returns

 [Theme](Markdown2Pdf.Options.Theme.md)

The generated PredefinedTheme

