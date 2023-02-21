[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyListShowAttribute.md)
 
# PropertyListShowAttribute `class`

## Description
An attribute that can be applied to properties; 
            if a PropertyList is set to only load properties with this attribute, all properties in an object are skipped unless they have this property.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyListShowAttribute[[PropertyListShowAttribute]]
  end
  subgraph System
System.Attribute[[Attribute]]
  end
System.Attribute --> SolidShineUi.PropertyList.PropertyListShowAttribute
```

## Details
### Summary
An attribute that can be applied to properties; 
            if a PropertyList is set to only load properties with this attribute, all properties in an object are skipped unless they have this property.

### Inheritance
 - `Attribute`

### Constructors
#### PropertyListShowAttribute
```csharp
public PropertyListShowAttribute()
```
##### Summary
Create a PropertyListShowAttribute.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
