NativeMethods
=============

```
SolidShineUi.NativeMethods
```

A small collection of methods to interact with native Windows libraries, used to modify window behavior or get file icons.


## Methods

### CreateRoundRectRgn(System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32)


Create a rounded rectangular region.

**Parameters:**

_x1_: The top-left corner's X coordinate.

_y1_: The top-left corner's Y coordinate.

_x2_: The bottom-right corner's X coordinate.

_y2_: The bottom-right corner's Y coordinate.

_cx_: The width of the ellipse used for rounded corners.

_cy_: The height of the ellipse used for rounded corners.


**Remarks:**
The region should be deleted once you're done using it. However, if you're using this region in conjunction with *M:SolidShineUi.NativeMethods.SetWindowRgn(System.IntPtr,System.IntPtr,System.Boolean)*,
the region doesn't need to be deleted as Windows will delete it for you when needed.

### DisableMaximizeAction(System.Windows.Window)


Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For *SolidShineUi.FlatWindow*, you'll want to update the CaptionDisplayType to remove the physical button.

### DisableMinimizeAction(System.Windows.Window)


Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For *SolidShineUi.FlatWindow*, you'll want to update the CaptionDisplayType to remove the physical button.

### DisableMinimizeAndMaximizeActions(System.Windows.Window)


Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For *SolidShineUi.FlatWindow*, you'll want to update the CaptionDisplayType to remove the physical buttons.

### GetDC(System.IntPtr)


Get a handle to the display context, either for a certain window or for the entire screen. This can be used to directly draw or get visual info for that particular context.

**Parameter:**
_hwnd_: The pointer to the item you want the display context for. Use <c>IntPtr.Zero</c> for the entire screen, or a window handle for that window.

**Parameters:**

_hwnd_: The pointer to the item you want the display context for. Use <c>IntPtr.Zero</c> for the entire screen, or a window handle for that window.


### GetLargeIcon(System.String)


Get an 32x32 image that is associated with a file.

**Parameter:**
_path_: The file to get the icon for.

**Parameters:**

_path_: The file to get the icon for.


### GetLargeIconHandle(System.String)


Get a handle for a large (32x32) icon associated with a file.

**Parameter:**
_path_: The file to get the icon for.

**Parameters:**

_path_: The file to get the icon for.


### GetPixel(System.IntPtr,System.Int32,System.Int32)


Get color info for a particular pixel in a display context.

**Parameters:**

_hdc_: The handle of the display context.

_nXPos_: The X position of the pixel.

_nYPos_: The Y position of the pixel.


### GetSmallIcon(System.String)


Get an 16x16 image that is associated with a file.

**Parameter:**
_path_: The file to get the icon for.

**Parameters:**

_path_: The file to get the icon for.


### GetSmallIconHandle(System.String)


Get a handle for a small (16x16) icon associated with a file.

**Parameter:**
_path_: The file to get the icon for.

**Parameters:**

_path_: The file to get the icon for.


### GetWindowLong(System.IntPtr,System.Int32)


Get this window's long value, which can be used for further modification.

**Parameters:**

_hWnd_: The handle of the window.

_nIndex_: The standard style of this window.


### HideMaximizeButton(System.IntPtr)


Hide/disable the maximize button, so that the window cannot be maximized.

**Parameter:**
_hwnd_: The handle to the window.

**Parameters:**

_hwnd_: The handle to the window.


### HideMaximizeButton(System.Windows.Window)


Hide/disable the maximize button, so that the window cannot be maximized.

**Parameter:**
_w_: The window to hide the button on.

**Parameters:**

_w_: The window to hide the button on.


### HideMinimizeAndMaximizeButtons(System.IntPtr)


Hide/disable the minimize and maximize buttons, so that the window cannot be maximized or minimized.

**Parameter:**
_hwnd_: The handle to the window.

**Parameters:**

_hwnd_: The handle to the window.


### HideMinimizeAndMaximizeButtons(System.Windows.Window)


Hide/disable the minimize and maximize buttons, so that the window cannot be maximized or minimized.

**Parameter:**
_w_: The window to hide the buttons on.

**Parameters:**

_w_: The window to hide the buttons on.


### HideMinimizeButton(System.IntPtr)


Hide/disable the minimize button, so that the window cannot be minimized (hidden in taskbar).

**Parameter:**
_hwnd_: The handle to the window.

**Parameters:**

_hwnd_: The handle to the window.


### HideMinimizeButton(System.Windows.Window)


Hide/disable the minimize button, so that the window cannot be minimized (hidden in taskbar).

**Parameter:**
_w_: The window to hide the button on.

**Parameters:**

_w_: The window to hide the button on.


### ReleaseDC(System.IntPtr,System.IntPtr)


Release the handle to the display context. Do this when you're done using the display context. Must be in the same thread that GetDC was called.

**Parameters:**

_hwnd_: 

_hdc_: 


### SetForegroundWindow(System.IntPtr)


Moves a specified window to the foreground.

**Parameter:**
_hWnd_: The handle of the window.

**Parameters:**

_hWnd_: The handle of the window.


### SetWindowLong(System.IntPtr,System.Int32,System.Int32)


Set this window's long value, which is used to modify features and abilities of this window.

**Parameters:**

_hWnd_: The handle of the window.

_nIndex_: The standard style of this window.

_dwNewLong_: The long to set for this window.


### SetWindowRgn(System.IntPtr,System.IntPtr,System.Boolean)


Set the region (location, size) of a window, using the handle of a created region.

**Parameters:**

_hWnd_: The handle of the window.

_hRgn_: The handle of the region.

_redraw_: Set if the window's redraw function should be called right after. If the window is visible, this typically should be "true".


### ShowWindow(System.IntPtr,System.Int32)


Displays the window of a specified handle.

**Parameters:**

_hWnd_: The handle of the window to show.

_nCmdShow_: A command associated with this action.


## Fields

### GWL_STYLE


The standard style for a window.


### WS_MAXIMIZEBOX


The integer value that points to the maximize button in a window.


### WS_MINIMIZEBOX


The integer value that points to the minimize button in a window.


