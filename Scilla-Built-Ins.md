Here we enumerate the built-in data types and their operations, as well as the standard library.

## Primitive types

For built-in primitive data types and operations on them, check the following [implementation](https://github.com/Zilliqa/scilla/blob/master/src/lang/eval/BuiltIns.ml).

### Built-ins operations on primitive types currently supported
#### Strings

* `eq s1 s1` : Is `String s1` equal to `String s2`. Returns `Bool`.
* `concat s1 s2` : Concatenate `String s1` with `String s2`. Returns `String`.
* `substr s1 i2 i2` : Extract sub-string of `String s2` starting from position `Int i1` with length `Int i2`. Returns `String`.

#### Hashes

In the below description, `Any` can be `Int`, `String`, `Address` or `Hash`.

* `eq h1 h2`: Is `Hash h1` equal to `Hash h2`. Returns `Bool`.
* `dist h1 h2`: The distance between `Hash h1` and `Hash h2`. Returns `Int`.
* `sha256 x` : The SHA256 hash of value `Any x`. Returns `Hash`.

#### Maps

In the below description, `Any` can be `Int`, `String`, `Address`, `Hash` or `Map`

* `put m k v`: Insert `Any k` key and value `Any v` into `Map m`. Returns a new `Map`.
* `get m k`: In `Map m`, for key `Any k`, return the associated value as `Option Any v`. The returned value is `None` if `k` is not in the map `m`.
* `remove`: Remove `Any k` key and it's associated value `Any v` from the map. Returns a new updated `Map`.
* `contains`: Is `Any k` key and it's associated value `Any v` present in the map? Returns `Bool`.

TODO: Implement iterators over maps -- what are they?

* `map_to_list` - A map to a list of key-value pairs

#### Int

For all `Int` operations, there are two `Int` inputs.

* `eq i1 i2`: Is `i1` equal to `i2. Returns `Int`.
* `add i1 i2`: Add integer values `i1` and `i2`. Returns `Int`.
* `sub i1 i2`: Subtract `i2` from `i1`. Returns `Int`.
* `mul i1 i2`: Integer product of `i1` and `i2`. Returns `Int`.
* `lt i1 i2`: Is `i1` lesser than `i2`. Returns `Bool`.

#### Addresses

* `eq a1 a2`: Is `Address a1` equal to `Address a2`. Returns `Bool`.

#### Block Numbers

* `eq b1 b2`: Is `BNum b1` equal to `BNum b2`. Returns `Bool`.
* `blt b1 b2`: Is `BNum b1` less than `BNum b2`. Returns `Bool`.
* `badd b1 i1`: Add `Int i1` to `BNum b1`. Returns `BNum`.

## Algebraic Data Types

### Recursion primitives

At the moment, Scilla features the following folding principles (structural recursion primitives) for `Nat`s and `List`s:

```
nat_fold : forall 'T, ('T -> Nat -> 'T) -> 'T -> Nat -> 'T
list_foldl: forall 'A . forall 'B . ('B -> 'A -> 'B) -> 'B -> (List 'A) -> 'B
list_foldr: forall 'A . forall 'B . ('A -> 'B -> 'B) -> 'B -> (List 'A) -> 'B
```

Check the [Tutorial](https://github.com/Zilliqa/scilla/wiki/Folds) for more intuition and examples.

### Derived standard library

Here we enumerate a series of functions, which are implemented as a part of the standard library via the built-in functions and recursion primitives. Those are going to be verified and made available for any Scilla program, so the clients wouldn't have to reinvent a wheel every time.

* `list_map`
* `list_filter`
* `list_head` -- returns option
* `list_tail` -- returns option
* `list_append` -- linear complexity (on first list) via fold-left
* `list_reverse` -- linear complexity via fold-left
* `list_flatten`
* `replicate` (a constant value `n` times)
* `list_length`
* `list_eq` (should take a function for equality)
* `list_mem` (should take a function for equality) -- checks whether an element is in the list
* `list_forall` (should take a predicate) -- checks whether all elements satisfy a predicate
* `list_exists` (should take a predicate) -- checks whether some element satisfies a predicate
* `list_sort` (should take a function for sorting, quadratic-complexity sort can be implemented via folds)
* `list_find` 
* `list_zip_with`
* `list_zip`
* `list_unzip`
* More intuitions can be adopted from [OCaml Libraries](https://caml.inria.fr/pub/docs/manual-ocaml/libref/List.html)

Some conversions:

* `list_to_map` - a list of key-value pairs to map (fold-left, overwrite duplicates)
* `nat_to_int`

