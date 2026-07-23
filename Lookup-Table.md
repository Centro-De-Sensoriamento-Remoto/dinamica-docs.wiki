# Lookup Table

## Description

Declares a lookup table value that can be reused as the input to more than one functor, or used as a constant.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Constant | [Lookup Table Type](Lookup-Table-Type) | Lookup table value carried by this functor. |

## Optional Inputs

None.

## Outputs

| Name | Type | Description |
| --- | --- | --- |
| Object | [Lookup Table Type](Lookup-Table-Type) | The lookup table value provided as this functor's input. |

## Group

[Lookup Table](Functor-List#lookup-table)

## Notes

This functor passes its input value to its output unmodified, and can be used to feed the same lookup table into more than one functor, or to hold a constant lookup table.

## Internal Name

LookupTable
