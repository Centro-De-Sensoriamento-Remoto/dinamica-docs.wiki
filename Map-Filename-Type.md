# Map Filename Type

A Map Filename is a filename referring to a map file on disk. The file's format is automatically selected based on the filename's extension, and if no path is given, the file is located relative to the model script.

## GUI Editor

The map filename editor presents a file browser for selecting the target map file, or typing its path directly.

## EGO Script

A Map Filename constant is written in [EGO Script](EGO-Script) the same way as a [String](String-Type) literal, enclosed in double quotes — see [Constants](EGO-Script#constants) for the general filename validation rules:

```
"c:/data/landscape.tif"
```

## Automatic Conversions

- **Converted from**: [String Type](String-Type), [Generic Filename Type](Generic-Filename-Type), and [Table Value Type](Table-Value-Type).
- **Converted to**: [Generic Filename Type](Generic-Filename-Type), [String Type](String-Type), and [Table Value Type](Table-Value-Type).

See [Type System](Type-System) for the complete conversion reference across all types.
