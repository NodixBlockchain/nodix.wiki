# Cryptography, dynamic object graph, and json / script parsing

https://github.com/NodixBlockchain/nodix/tree/master/libbase/include

The libbase API use the garbage collected area defined memory system to implement a graph of key/reference to strongly typed objects.


## Graph manipulation
https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/tree.h

## Lexer / json translation

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/strbuffer.h

## Cryptographic hash

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/sha256.h
https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/md5.h

## Crytographic cypher

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/cypher.h

## Simple script parser

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/parser.h

Manipulation of structured data stored on the blockchain in the script language as a graph of garbage collected object.

Objects manipulated in the script can be 

1. Converted to json data in generated web pages.
2. Used to initialize global javascript variables.
3. Used as data for javascript event sources.
4. sent as parameters of core modules API.

