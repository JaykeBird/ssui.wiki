[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyActionList.md)
 
KeyActionList
=============

```
SolidShineUi.KeyboardShortcuts.KeyActionList
```

A list of IKeyActions, used for loading a keyboard shortcuts settings file and associating the commands' IDs to their key actions. Also verifies that there are not multiple key actions with the same ID.


## Properties

### Item(System.String)


Get an IKeyAction with a particular ID.


## Methods

### Add(SolidShineUi.KeyboardShortcuts.IKeyAction)


Add an IKeyAction to the list. If an IKeyAction with the same ID is already on this list, this new IKeyAction is not added.

**Parameter:**
_action_: The IKeyAction to add.

### AddRange(System.Collections.Generic.IEnumerable{SolidShineUi.KeyboardShortcuts.IKeyAction})


Add a collection of IKeyAction items to this list. If an IKeyAction with the same ID is already on this list, the new IKeyAction is not added and is skipped.

**Parameter:**
_actions_: The collection of IKeyAction items to add.

### ContainsId(string)


Get if this list contains an IKeyAction with this ID.

**Parameter:**
_id_: 

### GetFromId(string)


Get an IKeyAction with a particular ID.

**Parameter:**
_id_: The ID to get.

**Exception:**
_System.InvalidOperationException_: Thrown if there is no item with this ID.

### Insert(int, SolidShineUi.KeyboardShortcuts.IKeyAction)


Inserts an IKeyAction to the list at the specified index. If an IKeyAction with the same ID is already on this list, this new IKeyAction is not inserted.

**Parameters:**

_index_: The zero-based index to insert the IKeyAction at.

_action_: The IKeyAction to add.


### InsertRange(int, System.Collections.Generic.IEnumerable{SolidShineUi.KeyboardShortcuts.IKeyAction})


Inserts a collection of IKeyAction items to the list at the specified index. If an IKeyAction with the same ID is already on this list, the new IKeyAction is not inserted and is skipped.

**Parameters:**

_index_: The zero-based index to insert the collection at.

_actions_: The collection of IKeyAction items to insert.


