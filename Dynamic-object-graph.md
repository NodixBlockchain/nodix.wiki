# Cryptography, dynamic object graph, and json / script parsing

https://github.com/NodixBlockchain/nodix/tree/master/libbase/include

The libbase API use the garbage collected area defined memory system to implement a graph of key/reference to strongly typed objects.


## Graph manipulation
https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/tree.h

## Lexer / json translation

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/strbuffer.h

## HTTP protocol implemention

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/http.h

## crypto graphic hash

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/sha256.h
https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/md5.h

## Crytographic cypher

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/cypher.h

## Simple script parser

https://github.com/NodixBlockchain/nodix/blob/master/libbase/include/parser.h

Alongside with the blockchain structure allow to manipulate structured data stored on the blockchain 
in the script language as a graph of garbage collected object.

Objects manipulated in the script can be easily converted to json embeded in generated webpage, or used to initialize global javascript variables, or sent as parameters of binary modules functions using the dynamic object interface.

