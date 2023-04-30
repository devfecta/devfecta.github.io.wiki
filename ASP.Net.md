[Learn ASP.NET](https://dotnet.microsoft.com/en-us/learn/aspnet)
### Check SDK Version
```
dotnet --list-sdks
```
[Blazor Homepage](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor)
### Install Blazor
```
dotnet new blazorserver -o BlazorApp --no-https -f <net6.0 or other version>
```
[MduBlazor Homepage](https://mudblazor.com)
### Add MudBlazor
```
dotnet add package MudBlazor
```
Add the following to _Imports.razor
```
@using MudBlazor
```
Add the following to the relevant sections of Program.cs
```
using MudBlazor.Services;
builder.Services.AddMudServices();
```