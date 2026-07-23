# Table Value Type

A table value is a generic holder for a single value that can be inserted into a table: it can hold either a [Real number](Real-Value-Type) or a [String](String-Type), but not both at once — which of the two it actually holds isn't fixed by the type itself, only by what was put into it.

## GUI Editor

![Graphical representation of the table value editor](image/table_value_editor.png)

The table value editor presents a field where either a number or a quoted string can be typed directly.

## EGO Script

Table values can be represented using the standard Dinamica EGO notation for [numbers](Real-Value-Type) and [strings](String-Type).

```
0.3456
-0.0134
3.14
0.0054
-1e-4
"string"
"string with \"quotes\""
```

## Automatic Conversions

- **Converted from**: [Real Value Type](Real-Value-Type), [Integer Value Type](Integer-Value-Type), [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type), [Positive Integer Value Type](Positive-Integer-Value-Type), [Name Type](Name-Type), [String Type](String-Type), [Generic Filename Type](Generic-Filename-Type), [Map Filename Type](Map-Filename-Type), [Table Filename Type](Table-Filename-Type), [Lookup Table Filename Type](Lookup-Table-Filename-Type), and [Weights Filename Type](Weights-Filename-Type).
- **Converted to**: [Integer Value Type](Integer-Value-Type), [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type), [Positive Integer Value Type](Positive-Integer-Value-Type), [Name Type](Name-Type), [Tuple Type](Tuple-Type), [Index Or Name Type](Index-Or-Name-Type), [Generic Filename Type](Generic-Filename-Type), [Map Filename Type](Map-Filename-Type), [Table Filename Type](Table-Filename-Type), [Lookup Table Filename Type](Lookup-Table-Filename-Type), and [Weights Filename Type](Weights-Filename-Type). [Real Value Type](Real-Value-Type) — can fail; only succeeds if the value actually holds a Real. [String Type](String-Type) — can fail; only succeeds if the value actually holds a String.

See [Type System](Type-System#how-automatic-conversion-works) for more on this conditional-conversion pattern, and for the complete conversion reference across all types.
