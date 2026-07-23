# Null Value Type

A null value denotes the value that should be used to represent "no data" in a [Map](Map-Type) or [Categorical Map](Categorical-Map-Type). This value is related to the [cell type](Cell-Type) used to represent the map's cells.

## GUI Editor

![Graphical representation of the null value editor](image/null_value_editor.png)

The null value editor lets you select the default null value for the current cell type, or specify one explicitly.

## EGO Script

A null value constant is written in [EGO Script](EGO-Script) using the following syntax:

| Description | Representation |
| --- | --- |
| The default null value for the current [Cell Type](Cell-Type) | `.default` |
| A specified null value | [Real Value Type](Real-Value-Type) constant |

## Automatic Conversions

- **Converted from**: [Real Value Type](Real-Value-Type), [Integer Value Type](Integer-Value-Type), [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type), [Positive Integer Value Type](Positive-Integer-Value-Type), and [Boolean Value Type](Boolean-Value-Type).
- **Converted to**: None.

See [Type System](Type-System) for the complete conversion reference across all types.
