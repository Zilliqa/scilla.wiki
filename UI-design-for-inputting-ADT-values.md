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

