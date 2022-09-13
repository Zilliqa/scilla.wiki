Here is a recipe to compare the ASTs of two Scilla contracts:

```shell
scilla-fmt -h --sexp --deannot contract1.scilla > contract1.sexp
scilla-fmt -h --sexp --deannot contract2.scilla > contract2.sexp
diff contract1.sexp contract2.sexp
```

The comparison works on the [S-expression](https://en.wikipedia.org/wiki/S-expression) representation of Scilla contracts.