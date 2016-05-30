# Web Resource

* **Namespace :** HarkLib.Net
* **File :** HarkLib.Net.dll

## Plan

- [Description](#description)
- [Usage](#usage)
- [Related classes](#related-classes)

## Description

A web resource is a directory or a file accessible by an interface similar to
[Apache Directory](http://3.bp.blogspot.com/_rhuioznu6Us/TBmeWAr_G2I/AAAAAAAAAFE/tKCclPXdq2M/s1600/apache.png). This class will allow the user to browse and download
files.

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

## Related classes

  * [[IWebResource|HarkLib.Net.IWebResource]]
  * [[WebDirectory|HarkLib.Net.WebDirectory]]
  * [[WebFile|HarkLib.Net.WebFile]]
