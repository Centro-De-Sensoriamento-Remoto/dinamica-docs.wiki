# Weights Filename Type

A Weights Filename is a filename referring to a file containing [Weights of Evidence](Weights-Type) coefficients or ranges. The file's format is automatically selected based on the filename's extension, and if no path is given, the file is located relative to the model script. Valid extensions are `.dcf`, `.txt`, and `.csv`.

## GUI Editor

The weights filename editor presents a file browser for selecting the target weights file, or typing its path directly.

## EGO Script

A Weights Filename constant is written in [EGO Script](EGO-Script) the same way as a [String](String-Type) literal, enclosed in double quotes — see [Constants](EGO-Script#constants) for the general filename validation rules:

```
"c:/data/deforestation_weights.csv"
```

## Automatic Conversions

- **Converted from**: [String Type](String-Type), [Generic Filename Type](Generic-Filename-Type), and [Table Value Type](Table-Value-Type).
- **Converted to**: [String Type](String-Type), [Generic Filename Type](Generic-Filename-Type), and [Table Value Type](Table-Value-Type).

See [Type System](Type-System) for the complete conversion reference across all types.
