[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/WildcardMatch.md)
 
WildcardMatch
=============

```
SolidShineUi.WildcardMatch
```

A class that can match a string against a given target string with wildcards (i.e. "d*g" can match "dig" or "dog" or "ding").


## Methods

### MatchesWildcard(string, string, bool)


Match a string against a given target string with wildcards ("*" and "?" are supported). See Remarks for details.

**Parameters:**

_text_: The string to test.

_wildcardString_: The string to match against, containing the wildcards.

_ignoreCase_: Set if letter casing is ignored while matching.


**Remarks:**

This function can match a string against a wildcard string.
Wildcards are used, for example, in Windows's file dialogs for file filters, as well as other places in Windows or MS-DOS where one or more files can be interacted with.
Supported wildcard characters are "*", which matches any number of characters, and "?", which matches just one character.
(For example, "d*g" will match both "dig" and "ding", where as "d?g" will only match "dig", and not "ding" or "dg".)
Regex (regular expressions) is a lot more powerful than what wildcards alone can provide, but regex strings can also be a lot more complicated to decipher.


This class was written by H.A. Sullivan.


### MatchesWildcard(string, string)


Match a string against a given target string with wildcards ("*" and "?" are supported). See Remarks for more details.

**Parameters:**

_text_: The string to test.

_wildcardString_: The string to match against, containing the wildcards.


**Remarks:**

This function can match a string against a wildcard string.
Wildcards are used, for example, in Windows's file dialogs for file filters, as well as other places in Windows or MS-DOS where one or more files can be interacted with.
Supported wildcard characters are "*", which matches any number of characters, and "?", which matches just one character.
(For example, "d*g" will match both "dig" and "ding", where as "d?g" will only match "dig", and not "ding" or "dg".)
Regex (regular expressions) is a lot more powerful than what wildcards alone can provide, but regex strings can also be a lot more complicated to decipher.


This class was written by H.A. Sullivan.


