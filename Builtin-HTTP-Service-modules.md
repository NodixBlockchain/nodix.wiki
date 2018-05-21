# Built in HTTP webapps

The node is distributed with builtin blockexplorer and wallet that expose an API to browser applications.

The HTML templates are there https://github.com/NodixBlockchain/nodix/tree/master/export/web/templates

## General node informations

The built in node user interface is defined in the [node.script](https://github.com/NodixBlockchain/nodix/blob/master/export/web/nodix.site) file in the web folder. 

It can be opened with this address http://127.0.0.1:16820/nodix.site/ .


## Block explorer module

Expose the HTTP API to get information about the local blockchain state using the browser webapp.

https://github.com/NodixBlockchain/nodix/tree/master/block_explorer

## RPC Wallet module

Expose the RPC API to manage decryption of private addresses, accounts, 
transaction signature and staking in the browser webapp.

https://github.com/NodixBlockchain/nodix/tree/master/rpc_wallet


