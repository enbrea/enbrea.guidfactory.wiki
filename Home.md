## Introduction

**Enbrea.GuidFactory** is a .NET library for generating deterministic, name-based GUID/UUID values according to [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html).

+ Supports `.NET 10`, `.NET 9`, and `.NET 8`
+ Supports name-based UUID version 3 using MD5
+ Supports name-based UUID version 5 using SHA-1
+ Provides the standard DNS, URL, ISO OID, and X.500 namespaces
+ Generates the same UUID for the same namespace, name, and UUID version
+ Zero external dependencies

The implementation is based in part on code from the blog article [Generating a deterministic GUID](https://faithlife.codes/blog/2011/04/generating_a_deterministic_guid/).

## Installation

Install the package from [NuGet](https://www.nuget.org/packages/Enbrea.GuidFactory/) using the .NET CLI:

```shell
dotnet add package Enbrea.GuidFactory
```

Or using the Package Manager Console in Visual Studio:

```powershell
Install-Package Enbrea.GuidFactory
```

Or add the package reference directly to your project file:

```xml
<ItemGroup>
  <PackageReference Include="Enbrea.GuidFactory" Version="x.y.z" />
</ItemGroup>
```

Replace `x.y.z` with the desired package version.

## Getting started

The simplest way to create a deterministic GUID is to provide a namespace and a name:

```csharp
using Enbrea.GuidFactory;

var guid = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com");

Console.WriteLine(guid);
```

The default overload creates a UUID version 5 using SHA-1.

For the DNS namespace and the name `www.example.com`, the result is:

```text
2ed6657d-e927-568b-95e1-2665a8aea6a2
```

Calling the method again with the same namespace and name produces exactly the same GUID:

```csharp
var first = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com");
var second = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com");

Console.WriteLine(first == second); // True
```

This is the essential difference between deterministic UUIDs and values created with `Guid.NewGuid()`: deterministic UUIDs are derived from input data rather than being randomly generated.

## Choosing a UUID version

Enbrea.GuidFactory supports the two name-based UUID versions defined for this purpose:

Version        | Hash algorithm | Usage
-------------- | -------------- | -----
UUID version 3 | MD5            | Legacy name-based UUID generation
UUID version 5 | SHA-1          | Preferred name-based UUID generation

UUID version 5 is used by default:

```csharp
var guid = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com");
```

A version can also be selected explicitly:

```csharp
var guid = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com", GuidVersion.Version5);
```

To create a UUID version 3:

```csharp
var guid = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com", GuidVersion.Version3);
```

## Standard namespaces

Name-based UUIDs are generated within a namespace. The namespace ensures that identical names used for different purposes do not automatically produce identical UUIDs.

Enbrea.GuidFactory provides the standard namespaces defined for name-based UUID generation:

Property                        | Namespace
------------------------------- | ---------
`GuidGenerator.DnsNamespace`    | Fully-qualified domain names
`GuidGenerator.UrlNamespace`    | URLs
`GuidGenerator.IsoOidNamespace` | ISO object identifiers
`GuidGenerator.X500Namespace`   | X.500 distinguished names

For example, a domain name should normally use the DNS namespace:

```csharp
var guid = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com");
```

A URL can use the URL namespace:

```csharp
var guid = GuidGenerator.Create(GuidGenerator.UrlNamespace, "https://www.example.com/api");
```

The namespace is part of the UUID input. Consequently, using the same name with different namespaces produces different UUIDs:

```csharp
var dnsGuid = GuidGenerator.Create(GuidGenerator.DnsNamespace, "www.example.com");
var urlGuid = GuidGenerator.Create(GuidGenerator.UrlNamespace, "www.example.com");

Console.WriteLine(dnsGuid == urlGuid); // False
```

## Custom namespaces

Applications are not limited to the predefined namespaces. Any GUID can serve as a namespace identifier.

For example:

```csharp
var productNamespace = Guid.Parse("926b6b65-23e2-4f82-b3c7-31e70db007cc");
var productId = GuidGenerator.Create(productNamespace, "product-12345");
```

A custom namespace should itself be stable. Once UUIDs derived from it are persisted or exchanged with other systems, changing the namespace changes every UUID generated from the same names.

Custom namespaces are useful when identifiers need to be scoped to an application, tenant, entity type, import source, or other domain-specific context.

## Working with GuidGenerator

The `GuidGenerator` class contains the UUID generation methods and predefined namespace identifiers.

For more information, see:

- [[The GuidGenerator Class]]
