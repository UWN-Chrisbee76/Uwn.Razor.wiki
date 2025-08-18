# Bootstrap-based Components
These are components based on Bootstrap.  
If Bootstrap is not available in your Web App, many of these components are automatically rendered as plain HTML alternatives.

Whenever you encounter a `ChildContent` property, the component accepts embedded content, like this:
```html
<ModalDialog>
    <p>This is a modal dialog.</p>
</ModalDialog>
```
Here, the `p` element is the `ChildContent` of `ModalDialog`.

## AddNewButton
A link with the visual style of a "Add new" button.

**Namespace**: Uwn.Razor.Components.Bootstrap.Links  
**Inherits**: UwnComponentWithRouteBase

## ExternalLink
A link that indicates that the linked content is on an external site.

**Namespace**: Uwn.Razor.Components.Bootstrap.Links  
**Inherits**: UwnComponentBase  
**CSS Class**: "external"

|Property|Type|Description
|--|--|--
|ChildContent|`RenderFragment`|Inner content of the component
|Href|`string`|href for the link element

## ModalDialog
A modal dialog.

**Namespace**: Uwn.Razor.Components.Bootstrap.Modals  
**Inherits**: UwnComponentBase

|Property|Type|Description
|--|--|--
|ChildContent|`RenderFragment`|Inner content of the modal
|FullscreenMode|`ModalFullscreenModes`|Determines the fullscreen mode of the modal (default = `None`)
|IsAnimated|`bool`|Determines if the modal is animated (default = `True`)
|IsCentered|`bool`|Determines if the modal is centered (default = `True`)
|IsScrollable|`bool`|Determines if the modal is scrollable (default = `True`)
|Size|`ModalSizes`|Determines the size of the modal (default = `Default`)
|Title|`string`|(Optional) title for the modal
|HasOkCommand|`bool`|Determines if the modal has an "OK" button (default = `True`)
|OnOkCommand|`EventCallback<String>`|(Optional) Callback for the "OK" command
|OkCommandParameter|`string`|(Optional) Parameter for the OnOkCommand callback

## Pagination
A pagination nav bar.

**Namespace**: Uwn.Razor.Components.Bootstrap.Navs  
**Inherits**: UwnComponentBase

|Property|Type|Description
|--|--|--
|CurrentPage|`int`|The current page (starting at 1)
|NumberOfPages|`int`|The total number of pages
|MaximumNumberOfLinks|`int`|The maximum number of page links to show in the bar (default = 11)
|OnPageSelected|`EventCallback<int>`|Callback for the selection of a page

## Table
Tables for various purposes.

**Namespace**: Uwn.Razor.Components.Bootstrap.Tables  
**Inherits**: UwnComponentBase

|Property|Type|Description
|--|--
|ChildContent|`RenderFragment`|Inner content of the table
|Purpose|`TablePurposes`|Determines the table´s purpose

_Sub-content, which inherits 'Purpose' from the main Table_
- TableHead
- TableBody
- TableFoot

## Toast
A configurable toast message.

**Namespace**: Uwn.Razor.Components.Bootstrap.Toasts  
**Inherits**: UwnComponentBase

|Property|Type|Description
|--|--|--
|Style|`Styles`|Determines the style of the toast (default = `None`)
|Position|`Positions`|Determines the position of the toast (default = `None`)
|Icon|`string`|(Optional) Icon to show on the toast
|Header|`string`|(Optional) The toast´s header
|Content|`string`|(Optional) The toast´s content
|TriggerId|`string`|Trigger ID for the toast
|Delay|`int`|Delay (in ms) the toast will stay visible (default = 5000)
|DropShadow|`bool`|Determines if the toast should drop a shadow (default = `False`)
|HasCloseButton|`bool`|Determines if the toast should have a "Close" button (default = `True`)

_Sub-content, based on Toast_
- SuccessToast - for indicating success

## Tooltip
Provides a tooltip.

**Namespace**: Uwn.Razor.Components.Bootstrap  
**Inherits**: UwnComponentBase

|Property|Type|Description
|--|--|--
|ChildContent|`RenderFragment`|Inner content of the tooltip
|Placement|`Placements`|Determines the placement of the tooltip
|Content|`string`|Determines the content (title) of the tooltip
|ContentIsHtml|`bool`|Determines if the content is HTML (default = `False`)

## WaitIndicator
Provides a wait indicator - either inline, or fullscreen.

**Namespace**: Uwn.Razor.Components.Bootstrap  
**Inherits**: UwnComponentBase

|Property|Type|Description
|--|--|--
|Fullscreen|`bool`|Determines if the indicator should be full-screen (default = `False`)
|DisplayTime|`bool`|Determines if the indicator should show the waiting time that has passed (default = `True`)