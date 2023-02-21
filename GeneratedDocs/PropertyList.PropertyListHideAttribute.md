[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyListHideAttribute.md)
 
# PropertyListHideAttribute `class`

## Description
An attribute that can be applied to properties; 
            when PropertyList loads an object, any properties in that object with this attribute are skipped.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyListHideAttribute[[PropertyListHideAttribute]]
  end
  subgraph System
System.Attribute[[Attribute]]
  end
System.Attribute --> SolidShineUi.PropertyList.PropertyListHideAttribute
```

## Details
### Summary
An attribute that can be applied to properties; 
            when PropertyList loads an object, any properties in that object with this attribute are skipped.

### Inheritance
 - `Attribute`

### Constructors
#### PropertyListHideAttribute
```csharp
public PropertyListHideAttribute()
```
##### Summary
Create a PropertyListHideAttribute.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
