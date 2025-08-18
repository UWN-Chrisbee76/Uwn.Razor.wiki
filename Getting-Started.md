1. Find the `Uwn.Razor` package on NuGet
1. Add the package to your Blazor App project
1. Modify `Program.cs` (or the code file where you add Services to the `IServiceCollection` of your `WebApplicationBuilder`)
	1. On the `IServiceCollection` of your `WebApplicationBuilder`, call `AddLocalization()`
	1. On the `IServiceCollection` of your `WebApplicationBuilder`, call `AddSingleton<UwnCapabilitiesService>()` _(from `Uwn.Razor.Services`)_
1. In the `<head>` section of your main component, add `<script type="module" src="_content/Uwn.Razor/js/uwnComponentUtils.js"></script>`
1. In your main layout inherited from `LayoutComponentBase`
	1. Add a `<UwnRoot Settings="UwnSettings">` component, and place your `@Body` inside it
	1. In `@code`, add `protected UwnSettings UwnSettings { get; set; } = new();`
	1. In `OnInitialized`, initialize `UwnSettings`

Now you can use the Uwn.Razor components in any .razor component that is hosted inside `UwnRoot`.

**For more detailed information, see [[Examples]].**
