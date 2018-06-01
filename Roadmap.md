Detailed roadmap. For outstanding issues, check Scilla [Issue Tracker](https://github.com/Zilliqa/scilla/issues). 

## Language Basics

### Syntax
* [X] Lexer
* [X] Parser
  * [X] Basic expressions
  * [X] Statements and Contracts

### Runtime Semantics

* [X] Expression evaluator ([specification](https://github.com/Zilliqa/scilla/wiki/Semantics))
* [X] Built-in primitives and hashing ([specification](https://github.com/Zilliqa/scilla/wiki/Scilla-Built-Ins))
* [X] Evaluation for statements and message handling ([specification](https://github.com/Zilliqa/scilla/wiki/Semantics))
* [ ] Runtime type operators (polymorphic lambdas etc)
* [ ] Support for fixpoints (see the [documentation](https://github.com/Zilliqa/scilla/wiki/Folds))

### Automated verification and analysis
* [ ] Type checker ([specification](https://github.com/Zilliqa/scilla/wiki/Type-System))
* [ ] Termination checker
* [ ] Resource analyser

## Advanced language mechanisms
* [ ] Better cryptographic primitives (see the [discussion](https://github.com/Zilliqa/scilla/wiki/Crypto))
* [ ] Support for user-defined Algebraic Data Tepes
  * [ ] Generator for folds

## Interoperability with other frameworks

* [ ] Compiler into WASM
* [ ] Compiler into EVM
* [ ] Compiler into Michelson

## Miscellanea

### Language front-end

* [X] Parser errors
  * [X] Show line number and affected region

### Editors

* [X]  Emacs mode
  * [X] Highlighting
  * [X] Formatter
  * [ ] Symbol completion
* [ ] Atom mode
  * [ ] Highlighting
  * [ ] Formatter
  * [ ] Symbol completion

### Building and testing

* [X] Automated build scripts
* [X] Executable binaries
* [ ] Automatic test suite for
  * [X] Expression evaluator
  * [X] Interpreters
  * [ ] Type checker
* [ ] Checker code formatting style

### Global project infrastructure

* [X] Setup the issue tracker
* [ ] Setup build on a CI server (Travis?)
* [ ] Setup a code review tool 

### Refactorings and coding style

* [ ] Remove boilerplate from runners (via OCaml functors)

