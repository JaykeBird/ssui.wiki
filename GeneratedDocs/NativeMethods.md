[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/NativeMethods.md)
 
# NativeMethods `class`

## Description
A small collection of methods to interact with native Windows libraries, used to modify window behavior or get file icons.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.NativeMethods[[NativeMethods]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`DisableMaximizeAction`](#disablemaximizeaction)(`Window` w)<br>Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For [FlatWindow](./GeneratedDocs/FlatWindow) , you'll want to update the CaptionDisplayType to remove the physical button. |
| `void` | [`DisableMinimizeAction`](#disableminimizeaction)(`Window` w)<br>Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For [FlatWindow](./GeneratedDocs/FlatWindow) , you'll want to update the CaptionDisplayType to remove the physical button. |
| `void` | [`DisableMinimizeAndMaximizeActions`](#disableminimizeandmaximizeactions)(`Window` w)<br>Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For [FlatWindow](./GeneratedDocs/FlatWindow) , you'll want to update the CaptionDisplayType to remove the physical buttons. |
| `IntPtr` | [`GetDC`](#getdc)(`IntPtr` hwnd)<br>Get a handle to the display context, either for a certain window or for the entire screen. This can be used to directly draw or get visual info for that particular context. |
| `BitmapSource` | [`GetLargeIcon`](#getlargeicon)(`string` path)<br>Get an 32x32 image that is associated with a file. |
| `IntPtr` | [`GetLargeIconHandle`](#getlargeiconhandle)(`string` path)<br>Get a handle for a large (32x32) icon associated with a file. |
| `uint` | [`GetPixel`](#getpixel)(`IntPtr` hdc, `int` nXPos, `int` nYPos)<br>Get color info for a particular pixel in a display context. |
| `Color` | [`GetPixelColor`](#getpixelcolor)(`int` x, `int` y)<br>Get the color of a particular pixel on the screen. |
| `BitmapSource` | [`GetSmallIcon`](#getsmallicon)(`string` path)<br>Get an 16x16 image that is associated with a file. |
| `IntPtr` | [`GetSmallIconHandle`](#getsmalliconhandle)(`string` path)<br>Get a handle for a small (16x16) icon associated with a file. |
| `IntPtr` | [`GetSystemMenu`](#getsystemmenu)(`IntPtr` hWnd, `bool` bRevert)<br>Get the system menu for a particular window (this is the menu that contains the standard window controls, like Maximize, Move, or Close). |
| `int` | [`GetWindowLong`](#getwindowlong)(`IntPtr` hWnd, `int` nIndex)<br>Get this window's long value, which can be used for further modification. |
| `void` | [`HideMaximizeButton`](#hidemaximizebutton-12)(`...`)<br>Hide/disable the maximize button, so that the window cannot be maximized. |
| `void` | [`HideMinimizeAndMaximizeButtons`](#hideminimizeandmaximizebuttons-12)(`...`)<br>Hide/disable the minimize and maximize buttons, so that the window cannot be maximized or minimized. |
| `void` | [`HideMinimizeButton`](#hideminimizebutton-12)(`...`)<br>Hide/disable the minimize button, so that the window cannot be minimized (hidden in taskbar). |
| `int` | [`ReleaseDC`](#releasedc)(`IntPtr` hwnd, `IntPtr` hdc)<br>Release the handle to the display context. Do this when you're done using the display context. Must be in the same thread that GetDC was called. |
| `IntPtr` | [`SHGetFileInfo`](#shgetfileinfo)(`string` path, `uint` fattrs, ref `SHFILEINFO` sfi, `uint` size, `uint` flags) |
| `IntPtr` | [`SendMessage`](#sendmessage)(`IntPtr` hWnd, `int` msgType, `IntPtr` wParam, `IntPtr` lParam)<br>Send a message to a window. |
| `bool` | [`SetForegroundWindow`](#setforegroundwindow)(`IntPtr` hWnd)<br>Moves a specified window to the foreground. |
| `int` | [`SetWindowLong`](#setwindowlong)(`IntPtr` hWnd, `int` nIndex, `int` dwNewLong)<br>Set this window's long value, which is used to modify features and abilities of this window. |
| `bool` | [`ShowWindow`](#showwindow)(`IntPtr` hWnd, `int` nCmdShow)<br>Displays the window of a specified handle. |
| `int` | [`TrackPopupMenu`](#trackpopupmenu)(`IntPtr` hMenu, `uint` uFlags, `int` x, `int` y, `int` nReserved, `IntPtr` hWnd, `IntPtr` prcRect)<br>Display a menu on the screen, and return the index of the item that was selected from the menu. |

## Details
### Summary
A small collection of methods to interact with native Windows libraries, used to modify window behavior or get file icons.

### Nested types
#### Structures
 - `SHFILEINFO`

### Methods
#### ShowWindow
```csharp
public static bool ShowWindow(IntPtr hWnd, int nCmdShow)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hWnd | The handle of the window to show. |
| `int` | nCmdShow | A command associated with this action. |

##### Summary
Displays the window of a specified handle.

##### Returns


#### SetForegroundWindow
```csharp
public static bool SetForegroundWindow(IntPtr hWnd)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hWnd | The handle of the window. |

##### Summary
Moves a specified window to the foreground.

##### Returns


#### GetWindowLong
```csharp
public static int GetWindowLong(IntPtr hWnd, int nIndex)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hWnd | The handle of the window. |
| `int` | nIndex | The standard style of this window. |

##### Summary
Get this window's long value, which can be used for further modification.

##### Returns


#### SetWindowLong
```csharp
public static int SetWindowLong(IntPtr hWnd, int nIndex, int dwNewLong)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hWnd | The handle of the window. |
| `int` | nIndex | The standard style of this window. |
| `int` | dwNewLong | The long to set for this window. |

##### Summary
Set this window's long value, which is used to modify features and abilities of this window.

##### Returns


#### HideMaximizeButton [1/2]
```csharp
public static void HideMaximizeButton(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w | The window to hide the button on. |

##### Summary
Hide/disable the maximize button, so that the window cannot be maximized.

#### HideMaximizeButton [2/2]
```csharp
public static int HideMaximizeButton(IntPtr hwnd)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hwnd | The handle to the window. |

##### Summary
Hide/disable the maximize button, so that the window cannot be maximized.

#### HideMinimizeButton [1/2]
```csharp
public static void HideMinimizeButton(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w | The window to hide the button on. |

##### Summary
Hide/disable the minimize button, so that the window cannot be minimized (hidden in taskbar).

#### HideMinimizeButton [2/2]
```csharp
public static int HideMinimizeButton(IntPtr hwnd)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hwnd | The handle to the window. |

##### Summary
Hide/disable the minimize button, so that the window cannot be minimized (hidden in taskbar).

#### HideMinimizeAndMaximizeButtons [1/2]
```csharp
public static void HideMinimizeAndMaximizeButtons(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w | The window to hide the buttons on. |

##### Summary
Hide/disable the minimize and maximize buttons, so that the window cannot be maximized or minimized.

#### HideMinimizeAndMaximizeButtons [2/2]
```csharp
public static int HideMinimizeAndMaximizeButtons(IntPtr hwnd)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hwnd | The handle to the window. |

##### Summary
Hide/disable the minimize and maximize buttons, so that the window cannot be maximized or minimized.

#### DisableMaximizeAction
```csharp
public static void DisableMaximizeAction(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w |   |

##### Summary
Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For [FlatWindow](./GeneratedDocs/FlatWindow) , you'll want to update the CaptionDisplayType to remove the physical button.

#### DisableMinimizeAction
```csharp
public static void DisableMinimizeAction(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w |   |

##### Summary
Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For [FlatWindow](./GeneratedDocs/FlatWindow) , you'll want to update the CaptionDisplayType to remove the physical button.

#### DisableMinimizeAndMaximizeActions
```csharp
public static void DisableMinimizeAndMaximizeActions(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w |   |

##### Summary
Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For [FlatWindow](./GeneratedDocs/FlatWindow) , you'll want to update the CaptionDisplayType to remove the physical buttons.

#### SHGetFileInfo
```csharp
public static IntPtr SHGetFileInfo(string path, uint fattrs, ref SHFILEINFO sfi, uint size, uint flags)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path |   |
| `uint` | fattrs |   |
| `ref` `SHFILEINFO` | sfi |   |
| `uint` | size |   |
| `uint` | flags |   |

#### GetSmallIconHandle
```csharp
public static IntPtr GetSmallIconHandle(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The file to get the icon for. |

##### Summary
Get a handle for a small (16x16) icon associated with a file.

##### Returns


#### GetLargeIconHandle
```csharp
public static IntPtr GetLargeIconHandle(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The file to get the icon for. |

##### Summary
Get a handle for a large (32x32) icon associated with a file.

##### Returns


#### GetSmallIcon
```csharp
public static BitmapSource GetSmallIcon(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The file to get the icon for. |

##### Summary
Get an 16x16 image that is associated with a file.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Thrown if the icon cannot be created (such as there being no existing file in the given path) |

#### GetLargeIcon
```csharp
public static BitmapSource GetLargeIcon(string path)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path | The file to get the icon for. |

##### Summary
Get an 32x32 image that is associated with a file.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Thrown if the icon cannot be created (such as there being no existing file in the given path) |

#### GetDC
```csharp
public static IntPtr GetDC(IntPtr hwnd)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hwnd | The pointer to the item you want the display context for. Use `IntPtr.Zero` for the entire screen, or a window handle for that window. |

##### Summary
Get a handle to the display context, either for a certain window or for the entire screen. This can be used to directly draw or get visual info for that particular context.

##### Returns


#### ReleaseDC
```csharp
public static int ReleaseDC(IntPtr hwnd, IntPtr hdc)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hwnd |  |
| `IntPtr` | hdc |  |

##### Summary
Release the handle to the display context. Do this when you're done using the display context. Must be in the same thread that GetDC was called.

##### Returns


#### GetPixel
```csharp
public static uint GetPixel(IntPtr hdc, int nXPos, int nYPos)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hdc | The handle of the display context. |
| `int` | nXPos | The X position of the pixel. |
| `int` | nYPos | The Y position of the pixel. |

##### Summary
Get color info for a particular pixel in a display context.

##### Returns


#### GetPixelColor
```csharp
public static Color GetPixelColor(int x, int y)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | x | The X coordinate of the pixel. |
| `int` | y | The Y coordinate of the pixel. |

##### Summary
Get the color of a particular pixel on the screen.

##### Returns


#### SendMessage
```csharp
public static IntPtr SendMessage(IntPtr hWnd, int msgType, IntPtr wParam, IntPtr lParam)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hWnd | The handle of the window to send the message to. |
| `int` | msgType | The type of message to send. See https://learn.microsoft.com/en-us/windows/win32/winmsg/about-messages-and-message-queues for a list of types. |
| `IntPtr` | wParam | Data, metadata, or other info to send with the message. |
| `IntPtr` | lParam | Additional data, metadata, or other info to send with the message. |

##### Summary
Send a message to a window.

##### Remarks
If the message could not be sent, then GetLastError will return 5 (Access denied).
            Windows using SendMessage to communicate with each other should first use RegisterWindowMessage to get a unique message ID to use.

##### Returns
A pointer to a result, the contents of which will depend upon the message being sent.

#### GetSystemMenu
```csharp
public static IntPtr GetSystemMenu(IntPtr hWnd, bool bRevert)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hWnd | The handle of the window to get the menu for. |
| `bool` | bRevert | Set whether a brand-new system menu should be created, replacing the one currently used by the window. |

##### Summary
Get the system menu for a particular window (this is the menu that contains the standard window controls, like Maximize, Move, or Close).

##### Returns
The handle to the system menu. If a brand-new system menu was created, the handle will be null, and a new menu can instead be created.

#### TrackPopupMenu
```csharp
public static int TrackPopupMenu(IntPtr hMenu, uint uFlags, int x, int y, int nReserved, IntPtr hWnd, IntPtr prcRect)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IntPtr` | hMenu | The handle of the menu to display. |
| `uint` | uFlags | Flags to determine how the menu should appear and behave. See https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-trackpopupmenu#parameters |
| `int` | x | The x (horizontal) coordinate of the pixel to display the menu at (relative to the screen). |
| `int` | y | The y (vertical) coordinate of the pixel to display the menu at (relative to the screen). |
| `int` | nReserved | Not currently used, please just enter 0. |
| `IntPtr` | hWnd | The handle of the window that owns the menu, and will receive updates from the menu. |
| `IntPtr` | prcRect | Not currently used, please just enter IntPtr.Zero. |

##### Summary
Display a menu on the screen, and return the index of the item that was selected from the menu.

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
