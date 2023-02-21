[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/TabItem.md)
 
# TabItem `class`

## Description
A tab that can be added onto a [TabControl](./GeneratedDocs/TabControl) . Each tab has a title, icon, and close button by default.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.TabItem[[TabItem]]
  end
  subgraph System.Windows
System.Windows.DependencyObject[[DependencyObject]]
  end
System.Windows.DependencyObject --> SolidShineUi.TabItem
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`AllowDrop`](#allowdrop)<br>Get or set if this tab can be used as a target in drag-and-drop operations. | `get, set` |
| `bool` | [`CanClose`](#canclose)<br>Get or set if this tab can be closed via the UI (i.e. the close button). | `get, set` |
| `bool` | [`CanSelect`](#canselect)<br>Get or set whether this tab can be selected via UI. | `get, set` |
| `UIElement` | [`Content`](#content)<br>Get or set the content to display when this tab is selected. | `get, set` |
| `bool` | [`DisplayDirtyState`](#displaydirtystate)<br>Get or set if the tab should display the state of its IsDirty property. When set to true, an asterisk (*) will be added to the title when it is dirty. | `get, set` |
| `UIElement` | [`ExtraTabElement`](#extratabelement)<br>Get or set the element to display on the right side of the tab, next to the Close button. | `get, set` |
| `ImageSource` | [`Icon`](#icon)<br>Get or set the icon to display with this tab. | `get, set` |
| `bool` | [`IsDirty`](#isdirty)<br>Get or set if the tab is dirty. | `get, set` |
| `bool` | [`IsVisible`](#isvisible)<br>Get or set if this tab is visible in the UI. | `get, set` |
| `Thickness` | [`Padding`](#padding)<br>Get or set the padding (or space) applied around the tab's title and icon. (This does not set the padding for the content.) | `get, set` |
| `bool` | [`ShowIcon`](#showicon)<br>Get or set if an icon is shown for this tab. The icon section of the tab will be visible if this is true, even if there is no icon set. | `get, set` |
| `Brush` | [`TabBackground`](#tabbackground)<br>Get or set the brush displayed in the background of the tab. This will override the color of the TabControl itself, but transparency does allow the standard color to show through. | `get, set` |
| [`ContextMenu`](./GeneratedDocs/ContextMenu) | [`TabContextMenu`](#tabcontextmenu)<br>Get or set the menu that appears when you right-click on the tab in the TabControl. | `get, set` |
| `string` | [`Title`](#title)<br>Get or set the title of this tab. | `get, set` |
| `object` | [`ToolTip`](#tooltip)<br>Get or set the ToolTip to display when the mouse is hovering over this tab. | `get, set` |
| `Visibility` | [`Visibility`](#visibility)<br>Get or set if this tab is visually displayed in the UI. | `get, set` |

### Methods
#### Protected internal  methods
| Returns | Name |
| --- | --- |
| `void` | [`RaiseDragEvent`](#raisedragevent)(`string` ev, `DragEventArgs` e)<br>Instructs the TabItem to raise a particular drag-and-drop event, used internally to support drag-and-drop in TabControls. |
| `void` | [`RaiseGiveFeedbackEvent`](#raisegivefeedbackevent)(`GiveFeedbackEventArgs` e, `bool` preview)<br>Invoke the GiveFeedback event for drag-and-drop. |
| `void` | [`RaiseQueryContinueDragEvent`](#raisequerycontinuedragevent)(`QueryContinueDragEventArgs` e, `bool` preview)<br>Invoke the QueryContinueDrag event for drag-and-drop. |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`BringIntoView`](#bringintoview)()<br>Attempt to bring the current tab into view on the tab bar |
| `void` | [`Close`](#close)()<br>Close this tab (and remove it from the TabControl), if it is currently in a TabControl. |

## Details
### Summary
A tab that can be added onto a [TabControl](./GeneratedDocs/TabControl) . Each tab has a title, icon, and close button by default.

### Inheritance
 - `DependencyObject`

### Constructors
#### TabItem
```csharp
public TabItem()
```
##### Summary
Create a TabItem.

### Methods
#### RaiseDragEvent
```csharp
protected internal void RaiseDragEvent(string ev, DragEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | ev | The name of the event to raise. |
| `DragEventArgs` | e | The DragEventArgs to include with the event. |

##### Summary
Instructs the TabItem to raise a particular drag-and-drop event, used internally to support drag-and-drop in TabControls.

##### Remarks
Due to how the WPF architecture is set up, routed events are not possible within the TabItem class, and thus regular .NET events are used instead.
            This method allows visual representations of a TabItem (such as TabDisplayItem) to handle drag and drop events and hand them off to the TabItem.
            Although the TabItem and TabDisplayItem in Solid Shine UI don't support being a drag source by themselves (excepting to drag and drop tabs within
            a TabControl), the GiveFeedback and QueryContinueDrag events are present as well, in case it is needed by classes that inherit TabItem.
            See [TabItem](TabItem).RaiseGiveFeedbackEvent(System.Windows.GiveFeedbackEventArgs,System.Boolean) and [TabItem](TabItem).RaiseQueryContinueDragEvent(System.Windows.QueryContinueDragEventArgs,System.Boolean) for methods for raising those events.

#### RaiseGiveFeedbackEvent
```csharp
protected internal void RaiseGiveFeedbackEvent(GiveFeedbackEventArgs e, bool preview)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `GiveFeedbackEventArgs` | e | The GiveFeedbackEventArgs to pass to the event. |
| `bool` | preview | Determine if the PreviewGiveFeedback event should be raised, rather than GiveFeedback. |

##### Summary
Invoke the GiveFeedback event for drag-and-drop.

##### Remarks
See the remarks for [TabItem](TabItem).RaiseDragEvent(System.String,System.Windows.DragEventArgs) for more information.

#### RaiseQueryContinueDragEvent
```csharp
protected internal void RaiseQueryContinueDragEvent(QueryContinueDragEventArgs e, bool preview)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `QueryContinueDragEventArgs` | e | The QueryContinueDragEventArgs to pass to the event. |
| `bool` | preview | Determine if the PreviewQueryContinueDrag event should be raised, rather than QueryContinueDrag. |

##### Summary
Invoke the QueryContinueDrag event for drag-and-drop.

##### Remarks
See the remarks for [TabItem](TabItem).RaiseDragEvent(System.String,System.Windows.DragEventArgs) for more information.

#### Close
```csharp
public void Close()
```
##### Summary
Close this tab (and remove it from the TabControl), if it is currently in a TabControl.

##### Remarks
This function can be run regardless of the state of the `CanClose` property.

#### BringIntoView
```csharp
public void BringIntoView()
```
##### Summary
Attempt to bring the current tab into view on the tab bar

### Properties
#### Title
```csharp
public string Title { get; set; }
```
##### Summary
Get or set the title of this tab.

#### IsDirty
```csharp
public bool IsDirty { get; set; }
```
##### Summary
Get or set if the tab is dirty.

#### DisplayDirtyState
```csharp
public bool DisplayDirtyState { get; set; }
```
##### Summary
Get or set if the tab should display the state of its IsDirty property. When set to true, an asterisk (*) will be added to the title when it is dirty.

#### CanClose
```csharp
public bool CanClose { get; set; }
```
##### Summary
Get or set if this tab can be closed via the UI (i.e. the close button).

##### Remarks
This property does not prevent this tab being closed via other means, such as [TabItem](TabItem).[Close](#close) or [SelectableCollection&lt;T&gt;](./GeneratedDocs/SelectableCollectionT).Remove(`0) .

#### ShowIcon
```csharp
public bool ShowIcon { get; set; }
```
##### Summary
Get or set if an icon is shown for this tab. The icon section of the tab will be visible if this is true, even if there is no icon set.

#### CanSelect
```csharp
public bool CanSelect { get; set; }
```
##### Summary
Get or set whether this tab can be selected via UI.

#### Icon
```csharp
public ImageSource Icon { get; set; }
```
##### Summary
Get or set the icon to display with this tab.

#### TabBackground
```csharp
public Brush TabBackground { get; set; }
```
##### Summary
Get or set the brush displayed in the background of the tab. This will override the color of the TabControl itself, but transparency does allow the standard color to show through.

#### Content
```csharp
public UIElement Content { get; set; }
```
##### Summary
Get or set the content to display when this tab is selected.

#### Padding
```csharp
public Thickness Padding { get; set; }
```
##### Summary
Get or set the padding (or space) applied around the tab's title and icon. (This does not set the padding for the content.)

#### Visibility
```csharp
public Visibility Visibility { get; set; }
```
##### Summary
Get or set if this tab is visually displayed in the UI.

#### TabContextMenu
```csharp
public ContextMenu TabContextMenu { get; set; }
```
##### Summary
Get or set the menu that appears when you right-click on the tab in the TabControl.

#### AllowDrop
```csharp
public bool AllowDrop { get; set; }
```
##### Summary
Get or set if this tab can be used as a target in drag-and-drop operations.

##### Remarks
Note that this only sets if this tab can recieve data dropped onto it in the tab bar. The elements inside the tab can set their own AllowDrop property if you want to drop items inside the tab's contents.
             This property does not need to be set to allow tab drag-and-drop on the TabControl (for rearranging tabs). Tab drag-and-drop is controlled via the [TabControl](./GeneratedDocs/TabControl).[AllowTabDragDrop](#allowtabdragdrop) property.

#### ToolTip
```csharp
public object ToolTip { get; set; }
```
##### Summary
Get or set the ToolTip to display when the mouse is hovering over this tab.

#### ExtraTabElement
```csharp
public UIElement ExtraTabElement { get; set; }
```
##### Summary
Get or set the element to display on the right side of the tab, next to the Close button.

#### IsVisible
```csharp
public bool IsVisible { get; set; }
```
##### Summary
Get or set if this tab is visible in the UI.

### Events
#### InternalTitleChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalTitleChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### TitleChanged
```csharp
public event DependencyPropertyChangedEventHandler TitleChanged
```
##### Summary
Raised when the Title property is changed.

#### InternalIsDirtyChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalIsDirtyChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### IsDirtyChanged
```csharp
public event DependencyPropertyChangedEventHandler IsDirtyChanged
```
##### Summary
Raised when the IsDirty property is changed.

#### InternalDisplayDirtyStateChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalDisplayDirtyStateChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### DisplayDirtyStateChanged
```csharp
public event DependencyPropertyChangedEventHandler DisplayDirtyStateChanged
```
##### Summary
Raised when the DisplayDirtyState property is changed.

#### InternalCanCloseChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalCanCloseChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### CanCloseChanged
```csharp
public event DependencyPropertyChangedEventHandler CanCloseChanged
```
##### Summary
Raised when the CanClosed property is changed.

#### InternalShowIconChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalShowIconChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### ShowIconChanged
```csharp
public event DependencyPropertyChangedEventHandler ShowIconChanged
```
##### Summary
Raised when the ShowIcon property is changed.

#### InternalCanSelectChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalCanSelectChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### CanSelectChanged
```csharp
public event DependencyPropertyChangedEventHandler CanSelectChanged
```
##### Summary
Raised when the CanSelect property is changed.

#### InternalIconChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalIconChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### IconChanged
```csharp
public event DependencyPropertyChangedEventHandler IconChanged
```
##### Summary
Raised when the tab's icon is changed.

#### InternalTabBackgroundChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalTabBackgroundChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### TabBackgroundChanged
```csharp
public event DependencyPropertyChangedEventHandler TabBackgroundChanged
```
##### Summary
Raised when the tab's background is changed.

#### InternalContentChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalContentChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### ContentChanged
```csharp
public event DependencyPropertyChangedEventHandler ContentChanged
```
##### Summary
Raised when the tab's content property is changed.

#### InternalPaddingChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalPaddingChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### PaddingChanged
```csharp
public event DependencyPropertyChangedEventHandler PaddingChanged
```
##### Summary
Raised when the Padding property is changed.

#### InternalVisibilityChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalVisibilityChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### VisibilityChanged
```csharp
public event DependencyPropertyChangedEventHandler VisibilityChanged
```
##### Summary
Raised when the tab's visibility property is changed.

#### InternalAllowDropChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalAllowDropChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### AllowDropChanged
```csharp
public event DependencyPropertyChangedEventHandler AllowDropChanged
```
##### Summary
Raised when the AllowDrop property is changed.

#### DragEnter
```csharp
public event DragEventHandler DragEnter
```
##### Summary
Raised when data is dragged into the TabItem.

##### Remarks
This specifically is raised when data is dragged within a TabItem's visual representation (such as a TabDisplayItem).
            Note that this event is not raised when a tab is dragged over another tab.
            Due to how the WPF architecture is designed, this is not a routed event.

#### DragOver
```csharp
public event DragEventHandler DragOver
```
##### Summary
Raised when data is dragged within this TabItem. This event is raised continuously while the data is over the tab.

##### Remarks
This specifically is raised when data is dragged within a TabItem's visual representation (such as a TabDisplayItem).
            Note that this event is not raised when a tab is dragged over another tab.
            Due to how the WPF architecture is designed, this is not a routed event.

#### DragLeave
```csharp
public event DragEventHandler DragLeave
```
##### Summary
Raised when data is dragged out of this TabItem, and is not dropped.

##### Remarks
This specifically is raised when data is dragged within a TabItem's visual representation (such as a TabDisplayItem).
            Note that this event is not raised when a tab is dragged over another tab.
            Due to how the WPF architecture is designed, this is not a routed event.

#### Drop
```csharp
public event DragEventHandler Drop
```
##### Summary
Raised when data is dropped within this TabItem.

##### Remarks
This specifically is raised when data is dragged within a TabItem's visual representation (such as a TabDisplayItem).
            Note that this event is not raised when a tab is dragged over another tab.
            Due to how the WPF architecture is designed, this is not a routed event.

#### GiveFeedback
```csharp
public event GiveFeedbackEventHandler GiveFeedback
```
##### Summary
Raised while a drag-and-drop action is occurring, allowing feedback to be provided to the user and the drop target.

#### QueryContinueDrag
```csharp
public event QueryContinueDragEventHandler QueryContinueDrag
```
##### Summary
Raised while a drag-and-drop action is occurring, allowing the drag-and-drop to be cancelled in certain situations.

#### PreviewDragEnter
```csharp
public event DragEventHandler PreviewDragEnter
```
##### Summary
Raised when data is dragged into this TabItem. This is a tunneling version of the DragEnter event.

#### PreviewDragOver
```csharp
public event DragEventHandler PreviewDragOver
```
##### Summary
Raised when data is dragged within this TabItem. This is a tunneling version of the DragOver event.

#### PreviewDragLeave
```csharp
public event DragEventHandler PreviewDragLeave
```
##### Summary
Raised when data is dragged out of this TabItem, without being dropped. This is a tunneling version of the DragLeave event.

#### PreviewDrop
```csharp
public event DragEventHandler PreviewDrop
```
##### Summary
Raised when data is dropped within this TabItem. This is a tunneling version of the Drop event.

#### PreviewGiveFeedback
```csharp
public event GiveFeedbackEventHandler PreviewGiveFeedback
```
##### Summary
Raised while a drag-and-drop action is occurring, allowing feedback to be provided to the user and the drop target.
            This is a tunneling version of the GiveFeedback event.

#### PreviewQueryContinueDrag
```csharp
public event QueryContinueDragEventHandler PreviewQueryContinueDrag
```
##### Summary
Raised while a drag-and-drop action is occurring, allowing the drag-and-drop to be cancelled in certain situations.
            This is a tunneling version of the QueryContinueDrag event.

#### InternalToolTipChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalToolTipChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### ToolTipChanged
```csharp
public event DependencyPropertyChangedEventHandler ToolTipChanged
```
##### Summary
Raised when the tab's ToolTip property is changed.

#### InternalTabClosing
```csharp
protected internal event EventHandler InternalTabClosing
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### InternalBringIntoViewRequested
```csharp
protected internal event EventHandler InternalBringIntoViewRequested
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
