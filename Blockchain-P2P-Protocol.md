# Serialization / Deserialization of network messages

https://github.com/NodixBlockchain/nodix/tree/master/protocol_adx

* [ init_node(mem_zone_ref_ptr key)](https://github.com/NodixBlockchain/nodix/blob/master/protocol_adx/protocol.c#L102)
Initialize all the fields in a dynamically typed object.

* [get_node_size(mem_zone_ref_ptr key)](https://github.com/NodixBlockchain/nodix/blob/master/protocol_adx/protocol.c#L213)
Get serialized size of the object graph.

* [write_node(mem_zone_ref_const_ptr key, unsigned char *payload)](https://github.com/NodixBlockchain/nodix/blob/master/protocol_adx/protocol.c#L454) 
Serialize the node to binary form. payload must be allocated to the size returned by get_node_size first.

* [read_node(mem_zone_ref_ptr key, const unsigned char *payload,size_t len)](https://github.com/NodixBlockchain/nodix/blob/master/protocol_adx/protocol.c#L817)
Deserialize the bound checked data based on object type information.


* Functions to create message objects based on protocol rules.

* Function to create a dynamic object from a network message based on protocol rules.

