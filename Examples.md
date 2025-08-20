# Getting Started

This example will show you step by step how to add Uwn.Razor to a Blazor project, so that the components can be used in that project.

If you do not have a project yet
1. Open Visual Studio
1. Select File -> New -> Project
1. Select "Blazor Web App"
1. Name your project
1. Select ".NET 9" (or later) as the Framework
1. Select "Server" as the Interactive render mode

In your project
1. Install the "Uwn.Razor" NuGet package
1. Open "Program.cs"
   1. After `builder.Services.AddRazorComponents().AddInteractiveServerComponents()`
      1. Add `builder.Services.AddLocalization()`
      1. Add `builder.Services.AddSingleton<UwnCapabilitiesService>()`
1. Open "Components/App.razor"
   1. Inside `<head>´, add `<script type="module" src="_content/Uwn.Razor/js/uwnComponentUtils.js"></script>`
   1. Modify the `HeadOutlet` and `Routes` compontents to disable pre-rendering, as that would break JS interop: `@rendermode=@(new InteractiveServerRenderMode(prerender: false))`
1. Open "Components/Layout/MainLayout.razor"
   1. Place your `@Body` inside like this: `<UwnRoot Settings="UwnSettings">@Body</UwnRoot>`
   1. Configure your UwnSettings (see below)
1. Open "Components\_Imports.razor"
   1. Add injections for `NavigationManager`, `ProtectedLocalStorage`, `IWebHostEnvironment`, `IJSRuntime` (see below)

In addition, you might want to add `@using Uwn.Razor.Components` and the namespaced of the specific components you are going to use to your "Imports.razor"

...and that´s it. You´re done. You can now use Uwn.Razor components anywhere that´s covered by your `@Body`.

## Configuring UwnSettings

If you followed the above instructions, you have an `UwnRoot` component in your "MainLayout.razor". The component has a `Settings` parameter, that has not yet been defined.

In the `@code` section of your "MainLayout.razor", add a new property:
```csharp
protected UwnSettings UwnSettings { get; set; } = new();
```

Then configure the settings in `OnInitialized` or `OnInitializedAsync`:
```csharp
protected override void OnInitialized()
{
	UwnSettings.FontAwesomeIconPack = FA.IconPacks.Duotone;
	UwnSettings.FontAwesomeStyle = FA.Styles.Regular;
}
```

## Required Injections

These injections should be in your "_Imports.razor" file; the object name does not matter, but the injection types must be present.

```csharp
@inject Microsoft.AspNetCore.Components.NavigationManager NavigationManager
@inject Microsoft.AspNetCore.Components.Server.ProtectedBrowserStorage.ProtectedLocalStorage LocalStorage
@inject Microsoft.AspNetCore.Hosting.IWebHostEnvironment WebHostEnvironment
@inject Microsoft.JSInterop.IJSRuntime JsRuntime
```

# Component Examples

For examples of each component, how to use it, and what it offers, visit the demo website:  
https://razor-demo.ultimatewisdom.net/