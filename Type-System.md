# Type System

## Overview

Every port in the engine has a **type**, and a port accepts a value if it's exactly that type — or if some path leads from the value's actual type to the port's. That path works one of two ways: most of the time it's a registered conversion, actual logic that runs when the connection is made; a few times it's subtyping instead, where the source type is already, structurally, a value of the target type and nothing needs to run at all. This page lists both together in the same tables — see [Converters and subtyping](#converters-and-subtyping) below for how the two are told apart.

Each type here is implemented by a dedicated type class, named after the data it represents with a `Type` suffix: [Region Manager Type](Region-Manager-Type) is the class backing the region manager data, [Table Type](Table-Type) the class backing tables, and so on. This page refers to every type by that full class name and links each one to its own page.

See [Ports](EGO-Script#ports) on the EGO Script page for how a port's type governs what it can receive, and [Basic Data Flow](Basic-Data-Flow#functors-and-connections) for the general rule this page's conversions follow.

## How automatic conversion works

Automatic type conversion only happens when a value is **connected** from one port to another — a variable reference, or a functor call inlined directly into an argument. It never applies to a constant written directly into a port; a constant is instead parsed by the receiving port's own type-specific literal syntax, which accepts only that type's own literal form. See [Constants](EGO-Script#constants) for this rule in full.

**Conditional conversions.** Some conversions can fail outright, for two different reasons. The first is a mismatch between a generic holder's declared type and what it actually contains: converting an already-typed, known value never fails, but converting a generic holder type (such as [Table Value Type](Table-Value-Type)) does depend on what it actually contains. [Table Value Type](Table-Value-Type) → [String Type](String-Type) and [Table Value Type](Table-Value-Type) → [Real Value Type](Real-Value-Type) are the clearest examples: each only succeeds if the [Table Value Type](Table-Value-Type) value actually holds that type. Wrapping such a conversion in [Skip On Error](Skip-On-Error) turns the failure into a type test — see [Manipulating Tables and Lookup Tables](Manipulating-Tables-And-Lookup-Tables) for a full worked example of this pattern. The same conditional logic governs every type that converts to or from [Table Type](Table-Type) itself — see [Table format of table-shaped types](#table-format-of-table-shaped-types) below for the exact column layout each one expects.

The second reason is content validation: the source value's type is compatible, but its actual content doesn't satisfy the target type's constraints. [String Type](String-Type) → [Real Value Type](Real-Value-Type) is the clearest example — connecting the string `"test"` to a Real Value Type port fails outright, since `"test"` isn't parseable as a number, while `"3.14"` succeeds. The same content-validation governs every conversion that narrows the numeric chain in [Value types](#value-types) below: [Integer Value Type](Integer-Value-Type) → [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) fails for any negative input, for instance, since there's no way to represent it in the narrower type at all. The named filename converters ([String Type](String-Type) → [Map Filename Type](Map-Filename-Type) and similar) apply the same extension-checking rule [Constants](EGO-Script#constants) documents for literal filenames — confirmed for [Weights Filename Type](Weights-Filename-Type) (`.dcf`, `.txt`, `.csv`), [Table Filename Type](Table-Filename-Type) and [Lookup Table Filename Type](Lookup-Table-Filename-Type) (`.csv` for both), and [Kmz Filename Type](Kmz-Filename-Type) (`.kmz`). [Generic Filename Type](Generic-Filename-Type) is the exception: it accepts any extension, matching its role as a filename with no specific format requirement.

**Information loss.** Failing outright and losing information are two different things — a conversion that never fails can still be irreversible. [Real Value Type](Real-Value-Type) → [Integer Value Type](Integer-Value-Type) is the clearest example: it never fails, since every real number truncates to some integer, but the fractional part is simply dropped — `3.9` and `3.1` both become `3`, and neither the original value nor the fact that something was lost survives the conversion. The opposite case — guaranteed to succeed \*and\* fully recoverable — describes the widening direction of that same numeric chain instead; see [Value types](#value-types) below for exactly which steps are which. Every table from here on carries a **Notes** column stating this directly for the specific pair on that row; a plain `—` means this page has no confirmed failure or loss behavior for that conversion beyond the general rules above, not that the question doesn't apply.

**Sequencing.** A conversion **to [None Type](None-Type)** is registered for almost every type in the system. This isn't meant to transform data — it's what lets [sequence ports](EGO-Script#sequence-ports) accept a connection from any container's output regardless of what that container actually produces: connecting an output to a [None Type](None-Type)-typed input creates a dependency edge without needing the value itself, so the engine schedules the connected functor to run after the one that produced it. The types that support this are listed separately in [Sequencing](#sequencing) below, rather than repeated in every table.

### Converters and subtyping

A path from one type to another works one of two ways. Most entries in the tables below are **registered converters** — real conversion logic that runs when the connection is made, subject to the conditional-failure pattern above. A few are **subtyping** instead: the source type is already, structurally, a value of the target type, so a port declared for the target accepts it directly, with nothing to register and nothing to run. Both kinds appear together in the same tables from here on; every table has a **Notes** column stating how each specific entry behaves — subtyping, a possible failure, or information loss — so that looking up one conversion tells the whole story without cross-referencing this section.

Three relationships in this system work through subtyping:

- [Categorical Map Type](Categorical-Map-Type) is a subtype of [Map Type](Map-Type) — see [Map and raster types](#map-and-raster-types) below.
- [Table Type](Table-Type) and [Lookup Table Type](Lookup-Table-Type) are both subtypes of [Base Table Type](Base-Table-Type) — see [Table and Lookup Table types](#table-and-lookup-table-types) below.
- [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) is a subtype of [Integer Value Type](Integer-Value-Type), mirroring the actual mathematical relationship between the value sets: non-negative integers are a subset of all integers. [Positive Integer Value Type](Positive-Integer-Value-Type)'s relationship to Non Negative Integer Value Type, by contrast, runs through an ordinary registered converter rather than subtyping, even though the value sets nest the same way — see [Value types](#value-types) below for both, side by side.

## Value types

The chain running through [Positive Integer Value Type](Positive-Integer-Value-Type), [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type), [Integer Value Type](Integer-Value-Type), and [Real Value Type](Real-Value-Type) behaves differently depending on direction, and the Notes column below states each step's behavior directly. **Widening** — positive to non-negative to integer to real — only relaxes which values are allowed; the number itself never changes, so every registered step is both guaranteed to succeed and fully recoverable. (Non Negative Integer Value Type's own step to Integer Value Type isn't among these registered steps at all — it's the subtyping entry from [Converters and subtyping](#converters-and-subtyping) above, so the question of failing or losing information doesn't apply to it; nothing runs.) **Narrowing** the other way splits into two different behaviors: [Integer Value Type](Integer-Value-Type) → [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) and [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) → [Positive Integer Value Type](Positive-Integer-Value-Type) both fail outright if the value falls outside the narrower range — negative, or zero, respectively — since there's no way to represent those values in the target type at all. [Real Value Type](Real-Value-Type) → [Integer Value Type](Integer-Value-Type) is different again: it never fails, but it's lossy — the fractional part is simply truncated and can't be recovered. See [How automatic conversion works](#how-automatic-conversion-works) above for these two dimensions — failure and information loss — stated generally.

Five of these types also converge on [Null Value Type](Null-Value-Type) — not to be confused with [None Type](None-Type) above. Where None Type is the sequencing mechanism, Null Value Type is an ordinary type in its own right; converting to it always succeeds, and it converts onward only to None Type, nowhere else.

**Boolean conversions.** [Boolean Value Type](Boolean-Value-Type) converts from four of the numeric types below — Integer, Non-Negative Integer, Positive Integer, and Real — using a non-zero-is-true rule, and converts back out to Integer, Non-Negative Integer, Real, Null, and String, using True → 1 / False → 0 (or True → `"true"` / False → `"false"` for String). There is deliberately no Boolean Value Type → Positive Integer Value Type entry: False converts to zero, and zero has no valid representation in Positive Integer Value Type, so no converter is registered for that specific pair.

**Log Tag conversions.** [Log Tag Type](Log-Tag-Type) converts to and from the same four numeric types by the level's position number in [Log Tag Type](Log-Tag-Type)'s own table (e.g. Info is level 4, so Info ↔ 4 in either direction), and separately converts to String Type using the level's name rather than its number (Info → `"Info"`).

**Code conversions.** [Code Type](Code-Type) holds a script (for example, the Python expression in [Calculate Python Expression](Calculate-Python-Expression)), and its conversion to and from [String Type](String-Type) carries that script's own text — neither direction involves base64. Converting Code Type to String Type produces the script's textual representation; converting String Type to Code Type takes the string's text directly as the script, with no base64 encoding required on either side.

| From | To | Notes |
| --- | --- | --- |
| [Boolean Value Type](Boolean-Value-Type) | [Integer Value Type](Integer-Value-Type) | True → 1, False → 0 |
| [Boolean Value Type](Boolean-Value-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | True → 1, False → 0 |
| [Boolean Value Type](Boolean-Value-Type) | [Null Value Type](Null-Value-Type) | — |
| [Boolean Value Type](Boolean-Value-Type) | [Real Value Type](Real-Value-Type) | True → 1, False → 0 |
| [Boolean Value Type](Boolean-Value-Type) | [String Type](String-Type) | True → `"true"`, False → `"false"` |
| [Code Type](Code-Type) | [String Type](String-Type) | Produces the script's textual representation — not a base64 encoding |
| [Index Or Name Type](Index-Or-Name-Type) | [Integer Value Type](Integer-Value-Type) | Can fail — only succeeds if the value holds an index rather than a name |
| [Index Or Name Type](Index-Or-Name-Type) | [Name Type](Name-Type) | Can fail — only succeeds if the value holds a name rather than an index |
| [Index Or Name Type](Index-Or-Name-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Can fail — only succeeds if the value holds an index rather than a name |
| [Index Or Name Type](Index-Or-Name-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | Can fail — only succeeds if the value holds an index rather than a name |
| [Index Or Name Type](Index-Or-Name-Type) | [Real Value Type](Real-Value-Type) | Can fail — only succeeds if the value holds an index rather than a name |
| [Index Or Name Type](Index-Or-Name-Type) | [String Type](String-Type) | — |
| [Integer Value Type](Integer-Value-Type) | [Boolean Value Type](Boolean-Value-Type) | Zero → False, any non-zero value → True |
| [Integer Value Type](Integer-Value-Type) | [Enum Type](Enum-Type) | Can fail — only succeeds if the number matches a valid index in the target port's own enum definition (see [Enum Type](Enum-Type)) |
| [Integer Value Type](Integer-Value-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [Integer Value Type](Integer-Value-Type) | [Log Tag Type](Log-Tag-Type) | The number selects the level by its position in Log Tag Type's table (e.g. 4 → Info) |
| [Integer Value Type](Integer-Value-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Can fail — no valid target when the input is negative |
| [Integer Value Type](Integer-Value-Type) | [Null Value Type](Null-Value-Type) | — |
| [Integer Value Type](Integer-Value-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | Can fail — no valid target when the input isn't positive |
| [Integer Value Type](Integer-Value-Type) | [Real Value Type](Real-Value-Type) | Lossless — widening; every integer is exactly representable as a real |
| [Integer Value Type](Integer-Value-Type) | [String Type](String-Type) | — |
| [Log Tag Type](Log-Tag-Type) | [Integer Value Type](Integer-Value-Type) | Converts to the level's number (e.g. Info → 4) |
| [Log Tag Type](Log-Tag-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Converts to the level's number (e.g. Info → 4) |
| [Log Tag Type](Log-Tag-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | Can fail — no valid target when the level is Unconditional (numeric value 0); converts to the level's number otherwise (e.g. Info → 4). Registered in source as unconditional (no failure case), which appears to be a bug given the Unconditional case. |
| [Log Tag Type](Log-Tag-Type) | [Real Value Type](Real-Value-Type) | Converts to the level's number (e.g. Info → 4) |
| [Log Tag Type](Log-Tag-Type) | [String Type](String-Type) | Converts to the level's name, not its number (e.g. Info → `"Info"`) |
| [Name Type](Name-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [Name Type](Name-Type) | [String Type](String-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Integer Value Type](Integer-Value-Type) | **Subtyping** — no conversion runs; see Converters and subtyping |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Boolean Value Type](Boolean-Value-Type) | Zero → False, any non-zero value → True |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Enum Type](Enum-Type) | Can fail — only succeeds if the number matches a valid index in the target port's own enum definition |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Log Tag Type](Log-Tag-Type) | The number selects the level by its position in Log Tag Type's table (e.g. 4 → Info) |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Null Value Type](Null-Value-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | Can fail — no valid target when the input is zero |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Real Value Type](Real-Value-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [String Type](String-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Lossless — widening; the value itself is unchanged |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Boolean Value Type](Boolean-Value-Type) | Zero → False, any non-zero value → True — though a Positive Integer is never zero, so this always yields True in practice |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Enum Type](Enum-Type) | Can fail — only succeeds if the number matches a valid index in the target port's own enum definition |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Log Tag Type](Log-Tag-Type) | The number selects the level by its position in Log Tag Type's table (e.g. 4 → Info) |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Null Value Type](Null-Value-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Real Value Type](Real-Value-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [String Type](String-Type) | — |
| [Real Value Type](Real-Value-Type) | [Boolean Value Type](Boolean-Value-Type) | Zero → False, any non-zero value → True |
| [Real Value Type](Real-Value-Type) | [Enum Type](Enum-Type) | Can fail — only succeeds if the number matches a valid index in the target port's own enum definition |
| [Real Value Type](Real-Value-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [Real Value Type](Real-Value-Type) | [Integer Value Type](Integer-Value-Type) | Lossy — truncates the fractional part |
| [Real Value Type](Real-Value-Type) | [Log Tag Type](Log-Tag-Type) | The number selects the level by its position in Log Tag Type's table (e.g. 4 → Info) |
| [Real Value Type](Real-Value-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Can fail on negative input; lossy (truncates) otherwise |
| [Real Value Type](Real-Value-Type) | [Null Value Type](Null-Value-Type) | — |
| [Real Value Type](Real-Value-Type) | [Percent Type](Percent-Type) | — |
| [Real Value Type](Real-Value-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | Can fail when not positive; lossy (truncates) otherwise |
| [Real Value Type](Real-Value-Type) | [String Type](String-Type) | — |
| [Real Value Type](Real-Value-Type) | [Date Type](Date-Type) | — |
| [String Type](String-Type) | [Code Type](Code-Type) | Takes the string's text directly as the script — no base64 encoding required |
| [String Type](String-Type) | [Date Type](Date-Type) | — |
| [String Type](String-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [String Type](String-Type) | [Name Type](Name-Type) | — |
| [String Type](String-Type) | [Real Value Type](Real-Value-Type) | Can fail — the string must parse as a valid number (e.g. "test" fails, "3.14" succeeds) |

## Filename and text types

Filenames largely behave like [String Type](String-Type) with an extra validation step on the way in — see [Constants](EGO-Script#constants) for the extension-checking rules each filename type applies to its text. Every filename type here converts to and from String Type; most of them — Generic, Map, Table, Lookup Table, and Weights Filename Type — also convert to and from a generic [Table Value Type](Table-Value-Type) holder, the same generic-holder role Table Value Type plays for the table-shaped types further down this page. That direction is lossy in every case: going into Table Value Type discards the parent folder path and keeps only the filename itself, so round-tripping back out through String Type or another filename type does not restore the original folder. Folder Type, Kmz Filename Type, and [Projection Type](Projection-Type) are the exceptions: they connect only to String Type, not to Table Value Type.

| From | To | Notes |
| --- | --- | --- |
| [Folder Type](Folder-Type) | [String Type](String-Type) | — |
| [String Type](String-Type) | [Folder Type](Folder-Type) | — |
| [String Type](String-Type) | [Generic Filename Type](Generic-Filename-Type) | Always succeeds — accepts any extension |
| [String Type](String-Type) | [Map Filename Type](Map-Filename-Type) | — |
| [String Type](String-Type) | [Table Filename Type](Table-Filename-Type) | Can fail — extension must be `.csv` |
| [String Type](String-Type) | [Lookup Table Filename Type](Lookup-Table-Filename-Type) | Can fail — extension must be `.csv` |
| [String Type](String-Type) | [Weights Filename Type](Weights-Filename-Type) | Can fail — extension must be `.dcf`, `.txt`, or `.csv` |
| [String Type](String-Type) | [Kmz Filename Type](Kmz-Filename-Type) | Can fail — extension must be `.kmz` |
| [String Type](String-Type) | [Projection Type](Projection-Type) | Expects WKT (Well-Known Text) format |
| [Generic Filename Type](Generic-Filename-Type) | [String Type](String-Type) | — |
| [Generic Filename Type](Generic-Filename-Type) | [Map Filename Type](Map-Filename-Type) | — |
| [Generic Filename Type](Generic-Filename-Type) | [Table Filename Type](Table-Filename-Type) | Can fail — extension must be `.csv` |
| [Generic Filename Type](Generic-Filename-Type) | [Lookup Table Filename Type](Lookup-Table-Filename-Type) | Can fail — extension must be `.csv` |
| [Generic Filename Type](Generic-Filename-Type) | [Weights Filename Type](Weights-Filename-Type) | Can fail — extension must be `.dcf`, `.txt`, or `.csv` |
| [Generic Filename Type](Generic-Filename-Type) | [Table Value Type](Table-Value-Type) | Lossy — discards the parent folder path, keeping only the filename itself |
| [Map Filename Type](Map-Filename-Type) | [Generic Filename Type](Generic-Filename-Type) | — |
| [Map Filename Type](Map-Filename-Type) | [String Type](String-Type) | — |
| [Map Filename Type](Map-Filename-Type) | [Table Value Type](Table-Value-Type) | Lossy — discards the parent folder path, keeping only the filename itself |
| [Table Filename Type](Table-Filename-Type) | [String Type](String-Type) | — |
| [Table Filename Type](Table-Filename-Type) | [Generic Filename Type](Generic-Filename-Type) | — |
| [Table Filename Type](Table-Filename-Type) | [Table Value Type](Table-Value-Type) | Lossy — discards the parent folder path, keeping only the filename itself |
| [Lookup Table Filename Type](Lookup-Table-Filename-Type) | [String Type](String-Type) | — |
| [Lookup Table Filename Type](Lookup-Table-Filename-Type) | [Generic Filename Type](Generic-Filename-Type) | — |
| [Lookup Table Filename Type](Lookup-Table-Filename-Type) | [Table Value Type](Table-Value-Type) | Lossy — discards the parent folder path, keeping only the filename itself |
| [Weights Filename Type](Weights-Filename-Type) | [String Type](String-Type) | — |
| [Weights Filename Type](Weights-Filename-Type) | [Generic Filename Type](Generic-Filename-Type) | — |
| [Weights Filename Type](Weights-Filename-Type) | [Table Value Type](Table-Value-Type) | Lossy — discards the parent folder path, keeping only the filename itself |
| [Kmz Filename Type](Kmz-Filename-Type) | [String Type](String-Type) | — |
| [Table Value Type](Table-Value-Type) | [Map Filename Type](Map-Filename-Type) | — |
| [Table Value Type](Table-Value-Type) | [Table Filename Type](Table-Filename-Type) | Can fail — extension must be `.csv` |
| [Table Value Type](Table-Value-Type) | [Lookup Table Filename Type](Lookup-Table-Filename-Type) | Can fail — extension must be `.csv` |
| [Table Value Type](Table-Value-Type) | [Weights Filename Type](Weights-Filename-Type) | Can fail — extension must be `.dcf`, `.txt`, or `.csv` |
| [Table Value Type](Table-Value-Type) | [Generic Filename Type](Generic-Filename-Type) | — |
| [Projection Type](Projection-Type) | [String Type](String-Type) | Produces WKT (Well-Known Text) format |

## Table and Lookup Table types

[Table Type](Table-Type) sits at the center of this group. It and [Lookup Table Type](Lookup-Table-Type) are both subtypes of [Base Table Type](Base-Table-Type) — see [Converters and subtyping](#converters-and-subtyping) above — so their path back to Base Table Type, marked `Subtyping` in the Notes column below, needs no conversion at all, while the narrowing direction the other way round is an ordinary registered check against a specific shape. The rest of the table is more ordinary conversion territory: [Table Value Type](Table-Value-Type) moving to and from the scalar types a table cell can actually hold, and the individual value types converting into [Tuple Type](Tuple-Type) and [Table Cell Type](Table-Cell-Type) for use as keys and column declarations.

| From | To | Notes |
| --- | --- | --- |
| [Base Table Type](Base-Table-Type) | [Table Type](Table-Type) | Can fail — Base Table Type is a generic container; only succeeds if what it actually holds is already shaped like a Table |
| [Base Table Type](Base-Table-Type) | [Lookup Table Type](Lookup-Table-Type) | Can fail — Base Table Type is a generic container; only succeeds if what it actually holds is already shaped like a Lookup Table |
| [Lookup Table Type](Lookup-Table-Type) | [Base Table Type](Base-Table-Type) | **Subtyping** — no conversion runs; see Converters and subtyping |
| [Lookup Table Type](Lookup-Table-Type) | [Table Type](Table-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Lookup Table Group Type](Lookup-Table-Group-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Change Matrix Type](Change-Matrix-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Percent Matrix Type](Percent-Matrix-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Transition Matrix Type](Transition-Matrix-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Transition Set Type](Transition-Set-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Int Set Type](Int-Set-Type) | — |
| [Lookup Table Group Type](Lookup-Table-Group-Type) | [Table Type](Table-Type) | — |
| [Lookup Table Group Type](Lookup-Table-Group-Type) | [Base Table Type](Base-Table-Type) | — |
| [Lookup Table Group Type](Lookup-Table-Group-Type) | [Lookup Table Type](Lookup-Table-Type) | — |
| [Table Type](Table-Type) | [Base Table Type](Base-Table-Type) | **Subtyping** — no conversion runs; see Converters and subtyping |
| [Table Type](Table-Type) | [Lookup Table Type](Lookup-Table-Type) | — |
| [Table Type](Table-Type) | [Lookup Table Group Type](Lookup-Table-Group-Type) | — |
| [Table Type](Table-Type) | [Categorization Type](Categorization-Type) | — |
| [Table Type](Table-Type) | [Weights Of Evidence Skeleton Type](Weights-Of-Evidence-Skeleton-Type) | — |
| [Table Type](Table-Type) | [Change Matrix Type](Change-Matrix-Type) | — |
| [Table Type](Table-Type) | [Neighborhood Table Type](Neighborhood-Table-Type) | — |
| [Table Type](Table-Type) | [Percent Matrix Type](Percent-Matrix-Type) | — |
| [Table Type](Table-Type) | [Transition Function Parameter Matrix Type](Transition-Function-Parameter-Matrix-Type) | — |
| [Table Type](Table-Type) | [Transition Matrix Type](Transition-Matrix-Type) | — |
| [Table Type](Table-Type) | [Weights Type](Weights-Type) | — |
| [Table Value Type](Table-Value-Type) | [Tuple Type](Tuple-Type) | — |
| [Table Value Type](Table-Value-Type) | [Generic Filename Type](Generic-Filename-Type) | — |
| [Table Value Type](Table-Value-Type) | [Index Or Name Type](Index-Or-Name-Type) | — |
| [Table Value Type](Table-Value-Type) | [Integer Value Type](Integer-Value-Type) | — |
| [Table Value Type](Table-Value-Type) | [Name Type](Name-Type) | — |
| [Table Value Type](Table-Value-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | — |
| [Table Value Type](Table-Value-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | — |
| [Table Value Type](Table-Value-Type) | [Real Value Type](Real-Value-Type) | Can fail — only succeeds if the value actually holds a Real Value |
| [Table Value Type](Table-Value-Type) | [String Type](String-Type) | Can fail — only succeeds if the value actually holds a String |
| [Table Value Type](Table-Value-Type) | [Table Filename Type](Table-Filename-Type) | — |
| [Table Value Type](Table-Value-Type) | [Lookup Table Filename Type](Lookup-Table-Filename-Type) | — |
| [Table Value Type](Table-Value-Type) | [Weights Filename Type](Weights-Filename-Type) | — |
| [Table Value Type](Table-Value-Type) | [Map Filename Type](Map-Filename-Type) | — |
| [Integer Value Type](Integer-Value-Type) | [Table Cell Type](Table-Cell-Type) | — |
| [Integer Value Type](Integer-Value-Type) | [Table Value Type](Table-Value-Type) | — |
| [Integer Value Type](Integer-Value-Type) | [Tuple Type](Tuple-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Table Cell Type](Table-Cell-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Table Value Type](Table-Value-Type) | — |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Tuple Type](Tuple-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Table Cell Type](Table-Cell-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Table Value Type](Table-Value-Type) | — |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Tuple Type](Tuple-Type) | — |
| [Real Value Type](Real-Value-Type) | [Table Cell Type](Table-Cell-Type) | — |
| [Real Value Type](Real-Value-Type) | [Table Value Type](Table-Value-Type) | — |
| [Real Value Type](Real-Value-Type) | [Tuple Type](Tuple-Type) | — |
| [Name Type](Name-Type) | [Table Value Type](Table-Value-Type) | — |
| [Name Type](Name-Type) | [Tuple Type](Tuple-Type) | — |
| [String Type](String-Type) | [Table Value Type](Table-Value-Type) | — |
| [String Type](String-Type) | [Tuple Type](Tuple-Type) | — |

## Map and raster types

[Categorical Map Type](Categorical-Map-Type)'s path to [Map Type](Map-Type), marked `Subtyping` in the Notes column below, is the clearest example of subtyping on this page — see [Converters and subtyping](#converters-and-subtyping) above. A Categorical Map Type value converts automatically wherever a Map Type is expected, keeping its cells and null value intact and dropping only the guarantee that a categorization is attached; the reverse never happens automatically, since an arbitrary Map Type value isn't guaranteed to carry one — which is why there's no corresponding Map Type → Categorical Map Type entry at all. The rest of the table below is [Cell Type](Cell-Type)'s round trip with the numeric value types, and the two paths a categorical map takes toward its supporting data: its legend, as a [Categorization Type](Categorization-Type), and its spatial reference, as a [Projection Type](Projection-Type).

| From | To | Notes |
| --- | --- | --- |
| [Cell Type](Cell-Type) | [Real Value Type](Real-Value-Type) | Converts to the cell type's number (e.g. Signed 32 Bit Integer → 5) |
| [Cell Type](Cell-Type) | [Integer Value Type](Integer-Value-Type) | Converts to the cell type's number (e.g. Signed 32 Bit Integer → 5) |
| [Cell Type](Cell-Type) | [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | Converts to the cell type's number (e.g. Signed 32 Bit Integer → 5) |
| [Cell Type](Cell-Type) | [Positive Integer Value Type](Positive-Integer-Value-Type) | Can fail — no valid target when the cell type is 1 Bit Integer (numeric value 0); converts to the cell type's number otherwise (e.g. Signed 32 Bit Integer → 5). Registered in source as unconditional (no failure case), which appears to be a bug given the 1 Bit Integer case. |
| [Real Value Type](Real-Value-Type) | [Cell Type](Cell-Type) | The number selects the cell type by its position in Cell Type's table (e.g. 5 → Signed 32 Bit Integer) |
| [Integer Value Type](Integer-Value-Type) | [Cell Type](Cell-Type) | The number selects the cell type by its position in Cell Type's table (e.g. 5 → Signed 32 Bit Integer) |
| [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type) | [Cell Type](Cell-Type) | The number selects the cell type by its position in Cell Type's table (e.g. 5 → Signed 32 Bit Integer) |
| [Positive Integer Value Type](Positive-Integer-Value-Type) | [Cell Type](Cell-Type) | The number selects the cell type by its position in Cell Type's table (e.g. 5 → Signed 32 Bit Integer) |
| [Categorical Map Type](Categorical-Map-Type) | [Map Type](Map-Type) | **Subtyping** — no conversion runs; see Converters and subtyping |
| [Categorical Map Type](Categorical-Map-Type) | [Categorization Type](Categorization-Type) | — |
| [Categorical Map Type](Categorical-Map-Type) | [Projection Type](Projection-Type) | — |
| [Categorization Type](Categorization-Type) | [Table Type](Table-Type) | — |
| [Table Type](Table-Type) | [Categorization Type](Categorization-Type) | — |
| [Map Type](Map-Type) | [Projection Type](Projection-Type) | — |

## Simulation types

Every matrix-shaped type here — [Change Matrix Type](Change-Matrix-Type), [Percent Matrix Type](Percent-Matrix-Type), [Transition Matrix Type](Transition-Matrix-Type), and the rest — follows the same pattern: each one converts to and from a [Table Type](Table-Type) (or [Lookup Table Type](Lookup-Table-Type)) with one particular expected column layout, and converting between them is mostly a matter of adding or checking for that layout. This is a conversion relationship, not structural identity — [Neighborhood Table Type](Neighborhood-Table-Type) and [Weights Type](Weights-Type), for instance, have no editable constant of their own despite converting to and from Table Type; a value is obtained only from a producing functor or from this conversion. See [Table format of table-shaped types](#table-format-of-table-shaped-types) below for the exact columns each one expects.

| From | To | Notes |
| --- | --- | --- |
| [Change Matrix Type](Change-Matrix-Type) | [Lookup Table Type](Lookup-Table-Type) | — |
| [Change Matrix Type](Change-Matrix-Type) | [Table Type](Table-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Change Matrix Type](Change-Matrix-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Percent Matrix Type](Percent-Matrix-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Transition Matrix Type](Transition-Matrix-Type) | — |
| [Lookup Table Type](Lookup-Table-Type) | [Transition Set Type](Transition-Set-Type) | — |
| [Table Type](Table-Type) | [Change Matrix Type](Change-Matrix-Type) | — |
| [Table Type](Table-Type) | [Neighborhood Table Type](Neighborhood-Table-Type) | — |
| [Table Type](Table-Type) | [Percent Matrix Type](Percent-Matrix-Type) | — |
| [Table Type](Table-Type) | [Transition Function Parameter Matrix Type](Transition-Function-Parameter-Matrix-Type) | — |
| [Table Type](Table-Type) | [Transition Matrix Type](Transition-Matrix-Type) | — |
| [Table Type](Table-Type) | [Weights Type](Weights-Type) | — |
| [Percent Matrix Type](Percent-Matrix-Type) | [Lookup Table Type](Lookup-Table-Type) | — |
| [Percent Matrix Type](Percent-Matrix-Type) | [Table Type](Table-Type) | — |
| [Transition Matrix Type](Transition-Matrix-Type) | [Lookup Table Type](Lookup-Table-Type) | — |
| [Transition Matrix Type](Transition-Matrix-Type) | [Table Type](Table-Type) | — |
| [Transition Function Parameter Matrix Type](Transition-Function-Parameter-Matrix-Type) | [Table Type](Table-Type) | — |
| [Neighborhood Table Type](Neighborhood-Table-Type) | [Table Type](Table-Type) | — |
| [Elevation Graph Type](Elevation-Graph-Type) | [Neighborhood Table Type](Neighborhood-Table-Type) | — |
| [Elevation Graph Type](Elevation-Graph-Type) | [String Type](String-Type) | — |
| [Weights Type](Weights-Type) | [Table Type](Table-Type) | — |

## Calibration types

The one conversion pair here follows the same table-shaped logic as the simulation types above, though its exact column layout isn't confirmed — see the note in [Table format of table-shaped types](#table-format-of-table-shaped-types) below.

| From | To | Notes |
| --- | --- | --- |
| [Table Type](Table-Type) | [Weights Of Evidence Skeleton Type](Weights-Of-Evidence-Skeleton-Type) | — |
| [Weights Of Evidence Skeleton Type](Weights-Of-Evidence-Skeleton-Type) | [Table Type](Table-Type) | — |

## Table format of table-shaped types

Several of the types above convert to and from [Table Type](Table-Type) (or [Lookup Table Type](Lookup-Table-Type)) under one particular, expected column layout: converting to Table Type keeps the same rows but drops the type's special meaning, and converting from Table Type checks that the table actually has this shape — the same conditional-conversion pattern described above. As noted in Simulation types, this is strictly a conversion relationship: it doesn't imply the type has an editor or constant syntax matching Table Type's own. In fact, [Transition Matrix Type](Transition-Matrix-Type), [Change Matrix Type](Change-Matrix-Type), [Percent Matrix Type](Percent-Matrix-Type), [Transition Function Parameter Matrix Type](Transition-Function-Parameter-Matrix-Type), and [Weights Of Evidence Skeleton Type](Weights-Of-Evidence-Skeleton-Type) each have their own dedicated EGO Script literal syntax, keyed on `From->To` pairs rather than named columns — see each type's own page for its exact grammar. The engine registers an exact default format for most of these; key columns are marked `*` the way [Table Type](Table-Type) itself marks them. [Table Type's own Automatic Conversions section](Table-Type#automatic-conversions) and [Manipulating Tables and Lookup Tables](Manipulating-Tables-And-Lookup-Tables) both describe the Lookup Table Type row below in those same terms — its `*#real, #real` shape already matching what a single-value table needs.

| Type | Direction | Table format |
| --- | --- | --- |
| [Lookup Table Type](Lookup-Table-Type) | ↔ Table Type | `Key*` (Real), `Value` (Real) |
| [Categorization Type](Categorization-Type) | ↔ Table Type | `Value*` (Real), `Name` (String), `Color_Red` (Real), `Color_Green` (Real), `Color_Blue` (Real) — `Name` may be left blank when converting into a Categorization; it falls back to an auto-generated `class_N` (or `class_nN` for a negative value) |
| [Change Matrix Type](Change-Matrix-Type) | ↔ Table Type | `From*` (Real), `To*` (Real), `Cells` (Real) |
| [Percent Matrix Type](Percent-Matrix-Type) | ↔ Table Type | `From*` (Real), `To*` (Real), `Percent` (Real) |
| [Transition Matrix Type](Transition-Matrix-Type) | ↔ Table Type | `From*` (Real), `To*` (Real), `Rate` (Real) |
| [Transition Function Parameter Matrix Type](Transition-Function-Parameter-Matrix-Type) | ↔ Table Type | `From*` (Real), `To*` (Real), `Mean_Patch_Size` (Real), `Patch_Size_Variance` (Real), `Patch_Isometry` (Real) |
| [Neighborhood Table Type](Neighborhood-Table-Type) | ↔ Table Type | `Neighbor1*` (Real), `Neighbor2*` (Real), `Weight` (Real) |
| [Weights Type](Weights-Type) | ↔ Table Type | `From*` (Real), `To*` (Real), `Variable*` (String), `Range_Lower_Limit*` (Real), `Range_Upper_Limit*` (Real), `Weight` (Real) |
| [Weights Of Evidence Skeleton Type](Weights-Of-Evidence-Skeleton-Type) | ↔ Table Type | `From*` (Real), `To*` (Real), `Variable_Name*` (String), `Categorical` (Real), `Increment` (Real), `Minimum_Delta` (Real), `Maximum_Delta` (Real), `Tolerance_Angle` (Real) |

> **Note:** [Transition Set Type](Transition-Set-Type) is left out of this table on purpose — it converts one-way from [Lookup Table Type](Lookup-Table-Type) but never to or from [Table Type](Table-Type) directly, so it has no registered table format either. [Base Table Type](Base-Table-Type) and [Lookup Table Group Type](Lookup-Table-Group-Type) are left out for a different reason: neither has a fixed column layout to state — see [Table and Lookup Table types](#table-and-lookup-table-types) above for how each of them converts.

## Region types

[Region Manager Type](Region-Manager-Type) stands apart from every other type on this page: it has no automatic conversions to or from anything else. The only conversion registered for it at all is the sequencing conversion to [None Type](None-Type) described below.

## Sequencing

A conversion **to [None Type](None-Type)** — used to force an execution order between two functors rather than to transform a value, most visibly through the `sequenceInput`/`sequenceOutput` ports [EGO Script](EGO-Script#sequence-ports) exposes on most containers — is registered for the following types:

[Connection Info Type](Connection-Info-Type), [Boolean Value Type](Boolean-Value-Type), [Code Type](Code-Type), [Date Type](Date-Type), [Enum Type](Enum-Type), [Folder Type](Folder-Type), [Generic Filename Type](Generic-Filename-Type), [Image Expression Type](Image-Expression-Type), [Index Or Name Type](Index-Or-Name-Type), [Int Set Type](Int-Set-Type), [Integer Value Type](Integer-Value-Type), [Log Tag Type](Log-Tag-Type), [Name Type](Name-Type), [Non Negative Integer Value Type](Non-Negative-Integer-Value-Type), [Null Value Type](Null-Value-Type), [Percent Type](Percent-Type), [Positive Integer Value Type](Positive-Integer-Value-Type), [Real Value Type](Real-Value-Type), [String Type](String-Type), [Struct Type](Struct-Type), [Workdir Type](Workdir-Type), [Categorical Map Type](Categorical-Map-Type), [Categorization Type](Categorization-Type), [Cell Type](Cell-Type), [Kml Type](Kml-Type), [Kml Timeline Type](Kml-Timeline-Type), [Kmz Filename Type](Kmz-Filename-Type), [Map Type](Map-Type), [Map Filename Type](Map-Filename-Type), [Projection Type](Projection-Type), [Weights Of Evidence Skeleton Type](Weights-Of-Evidence-Skeleton-Type), [Change Matrix Type](Change-Matrix-Type), [Neighborhood Table Type](Neighborhood-Table-Type), [Percent Matrix Type](Percent-Matrix-Type), [Transition Function Parameter Matrix Type](Transition-Function-Parameter-Matrix-Type), [Transition Matrix Type](Transition-Matrix-Type), [Transition Set Type](Transition-Set-Type), [Weights Type](Weights-Type), [Weights Filename Type](Weights-Filename-Type), [Elevation Graph Type](Elevation-Graph-Type), [Region Manager Type](Region-Manager-Type), [Base Table Type](Base-Table-Type), [Lookup Table Type](Lookup-Table-Type), [Lookup Table Filename Type](Lookup-Table-Filename-Type), [Lookup Table Group Type](Lookup-Table-Group-Type), [Table Filename Type](Table-Filename-Type), [Table Type](Table-Type), [Table Manager Type](Table-Manager-Type), [Table Value Type](Table-Value-Type), [Tuple Type](Tuple-Type)
