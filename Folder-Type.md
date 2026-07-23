# Folder Type

A Folder value is a path to a folder, directory, or zip archive. It's the required input to the [Workdir](Workdir) container — see [Workdir Type](Workdir-Type) for how that container turns a Folder path into an active working directory — and it's also what [Folder Junction](Folder-Junction) picks between when choosing one of two possible folders coming from different execution pipelines.

## GUI Editor

The folder editor presents a browser for selecting the target folder, directory, or zip archive, or typing its path directly.

## EGO Script

A Folder constant is written in [EGO Script](EGO-Script) the same way as a [String](String-Type) literal, enclosed in double quotes:

```
"c:/data/"
```

## Automatic Conversions

- **Converted from**: [String Type](String-Type).
- **Converted to**: [String Type](String-Type).

See [Type System](Type-System) for the complete conversion reference across all types.
