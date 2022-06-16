EnumComboBox
============

```
SolidShineUi.EnumComboBox
```

A ComboBox where the items are populated from an Enum.


## Constructors

### EnumComboBox


Create an EnumComboBox.

## Properties

### Enum


The enum to use with this EnumComboBox. When the Enum value is set, the ComboBox's items are changed to match the different values of the enum.


### SelectedEnumValue


Get or set the selected item of the EnumComboBox. To avoid casting, use the SelectedEnumValueAsEnum function.


## Methods

### SelectedEnumValueAsEnum``1


Get the selected item of the EnumComboBox, returned as a value of that enum.

## Events

### InternalEnumChanged


Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".


### EnumChanged


Raised when the Enum property is changed.


