[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/AutoCompleteBehavior.md)
 
AutoCompleteBehavior
====================

```
SolidShineUi.AutoCompleteBehavior
```

Adds basic auto-complete behavior to text boxes via attached properties. Created by Nimgoble.


## Methods

### GetAutoCompleteIndicator(System.Windows.DependencyObject)


Get the string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,
auto-complete suggestions will be supplied once any text is typed into the TextBox.

### GetAutoCompleteItemsSource(System.Windows.DependencyObject)


Return the string list/enumerable associated with a specified object; this list is used as the source for the auto complete list.

### GetAutoCompleteStringComparison(System.Windows.DependencyObject)


Get the string comparison method to utilize when supplying auto-completion suggestions.

### OnPreviewKeyDown(object, System.Windows.Input.KeyEventArgs)


Used for moving the caret to the end of the suggested auto-completion text.

**Parameters:**

_sender_: 

_e_: 


### OnTextChanged(object, System.Windows.Controls.TextChangedEventArgs)


Search for auto-completion suggestions.

**Parameters:**

_sender_: 

_e_: 


### SetAutoCompleteIndicator(System.Windows.DependencyObject, string)


Set the string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,
auto-complete suggestions will be supplied once any text is typed into the TextBox.

### SetAutoCompleteItemsSource(System.Windows.DependencyObject, System.Collections.Generic.IEnumerable{System.String})


Set the string list/enumerable used for the auto complete list for the specified object.

### SetAutoCompleteStringComparison(System.Windows.DependencyObject, System.StringComparison)


Set the string comparison method to utilize when supplying auto-completion suggestions.

## Fields

### AutoCompleteItemsSource


The collection to search for auto-complete matches from.


### AutoCompleteStringComparison


The string comparison method to utilize when supplying auto-completion suggestions.


### AutoCompleteIndicator


The string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,
auto-complete suggestions will be supplied once any text is typed into the TextBox.


