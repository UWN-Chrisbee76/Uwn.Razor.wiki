# Base Components
These are the abstract components that form the base of all other (specific) components provided by the library.  
Properties are inherited down to derived components.

Whenever you encounter a `ChildContent` property, the component accepts embedded content, like this:
```html
<UwnRoot Settings="MyUwnSettings">
    <button>Click me</button>
</UwnRoot>
```
Here, the `button` is the `ChildContent` of `UwnRoot`.

### UwnRoot
This is the root component under which all other Uwn.Razor components must be placed.  
It inherits its Settings to all child components.

**Namespace**: Uwn.Razor.Components  
**Inherits**: Microsoft.AspNetCore.Components.LayoutComponentBase  

|Property|Type|Description
|--|--|--
|ChildContent|`RenderFragment`|Inner content of the component
|Settings|`UwnSettings`|The settings for this component, and all its children

### UwnComponentBase
Abstract component that all other Uwn.Razor components are based on.

**Namespace**: Uwn.Razor.Components  
**Inherits**: Microsoft.AspNetCore.Components.ComponentBase  

|Property|Type|Description
|--|--|--
|AdditionalClassNames|`string`|(Optional) CSS class names that are to be added to the component´s default classes
|Id|`string`|(Optional) ID for the main HTML element of the component
|IsVisible|`bool`|(Optional) Determines if the component is visible (default = `True`)

### UwnComponentWithRouteBase
Abstract component that provides Route-related properties.

**Namespace**: Uwn.Razor.Components  
**Inherits**: UwnComponentBaseUwnComponentBase

|Property|Type|Description
|--|--|--
|Route|`string`|A Route
|IdString|`string`|(Optional) The string representation of an ID to append to the Route