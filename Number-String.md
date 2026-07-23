# Number String

## Description

Identifies a string by assigning a number to it, so that a container built to consume numbered strings — such as [Create String](Create-String) or [Select String](Select-String) — can pick it out by that number.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Value | [String Type](String-Type) | String to identify. |
| Value Number | [Positive Integer Value Type](Positive-Integer-Value-Type) | Number used to identify the string. |

## Optional Inputs

None.

## Outputs

None.

## Group

[Map Algebra Supplementary](Functor-List#map-algebra-supplementary)

## Notes

This functor must be placed directly inside one of the containers that consume numbered strings — [Create String](Create-String) or [Select String](Select-String). Placed anywhere else, it has no effect.

Value Number is normally set to a fixed constant chosen by the model author.

## Internal Name

NumberString
