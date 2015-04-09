# Heap Implementation Details:
This page discusses the particulars of my implementation of the heap data structure.
My heap is originally based on the pseudocode written in the wikipedia article about [Heaps](http://en.wikipedia.org/wiki/Heap_(data_structure)).

## The Heap structure
```C
typedef struct _heap_t
{
    int size;
    int allocated_size;
    int data_size;
    int (*compare)(void const*, void const*);
    bool (*find)(void const*, void const*);
    void (*modify)(void*, void const*);
    void (*print)(void const*);
    void* data;
} heap_t;
'''

The size attribute represents the number of elements inside the heap. It also functions as an index for inserting new elements.
The all