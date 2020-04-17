# UI design for inputting ADT values

## Introduction:
This document proposes a UI for easy entry of Scilla ADT values, which are to be provided as inputs (in the form serialized JSONs) to Scilla. The document assumes that all primitive typed values are entered as plain text.

### Algebraic Data Types
ADTs in Scilla allow building composite types. Defined below is simple ADT for illustration.

```OCaml
type MyAdt =
  | MyConstructor1 of Int32 String
  | MyConstructor2 of ByStr20
  | MyConstructor3
```
An ADT is defined using one or more constructors (not to be confused with constructors from object-oriented languages). A value of type `MyAdt` is constructed using exactly one of these constructors. In this example, a `MyAdt` value constructed using `MyConstructor1` will contain a tuple comprised of an `Int32` value and a `String` value. A `MyAdt` value constructed using `MyConstructor3` on the other hand will not contain any further values inside it.

### Polymorphic ADTs
The example we saw previously defines an ADT whose composite types are fixed. A polymorphic ADT allows using type variables in place of concrete constituent types, for substitution later.

