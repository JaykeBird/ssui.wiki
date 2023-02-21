[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MessageDialogImage.md)
 
# MessageDialogImage `enum`

## Description
The image to use when displaying a message dialog.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.MessageDialogImage[[MessageDialogImage]]
  end
```

## Details
### Summary
The image to use when displaying a message dialog.

### Fields
#### None
##### Summary
No image is displayed. This may be good for generic messages, but is not recommended for situations where the user should pay attention to the message.

#### Error
##### Summary
A white X on a red background is displayed. This is good for situations where an error or exception has occurred, or something isn't acting as intended.

#### Warning
##### Summary
An exclamation point on a yellow triangle is displayed. This is good when informing the user about potential errors or unintended side effects.

#### Question
##### Summary
A white question mark on a blue background is displayed. This is good when asking a question or when asking for confirmation for a routine task.

#### Hand
##### Summary
A white exclamation point on a blue background is displayed. This is good for when wanting to alert the user about something that isn't considered a warning.

#### Info
##### Summary
A white I on a blue background is displayed. This is good for generally informing the user about something, such as a task being completed or the response to a request.

#### Stop
##### Summary
A red stop sign is displayed. This is good for informing the user that this action isn't valid in the current state, or that an unavoidable major issue has occurred.

#### Lock
##### Summary
A yellow lock is displayed. This is good for situations where security or authentication are involved.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
