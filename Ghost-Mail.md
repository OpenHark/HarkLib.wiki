# Ghost Mail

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

A ghost mail is a mail with custom headers.

## Structure

### Constructor(s)

| Scope | Method |
| --- | --- |
| public | GhostMail() |

### Propertie(s)

| Scope | Get | Set | Type | Name |
| --- | --- | --- | --- | --- |
| public | :heavy_check_mark: | :heavy_check_mark: | string | DestinationEMail |
| public | :heavy_check_mark: | :heavy_check_mark: | string | DestinationUser |
| public | :heavy_check_mark: |  | string | DestinationHost |
| public | :heavy_check_mark: |  | string | SourceHost |
| public | :heavy_check_mark: | :heavy_check_mark: | string | SourceUser |
| public | :heavy_check_mark: | :heavy_check_mark: | string | SourceEMail |
| public | :heavy_check_mark: | :heavy_check_mark: | string | Subject |
| public | :heavy_check_mark: | :heavy_check_mark: | string | Content |
| public | :heavy_check_mark: | :heavy_check_mark: | IPAddress | DestinationIP |
| public | :heavy_check_mark: | :heavy_check_mark: | int | DestinationPort |
| public | :heavy_check_mark: | :heavy_check_mark: | DateTime | Date |
| public | :heavy_check_mark: | :heavy_check_mark: | string | ContentType |
| public | :heavy_check_mark: | :heavy_check_mark: | Dictionary<string, string> | Headers |
| public | :heavy_check_mark: | :heavy_check_mark: | string | this[string name] |

### Method(s)

| Scope | Method | 
| --- | --- |
| protected | int WaitForResultCode(Stream stream) |
| public | string GetMessage() |
| public | void Send() |

## Usage

```csharp
GhostMail gm = new GhostMail();
gm.DestinationEMail = "source.user@gmail.com";
gm.DestinationUser = "Source User";
gm.SourceUser = "Dest User";
gm.SourceEMail = "dest.user@destination.domain.com";
gm.Subject = "subject";
gm.Content = "content...";

gm.Send(); // Send the email
```

Or, with less redundant code :

```csharp
GhostMail gm = new GhostMail()
{
    DestinationEMail = "source.user@gmail.com",
    DestinationUser = "Source User",
    SourceUser = "Dest User",
    SourceEMail = "dest.user@destination.domain.com",
    Subject = "subject",
    Content = "content..."
};

gm.Send(); // Send the email
```

If you want to add new headers, you can use 

```csharp
gm.Headers.Add("CustomHeader", "CustomValue");
gm.Headers["CustomHeader"] = "CustomValue";
gm["CustomHeader"] = "CustomValue";

Dictionary<string, string> customHeaders = /* [...] */
gm.Headers.AddRange(customHeaders);
```

If you want to see what will be the result of the data part :

```csharp
string data = gm.GetMessage();
Console.WriteLine(data);
```
