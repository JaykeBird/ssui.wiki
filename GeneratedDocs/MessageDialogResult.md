[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MessageDialogResult.md)
 
# MessageDialogResult `enum`

## Description
Represents the result of the MessageDialog; specifically, which button that was clicked.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.MessageDialogResult[[MessageDialogResult]]
  end
```

## Details
### Summary
Represents the result of the MessageDialog; specifically, which button that was clicked.

### Remarks
Note that since the buttons can be relabeled via the [MessageDialog](./GeneratedDocs/MessageDialog).OkButtonText , [MessageDialog](./GeneratedDocs/MessageDialog).CancelButtonText , and other properties,
            the button names here may not directly relate to the labels that were given.

### Fields
#### OK
##### Summary
The OK button was clicked. This is the far-left button on the bottom of the dialog.

#### Cancel
##### Summary
The Cancel button was clicked. This is the far-right button on the bottom of the dialog.

#### Extra1
##### Summary
The first "extra" button was clicked. If visible, this is at the top of the list of buttons in the middle of the dialog.

#### Extra2
##### Summary
The second "extra" button was clicked. If visible, this is at the middle of the list of buttons in the middle of the dialog.

#### Extra3
##### Summary
The third "extra" button was clicked. If visible, this is at the bottom of the list of buttons in the middle of the dialog.

#### Discard
##### Summary
The Discard button was clicked. If visible, this button is in between the OK and Cancel buttons on the bottom of the dialog.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
