# Table Manager

## Description

Container that creates and manages the fragments and sub-tables corresponding to complete tables, letting tables be assembled incrementally from pieces produced at different points of a model.

## Inputs

None.

## Optional Inputs

None.

## Outputs

None.

## Internal Outputs

| Name | Type | Description |
| --- | --- | --- |
| Table Manager | [Table Manager Type](Table-Manager-Type) | Table manager instance, internally linked to the [Sub Table](Sub-Table), [Merge Sub Tables](Merge-Sub-Tables), and [Table Manager Value](Table-Manager-Value) functors placed inside this container. |

## Group

[Table](Functor-List#table)

## Notes

[Sub Table](Sub-Table) and [Merge Sub Tables](Merge-Sub-Tables) functors placed inside this container automatically bind their advanced Table Manager port to this container's internal output.

[Download an example model](https://dinamicaego.com/dokuwiki/lib/exe/fetch.php?media=regionmanagerexample.zip) demonstrating the use of Table Manager.

## Internal Name

TableManager
