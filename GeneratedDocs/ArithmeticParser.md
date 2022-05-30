ArithmeticParser
================

```
SolidShineUi.ArithmeticParser
```

Contains functionality to parse and evaluate math arithmetic expressions.


## Methods

### Evaluate(System.String)


Evaluate an arithmetic expression and output the result (i.e. "2+5" will output "7"). See remarks for more info on supported functions.

**Parameter:**
_input_: The arithmetic expression to evaluate.

**Parameters:**

_input_: The arithmetic expression to evaluate.


**Exception:**
_System.FormatException_: Thrown if the expression is not valid (contains unrecognized characters or a mismatched number of parantheses).

**Remarks:**
Supports addition, subtraction, multiplication, division, and exponents. Also supports parantheses (with implied multiplcation) and negative numbers.

Uses order of operations: exponents, division, multiplication, subtraction, addition.

Whitespace and new-line characters are removed prior to evaluation, and the literal characters ×, ⋅, and ÷ are replaced with their representations *, *, and /.

### IsValidString(System.String)


Check if a string can be parsed as an expression.

**Parameter:**
_input_: The string to parse.

**Parameters:**

_input_: The string to parse.


