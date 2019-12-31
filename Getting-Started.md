## Install
A version quite aligned to GitHub repository can be downloaded from [NuGet](https://www.nuget.org/packages/PickAll). It follows the command of **.NET Core**` CLI tool:
```sh
$ dotnet add package PickAll --version 0.17.0-alpha
```
This will install the specified version of **PickAll**.
In a similar way can be done from Visual Studio **Package Manager Console**:
```
PM> Install-Package PickAll -Version 0.17.0-alpha
```

## Context
Each a predefined set of searches or post processing events must occur on a search context. You can get one using `Default` preconfigured singleton:
**C#**:
```csharp
var context = SearchContext.Default;
```
This is the equivalent of:
```csharp
var context = SearchContext()
                  .With<Goolge>()
                  .With<DuckDuckGo>()
                  .With<Uniqueness>()
                  .With<Order>()
```