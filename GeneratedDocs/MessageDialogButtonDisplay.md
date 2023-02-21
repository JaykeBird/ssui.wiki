[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MessageDialogButtonDisplay.md)
 
# MessageDialogButtonDisplay `enum`

## Description
Set how many buttons to display at the bottom of the dialog.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.MessageDialogButtonDisplay[[MessageDialogButtonDisplay]]
  end
```

## Details
### Summary
Set how many buttons to display at the bottom of the dialog.

### Remarks
[MessageDialogButtonDisplay](MessageDialogButtonDisplay).[Auto](#auto) is used by default; if [MessageDialogButtonDisplay](MessageDialogButtonDisplay).[Auto](#auto) is used, the [MessageDialog](./GeneratedDocs/MessageDialog).OkButtonText , [MessageDialog](./GeneratedDocs/MessageDialog).CancelButtonText , 
            and [MessageDialog](./GeneratedDocs/MessageDialog).DiscardButtonText properties determine which buttons are displayed.

### Fields
#### Auto
##### Summary
If set, uses the OkButtonText, CancelButtonText, and DiscardButtonText properties to determine which buttons should be displayed. 
            If a property is null or empty, then the corresponding button isn't displayed.

#### One
##### Summary
Display only one button, the OK button. Outputs as `MessageDialogResult.OK` when clicked.

#### Two
##### Summary
Display two buttons, the OK and Cancel buttons. Outputs as `MessageDialogResult.OK` or `MessageDialogResult.Cancel` when clicked.

#### Three
##### Summary
Display three buttons, the OK, Discard, and Cancel buttons. Outputs as `MessageDialogResult.OK` , `MessageDialogResult.Discard` or `MessageDialogResult.Cancel` when clicked.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
