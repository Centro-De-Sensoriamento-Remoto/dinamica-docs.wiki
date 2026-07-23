# Index Or Name Type

An **Index Or Name** value holds either a numeric index or a name — never both at once. The index is a [Positive Integer](Positive-Integer-Value-Type); the name is a regular [Name](Name-Type).

## GUI Editor

![Graphical representation of the index or name editor](image/index_or_name_editor.png)

The index or name editor lets you enter either a positive integer index or a quoted name, matching whichever representation you need.

## EGO Script

Indices are positive integer values. Names are regular names enclosed in double quotes (`"`). The following examples are valid indices or names:

```
1
34
1000
"Amazon"
"North"
"landscape123"
"landscape_123"
"x1_and_a_name"
```

## Automatic Conversions

- **Converted from**: [Name Type](Name-Type), [Real Value Type](Real-Value-Type), [Integer Value Type](Integer-Value-Type), [Positive Integer Value Type](Positive-Integer-Value-Type), [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type), [String Type](String-Type), and [Table Value Type](Table-Value-Type).
- **Converted to**: [String Type](String-Type) — always succeeds, converting whichever representation is held (index or name) to its text form. [Name Type](Name-Type), [Real Value Type](Real-Value-Type), [Integer Value Type](Integer-Value-Type), [Positive Integer Value Type](Positive-Integer-Value-Type), and [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) — each of these can fail, since an Index Or Name value holds only one representation at a time: converting to Name Type only succeeds if the value actually holds a name, and converting to any of the four numeric types only succeeds if it actually holds an index.

See [Type System](Type-System) for the complete conversion reference across all types.
