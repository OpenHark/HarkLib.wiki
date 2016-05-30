# WebFile

* **Namespace :** HarkLib.Net
* **File :** HarkLib.Net.dll

## Plan

- [Description](#description)
- [Structure](#structure)
  - [Constructor(s)](#constructors)
  - [Propertie(s)](#properties)
  - [Method(s)](#methods)
- [Usage](#usage)

## Description

Class for web directories.

## Structure

```csharp
public class WebFile : IWebResource
```

#### Constructor(s)

| Scope | Method |
| --- | --- |
| public | `WebFile(string url, string name = null)` |

#### Propertie(s)

| Scope | Get | Set | Type | Name |
| --- | --- | --- | --- | --- |
| public | :heavy_check_mark: |  | `string` | `Url` |
| public | :heavy_check_mark: |  | `string` | `Name` |
| public | :heavy_check_mark: |  | `string` | `Host` |
| public | :heavy_check_mark: |  | `string` | `Content` |

#### Method(s)

| Scope | Method | 
| --- | --- |
| public | `void ClearCache()` |

## Usage

```csharp
WebDirectory wd = new WebDirectory("...url...");

Console.WriteLine("Directories : ");
foreach(IWebResource w in wd.Directories)
    Console.WriteLine(w.Name + " :: " + w.Url);

Console.WriteLine("Files : ");
foreach(IWebResource w in wd.Files)
    Console.WriteLine(w.Name + " :: " + w.Url);

Console.WriteLine("Directories & Files : ");
foreach(IWebResource w in wd.Resources)
    Console.WriteLine(w.Name + " :: " + w.Url);
```