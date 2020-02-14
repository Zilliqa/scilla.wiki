# Scilla-server API description

## Introduction

With performance profiling experiments showing that the launch overhead of scilla-runner is about 25-30ms and given chain calls involve multiple executions of scilla-runner, there is a significant overhead to smart-contract execution in just process launch. To avoid this overhead, a persistent (continuously running) Scilla server process (called scilla-server) that accepts contract execution requests and executes the contract, providing output within the server process itself, is introduced. This ensures that the launch overhead is removed since the server is launched only once when the node boots up.

## Server API
The server is a JSON-RPC server, providing two methos “scilla-runner and “scilla-checker”. The server will serve only one request at a time and is going to be single threaded.

The method takes a single parameter named “argv”, which will be a JSON array of strings. This parameter will hold all the arguments to be provided for this Scilla execution. The arguments will be identical to the command line arguments of the scilla-runner executable. 

Note: we use a single parameter JSON-RPC method, and not have the scilla-runner arguments  directly as part of the method arguments because “jsonrpccpp” does not support optional arguments (https://github.com/cinemast/libjson-rpc-cpp/issues/32)

Example:
```
./bin/scilla-runner -init tests/runner/crowdfunding/init.json -ipcaddress /tmp/zilliqa.sock -imessage tests/runner/crowdfunding/message_1.json -o output_1.json -iblockchain tests/runner/crowdfunding/blockchain_1.json -i tests/contracts/crowdfunding.scilla -libdir src/stdlib -gaslimit 8000 -balance 1000
```

Can be passed via the “scilla-runner” JSON-RPC method as:
```
{
  "jsonrpc": "2.0", 
  "method": "scilla-runner", 
  “id” : 3, 
  "params": 
  {
    "argv” : [“-balance”, “10”, “-init”, “tests/runner/helloWorld/init.json”, “-istate”, “tests/runner/helloWorld/state_1.json”, “-o”, “output_1.json”, “-imessage”, “tests/runner/helloWorld/message_1.json”, “-iblockchain”, “tests/runner/helloWorld/blockchain_1.json”, “-i”, “tests/contracts/helloWorld.scilla”, “-libdir”, “src/stdlib”, “-gaslimit”, “800”]
  }
}
```

The return value of this JSON-RPC method will be a JSON, identical to today’s output JSON emitted by scilla-runner.

Such a method can be declared in jsonrpccpp as
```
Procedure
("scilla-runner", PARAMS_BY_NAME, JSON_OBJECT, “argv", JSON_ARRAY, NULL);
```