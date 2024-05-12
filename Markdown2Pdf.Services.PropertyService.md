# <a id="Markdown2Pdf_Services_PropertyService"></a> Class PropertyService

Namespace: [Markdown2Pdf.Services](Markdown2Pdf.Services)  
Assembly: Markdown2Pdf.dll  

Helper service for properties.

```csharp
public static class PropertyService
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PropertyService](Markdown2Pdf.Services.PropertyService)

#### Inherited Members

[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="Markdown2Pdf_Services_PropertyService_TryGetPropertyValue__1_System_String___0__"></a> TryGetPropertyValue<T\>\(string, out T\)

Gets a static property from a type by name.

```csharp
public static bool TryGetPropertyValue<T>(string propertyName, out T propertyValue)
```

#### Parameters

`propertyName` [string](https://learn.microsoft.com/dotnet/api/system.string)

The name of the property to get.

`propertyValue` T

The property value.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Wether the conversion was successful.

#### Type Parameters

`T` 

Type of the property as well as the type that contains it.


