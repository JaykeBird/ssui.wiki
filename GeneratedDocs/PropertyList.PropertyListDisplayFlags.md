[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyListDisplayFlags.md)
 
# PropertyListDisplayFlags `enum`

## Description
Represents what properties should be shown or hidden in a PropertyList, by checking the attributes set with the property.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyListDisplayFlags[[PropertyListDisplayFlags]]
  end
```

## Details
### Summary
Represents what properties should be shown or hidden in a PropertyList, by checking the attributes set with the property.

### Fields
#### HidePropertyListHide
##### Summary
Hides properties that have the PropertyListHide attribute ( [PropertyListHideAttribute](./GeneratedDocs/PropertyList.-PropertyListHideAttribute) ) set.

#### HideBrowseableFalse
##### Summary
Hides properties that have the Browseable or EditorBrowseable attributes set (and set to false or Never).

#### HideObsolete
##### Summary
Hides properties that have the Obsolete attribute set.

#### OnlyShowPropertyListShow
##### Summary
Only properties that have the PropertyListShow attribute ( [PropertyListShowAttribute](./GeneratedDocs/PropertyList.-PropertyListShowAttribute) ) will be displayed. This overrides all other flags.

#### ShowAll
##### Summary
Ignore attributes and display all properties in an object. This overrides all other flags.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
