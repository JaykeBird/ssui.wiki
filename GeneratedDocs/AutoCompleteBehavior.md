AutoCompleteBehavior
====================

```
SolidShineUi.AutoCompleteBehavior
```

Adds basic auto-complete behavior to text boxes via attached properties. Created by Nimgoble.


## Methods

### GetAutoCompleteItemsSource(System.Windows.DependencyObject)


Return the string list/enumerable associated with a specified object; this list is used as the source for the auto complete list.

### OnPreviewKeyDown(System.Object,System.Windows.Input.KeyEventArgs)


Used for moving the caret to the end of the suggested auto-completion text.

**Parameters:**

_sender_: 

_e_: 


### OnTextChanged(System.Object,System.Windows.Controls.TextChangedEventArgs)


Search for auto-completion suggestions.

**Parameters:**

_sender_: 

_e_: 


### SetAutoCompleteItemsSource(System.Windows.DependencyObject,System.Collections.Generic.IEnumerable{System.String})


Set the string list/enumerable used for the auto complete list for the specified object.

## Fields

### AutoCompleteItemsSource


The collection to search for matches from.


### AutoCompleteStringComparison


Whether or not to ignore case when searching for matches.


### AutoCompleteIndicator


What string should indicate that we should start giving auto-completion suggestions.  For example: @
If this is null or empty, auto-completion suggestions will begin at the beginning of the textbox's text.


