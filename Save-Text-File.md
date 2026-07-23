# Save Text File

## Description

Saves text to a file.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Text | [String Type](String-Type) | Text to be saved. |
| Filename | [Generic Filename Type](Generic-Filename-Type) | Name and path of the file the text is saved to. |

## Optional Inputs

| Name | Type | Description | Default Value |
| --- | --- | --- | --- |
| Suffix Digits | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Number of digits used to render Step as a filename suffix. If Step needs more digits than this, it is used unmodified. If zero, no suffix is added. This is an advanced port. | 2 |
| Step | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Model step that produced the file, appended to Filename as a numeric suffix; automatically bound to the innermost compatible container. This is an advanced port. | .none |
| Workdir | [Workdir Type](Workdir-Type) | Work directory Filename is relative to; may be a folder or a Zip archive. When not bound, the directory containing the script is used. This is an advanced port. | .none |

## Outputs

None.

## Group

[Input / Output](Functor-List#input--output)

## Notes

If Step is .none, the saved filename has no numeric suffix.

## Internal Name

SaveTextFile
