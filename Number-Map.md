# Number Map

## Description

Placeholder used to register a map under a given number in the container it is placed inside. This functor produces no output itself: the enclosing container inspects its input ports and performs the actual registration.

This functor can be placed inside [Calculate Map](Calculate-Map), [Calculate Categorical Map](Calculate-Categorical-Map), [Select Map](Select-Map), and [Calculate Python Expression](Calculate-Python-Expression) (where map values are not currently supported, so connecting this hook to that container raises an error at runtime).

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Map | [Map Type](Map-Type) | Map to register in the container. |
| Map Number | [Positive Integer Value Type](Positive-Integer-Value-Type) | Number under which the map will be known inside the container. |

## Optional Inputs

None.

## Outputs

None.

## Group

[Map Algebra Supplementary](Functor-List#map-algebra-supplementary)

## Notes

This functor's banner shows "Map" followed by the value of Map Number.

Reports a warning if Map Number is provided through a connection rather than as a constant.

Placing this functor inside a container it is not designed for reports a warning, since it has no effect there.

## Internal Name

NumberMap
