# Extract Struct Tuple

## Description

Extracts a tuple stored in a Struct, such as the one returned by [Calculate R Expression](Calculate-R-Expression) or [Calculate Python Expression](Calculate-Python-Expression), by its name.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Struct | [Struct Type](Struct-Type) | Struct containing the tuple to extract. |
| Name | [String Type](String-Type) | Name under which the tuple is stored in the struct. |

## Optional Inputs

None.

## Outputs

| Name | Type | Description |
| --- | --- | --- |
| Tuple | [Tuple Type](Tuple-Type) | Extracted tuple. |

## Group

[Integration](Functor-List#integration)

## Notes

Raises an error if no tuple is stored under Name in Struct.

This functor's banner shows the value of Name.

## Internal Name

ExtractStructTuple
