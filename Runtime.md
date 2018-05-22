# The runtime

The C library and runtime replacement is implemented in the libcon library

https://github.com/NodixBlockchain/nodix/tree/master/libcon


## Primitives types and allocator

https://github.com/NodixBlockchain/nodix/tree/master/libcon/base

### mem_base.c implement memory allocation, and reference manipulations.

https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/mem_base.c

* [init_mem_system()](https://github.com/NodixBlockchain/nodix/blob/19a9f71f3f55abc0131753bc2cca8d422a069dc0/libcon/base/mem_base.c#L499) 
Base initialization of the heap sytem.

* [init_new_mem_area(mem_ptr phys_start,mem_ptr phys_end,mem_area_type_t type)](https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/mem_base.c#L672) 
Create a heap from host allocated memory. 
type MEM_TYPE_DATA => buffers , MEM_TYPE_TREE => objects | 0x10 for Mark&Sweep GC (default atomic reference counting).
return area_id;

* [allocate_new_zone(unsigned int area_id,mem_size zone_size,mem_zone_ref *zone_ref)](https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/mem_base.c#L1591)
Allocate a new memory region.
Area id get_tree_mem_area_id() => current thread objects heap, get_mem_area_id() => current thread buffers heap.
Size => number of bytes to allocate, with 16 bytes alignment for SIMD 128 bit aligned move.
zone_ref => pointer to a reference of the new memory region.

* [copy_zone_ref(mem_zone_ref_ptr dest_zone_ref,const mem_zone_ref *zone_ref)](https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/mem_base.c#L1283) 
Duplicate a reference to a memory region.
zone_ref => source reference
dest_zone_ref => new reference
Only copy the pointer to the reference instance if using Mark&Sweep GC.

* [release_zone_ref(mem_zone_ref *zone_ref)](https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/mem_base.c#L1268)
Release a reference to a memory region, freeing it if it's the last reference to it. 
Do nothing if using Mark&Sweep GC.

### string.c implement C strings manipulation

https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/std_str.h

https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/string.c

### utf.c implement UTF character encoding.

https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/utf.h

https://github.com/NodixBlockchain/nodix/blob/master/libcon/base/utf.c


## Loading of cross-OS dynamically linked position independant binary modules.

https://github.com/NodixBlockchain/nodix/blob/master/libcon/include/tpo_mod.h

https://github.com/NodixBlockchain/nodix/blob/master/libcon/tpo_mod.c

## Dynamic strings

https://github.com/NodixBlockchain/nodix/blob/master/libcon/include/strs.h

https://github.com/NodixBlockchain/nodix/blob/master/libcon/strs.c

## OS specific code for I/O API (files and sockets)

### win32 version

https://github.com/NodixBlockchain/nodix/tree/master/libcon/win32

### unix version

https://github.com/NodixBlockchain/nodix/tree/master/libcon/unix
