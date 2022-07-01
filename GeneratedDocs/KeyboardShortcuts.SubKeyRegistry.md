[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.SubKeyRegistry.md)
 
SubKeyRegistry
==============

```
SolidShineUi.KeyboardShortcuts.SubKeyRegistry
```

A key registry that has a master key registry that it syncs up with. Useful in scenarios where you want to have multiple layers of shortcuts, with only some layers being applicable at certain points.


## Constructors

### SubKeyRegistry(SolidShineUi.KeyboardShortcuts.KeyRegistry)


Create a SubKeyRegistry.

**Parameter:**
_master_: The master KeyRegistry to stay in sync with.

## Methods

### RegisterExistingShortcuts


Register all shortcuts into this SubKeyRegistry that are currently in the master KeyRegistry.

