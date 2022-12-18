[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/FileSelect.md)
 
FileSelect
==========

```
SolidShineUi.FileSelect
```

A control that provides a responsive and customizable UI for users to select files on their computer, similar to the "```input type="file"```" element in HTML.


## Constructors

### FileSelect


Create a new FileSelect control.

## Properties

### AllowMultipleFiles


Get or set if multiple files can be selected with the FileSelect. If false, only one file can be selected.


**Remarks:**

If you want to set a specific max number of files that can be selected, set this to "true" and then set the max value via the ```SelectedFiles.Capacity``` property.


### Background


Get or set the brush used for the background of the control.


### BackgroundDisabledBrush


Get or set the brush used for the background of the control (and button) when the control is disabled.


### BorderBrush


Get or set the brush used for the border around the edges of the control.


### BorderDisabledBrush


Get or set the brush used for the border of the control (and button) when the control is disabled.


### BrowseButtonText


Get or set the text displayed in the Browse button. The default value is "Browse...".


### ButtonBackground


Get or set the brush used for the background of the Browse button in the control.


### ButtonClickBrush


Get or set the brush used for the background of the Browse button while the mouse is clicking it.


### ButtonCornerRadius


Get or set how much rounding to apply to the Browse button inside the control. Settings the corners to 0 means no rounding is done; straight corners are shown.


### ButtonHighlightBrush


Get or set the brush used for the background of the Browse button while the mouse is over it.


### ButtonPlacement


Get or set the placement location of the Browse button. The button can be placed on any of the four edges of the control, or it can be hidden entirely.


### ColorScheme


Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control.


### CornerRadius


Get or set how much rounding to apply to the corners of the control. Setting the corners to 0 means no rounding is done; straight corners are shown.


### DisplayFilenames


Get or set if the filenames of the selected files are displayed. If true, then all selected files are displayed in a vertical list (with scrolling if needed).
If false, then only a count is displayed (i.e. "3 file(s) selected").


### FileFilter


Get or set the file filter used when selecting files. Use semicolons (;) to separate multiple extensions/filters (i.e. ```*.docx;*.xlsx;*.pptx```). Supports * and ? wildcards like Windows.


**Remarks:**

If the filter is changed after files have been selected, the existing selected files are not re-run against the new filter. This only applies to files added in afterwards.


### FileListPadding


Get or set the padding to put around the file list portion of the control (the portion that actually has the files listed).


**Remarks:**

This can be used to add some space between the Browse button and the list of files, in situations where the two in contact may lead to undesirable results.


### HorizontalScrollBarVisibility


Get or set the appearance of the horizontal scroll bar when displaying the list of filenames. Does nothing if ```DisplayFilenames``` is set to false.


### NoFilesSelectedMessage


Get or set the message displayed when no files have been selected. The default value is "(no files selected)".


### SelectedFiles


Get the list of files selected in this FileSelect. You can add or remove items from the collection, or set the collection's max size via the ```Capacity``` property.


### ShowIcon


Get or set if the file icons are shown for selected files.


### VerticalScrollBarVisibility


Get or set the appearance of the vertical scroll bar when displaying the list of filenames. Does nothing if ```DisplayFilenames``` is set to false.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### BrowseFiles


Display an OpenFileDialog for the user to select files.

### ClearAllSelectedFiles


Clears all files from the SelectedFiles list. No files are then selected.

### CopyFilenamesToClipboard


Copy the filenames for all the selected files to the clipboard. Each file path is on its own separate line.

**Exception:**
_System.InvalidOperationException_: No files are currently selected.

### FileMatchesFilter(string, System.String[])


Check if a file matches against a collection of filters.

**Parameters:**

_file_: The file path to check.

_filters_: The filters to check against. If using the FileFilter property, split the string via the <c>Split</c> function, splitting with the ";" delimiter.


### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### OpenContainingFoldersOfSelectedFiles


Open the containing folder in Windows Explorer for each of the selected files. If multiple files are in the same folder, that folder may be opened multiple times.

### OpenFilesForReading


Create a file stream for each selected file, which can be used for reading the files.

**Exception:**
_System.InvalidOperationException_: No files are currently selected.

### OpenFilesForWriting


Create a file stream for each selected file, which can be used for reading or writing the files.

**Exception:**
_System.InvalidOperationException_: No files are currently selected.

### SelectFiles(System.Collections.Generic.IEnumerable{System.String})


Select a list of files.

**Parameter:**
_files_: An enumeration of files, each string being a separate full path to a file.

**Remarks:**
If there is no file at the specified path, it is not selected.

### SelectFiles(string)


Select a file.

**Parameter:**
_file_: The full path to the file.

**Remarks:**
If there is no file at the specified path, it is not selected.

## Fields

### ColorSchemeProperty


A dependency property object backing the related ColorScheme property. See **SolidShineUi.FileSelect.ColorScheme** for more details.


### BrowseForFile

A WPF command that when executed, displays the Browse for Files dialog so a user can select one (or more) files.

### ClearSelectedFiles

A WPF command that when executed, clears all files from the SelectedFiles list. Only executable if there is one or more files currently selected.

### CopyFilenames

A WPF command that when executed, copies a list of the selected files to the clipboard. Only executable if there is one or more files currently selected.

### OpenContainingFolders

A WPF command that when executed, opens the containing folders of each selected file. Only executable if there is one or more files currently selected.

### RemoveSelectedFile

A WPF command that when executed, removes the specific file passed in through the command parameter. Only executable if the file is present in the list of selected files.

### ALL_FILES_FILTER


Defines the standard filter for displaying all files (as in, no filter is applied).


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### CornerRadiusChanged


Raised when the CornerRadius property is changed.


### SelectionChanged


Raised when the list of selected files is changed.


### AllowMultipleFilesChanged


Raised when the AllowMultipleFiles property is changed.


