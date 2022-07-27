[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MessageDialogButtonDisplay.md)
 
MessageDialogButtonDisplay
==========================

```
SolidShineUi.MessageDialogButtonDisplay
```

Set how many buttons to display at the bottom of the dialog.


## Fields

### Auto


If set, uses the OkButtonText, CancelButtonText, and DiscardButtonText properties to determine which buttons should be displayed.
If a property is null or empty, then the corresponding button isn't displayed.


### One


Display only one button, the OK button. Outputs as ```MessageDialogResult.OK``` when clicked.


### Two


Display two buttons, the OK and Cancel buttons. Outputs as ```MessageDialogResult.OK``` or ```MessageDialogResult.Cancel``` when clicked.


### Three


Display three buttons, the OK, Discard, and Cancel buttons. Outputs as ```MessageDialogResult.OK```, ```MessageDialogResult.Discard``` or ```MessageDialogResult.Cancel``` when clicked.


