[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/AutoCompleteBehavior.md)
 
# AutoCompleteBehavior `class`

## Description
Adds basic auto-complete behavior to text boxes via attached properties. Created by Nimgoble.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.AutoCompleteBehavior[[AutoCompleteBehavior]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`GetAutoCompleteIndicator`](#getautocompleteindicator)(`DependencyObject` obj)<br>Get the string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,<br>            auto-complete suggestions will be supplied once any text is typed into the TextBox. |
| `IEnumerable`&lt;`string`&gt; | [`GetAutoCompleteItemsSource`](#getautocompleteitemssource)(`DependencyObject` obj)<br>Return the string list/enumerable associated with a specified object; this list is used as the source for the auto complete list. |
| `StringComparison` | [`GetAutoCompleteStringComparison`](#getautocompletestringcomparison)(`DependencyObject` obj)<br>Get the string comparison method to utilize when supplying auto-completion suggestions. |
| `void` | [`SetAutoCompleteIndicator`](#setautocompleteindicator)(`DependencyObject` obj, `string` value)<br>Set the string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,<br>            auto-complete suggestions will be supplied once any text is typed into the TextBox. |
| `void` | [`SetAutoCompleteItemsSource`](#setautocompleteitemssource)(`DependencyObject` obj, `IEnumerable`&lt;`string`&gt; value) |
| `void` | [`SetAutoCompleteStringComparison`](#setautocompletestringcomparison)(`DependencyObject` obj, `StringComparison` value)<br>Set the string comparison method to utilize when supplying auto-completion suggestions. |

## Details
### Summary
Adds basic auto-complete behavior to text boxes via attached properties. Created by Nimgoble.

### Methods
#### GetAutoCompleteItemsSource
```csharp
public static IEnumerable<string> GetAutoCompleteItemsSource(DependencyObject obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |

##### Summary
Return the string list/enumerable associated with a specified object; this list is used as the source for the auto complete list.

#### SetAutoCompleteItemsSource
```csharp
public static void SetAutoCompleteItemsSource(DependencyObject obj, IEnumerable<string> value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |
| `IEnumerable`&lt;`string`&gt; | value |   |

#### GetAutoCompleteStringComparison
```csharp
public static StringComparison GetAutoCompleteStringComparison(DependencyObject obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |

##### Summary
Get the string comparison method to utilize when supplying auto-completion suggestions.

#### SetAutoCompleteStringComparison
```csharp
public static void SetAutoCompleteStringComparison(DependencyObject obj, StringComparison value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |
| `StringComparison` | value |   |

##### Summary
Set the string comparison method to utilize when supplying auto-completion suggestions.

#### GetAutoCompleteIndicator
```csharp
public static string GetAutoCompleteIndicator(DependencyObject obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |

##### Summary
Get the string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,
            auto-complete suggestions will be supplied once any text is typed into the TextBox.

#### SetAutoCompleteIndicator
```csharp
public static void SetAutoCompleteIndicator(DependencyObject obj, string value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |
| `string` | value |   |

##### Summary
Set the string that, when typed, activates the auto-completion suggestions, such as "@". If this is null or empty,
            auto-complete suggestions will be supplied once any text is typed into the TextBox.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
