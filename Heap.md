# Heap Implementation Details:
This page discusses the particulars of my implementation of the heap data structure.
My heap is originally based on the pseudocode written in the wikipedia article about [Heaps](http://en.wikipedia.org/wiki/Heap_(data_structure)).

## The Heap structure
```C
typedef struct _heap_t
{
    int size;
    int allocated_size;
    int location_offset;
    int (*compare)(void const*, void const*);
    bool (*find)(void const*, void const*);
    void (*print)(void const*);
    void** data;
} heap_t;
```

* size: attribute represents the number of elements inside the heap. It also functions as an index for inserting new elements.
* allocated_size: represents the amount of memory allocated in the data array. Increases by *= 2 when more memory is needed. Decreases by /= 2 when there is a large excess of allocated memory.
* location_offset: represents the number of bits the location variable is in the client submitted data. Used to find the location variable.
* compare: a function pointer that compares the heap elements. It must be written by the client.
* find: a function pointer that checks to see if the data is in the heap. It must be written by the client.
* modify: a function pointer that modifies an element located in the heap. It must be written by the client.
* print: a function pointer that prints the data in the heap. It must be written by the client.
* data: a void pointer that points to an array of pointers. 