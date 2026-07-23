# Lookup Table Filename Type

A Lookup Table Filename is a filename referring to a lookup table file on disk. If no path is given, the file is located relative to the model script. The only valid extension is `.csv`.

## GUI Editor

The lookup table filename editor presents a file browser for selecting the target lookup table file, or typing its path directly.

## EGO Script

A Lookup Table Filename constant is written in [EGO Script](EGO-Script) the same way as a [String](String-Type) literal, enclosed in double quotes — see [Constants](EGO-Script#constants) for the general filename validation rules:

```
"c:/data/transition_rates.csv"
```

## Automatic Conversions

- **Converted from**: [String Type](String-Type), [Generic Filename Type](Generic-Filename-Type), and [Table Value Type](Table-Value-Type).
- **Converted to**: [String Type](String-Type), [Generic Filename Type](Generic-Filename-Type), and [Table Value Type](Table-Value-Type).

See [Type System](Type-System) for the complete conversion reference across all types.
