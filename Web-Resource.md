# Web Resource

* **Namespace :** HarkLib.Net
* **File :** HarkLib.Net.dll

## Plan

- [Description](#description)
- [Structure](#structure)
  - [IWebResource](#iwebresource)
    - [Constructor(s)](#constructors)
    - [Propertie(s)](#properties)
    - [Method(s)](#methods)
  - [WebDirectory](#webdirectory)
    - [Constructor(s)](#constructors-1)
    - [Propertie(s)](#properties-1)
    - [Method(s)](#methods-1)
  - [WebFile](#webfile)
    - [Constructor(s)](#constructors-2)
    - [Propertie(s)](#properties-2)
    - [Method(s)](#methods-2)
- [Usage](#usage)

## Description

A web resource is a directory or a file accessible by an interface similar to
[Apache Directory](http://3.bp.blogspot.com/_rhuioznu6Us/TBmeWAr_G2I/AAAAAAAAAFE/tKCclPXdq2M/s1600/apache.png). This class will allow the user to browse and download
files.

## Structure

### IWebResource

```csharp
public interface IWebResource
```

#### Propertie(s)

| Scope | Get | Set | Type | Name |
| --- | --- | --- | --- | --- |
| public | :heavy_check_mark: |  | string | `Name` |
| public | :heavy_check_mark: |  | string | `Url` |

#### Method(s)

| Scope | Method | 
| --- | --- |
| public | `void ClearCache()` |

### WebDirectory

```csharp
public class WebDirectory : IWebResource
```

#### Constructor(s)

| Scope | Method |
| --- | --- |
| public | `WebDirectory(string url, string name = null)` |

#### Propertie(s)

| Scope | Get | Set | Type | Name |
| --- | --- | --- | --- | --- |
| public | :heavy_check_mark: |  | `string` | `Url` |
| public | :heavy_check_mark: |  | `string` | `Name` |
| public | :heavy_check_mark: |  | `string` | `Host` |
| public | :heavy_check_mark: |  | `string` | `Directories` |
| public | :heavy_check_mark: |  | `string` | `Files` |
| public | :heavy_check_mark: |  | `string` | `Resources` |

#### Method(s)

| Scope | Method | 
| --- | --- |
| protected | `virtual IEnumerable<Tuple<string, string>> ParseRaw(IEnumerable<string> raw)` |
| public | `void ClearCache()` |

### WebFile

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

It is very easy to use :

```csharp
WebDirectory wd = new WebDirectory("...url...");

Console.WriteLine("Directories : ");
foreach(var w in wd.Directories)
    Console.WriteLine(w.Name + " :: " + w.Url);

Console.WriteLine("Files : ");
foreach(var w in wd.Files)
    Console.WriteLine(w.Name + " :: " + w.Url);

Console.WriteLine("Directories & Files : ");
foreach(var w in wd.Resources)
    Console.WriteLine(w.Name + " :: " + w.Url);
```

The access to `Directories`, `Files` and `Resources` is lazy. So, if you
need only one directory, you will not have to parse the whole content.
