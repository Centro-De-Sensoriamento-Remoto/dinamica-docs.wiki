# Extract Struct Number

## Description

Extracts a number stored in a Struct, such as the one returned by [Calculate R Expression](Calculate-R-Expression) or [Calculate Python Expression](Calculate-Python-Expression), by its name.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Struct | [Struct Type](Struct-Type) | Struct containing the number to extract. |
| Name | [String Type](String-Type) | Name under which the number is stored in the struct. |

## Optional Inputs

None.

## Outputs

| Name | Type | Description |
| --- | --- | --- |
| Number | [Real Value Type](Real-Value-Type) | Extracted number. |

## Group

[Integration](Functor-List#integration)

## Notes

Raises an error if no number is stored under Name in Struct.

This functor's banner shows the value of Name.

## Internal Name

ExtractStructNumber
