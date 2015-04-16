# Heap Implementation:
This page discusses the particulars of my [implementation] (https://github.com/kakaman/C-Templates/tree/master/Heap) of the heap data structure.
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

* **size**: attribute represents the number of elements inside the heap. It also functions as an index for inserting new elements.
* **allocated_size**: represents the amount of memory allocated in the data array. Increases by *= 2 when more memory is needed. Decreases by /= 2 when there is a large excess of allocated memory.
* **location_offset**: represents the number of bits the location variable is in the client submitted data. Used to find the location variable.
* **compare**: a function pointer that compares the heap elements. It must be written by the client. Based on the compare function, the heap can either be a min-heap or a max-heap. See example below.
* **find**: a function pointer that checks to see if the data is in the heap. It must be written by the client.
* **modify**: a function pointer that modifies an element located in the heap. It must be written by the client.
* **print**: a function pointer that prints the data in the heap. It must be written by the client.
* **data**: a void pointer that points to an array of pointers. 

## Heap Construction:
There are two difference ways to initialize the heap. The heap_init() is the normal heap constructor. The heap_array_init() constructs the heap from a inputed array of elements. It takes O(N) time to construct the heap.
```C
heap_t* heap_init(int location_offset,
                  int (*compare)(void const*, void const*),
                  bool (*find)(void const*, void const*),
                  void (*print)(void const*));

heap_t* heap_array_init(void** data,
                        int location_offset,
                        int (*compare)(void const*, void const*),
                        bool (*find)(void const*, void const*),
                        void (*print)(void const*));
```

## Heap Insert:
The heap insert function takes the a heap and a void pointer to the data to insert into the heap. The insert function expands the data array (the heap->data) if more space required. It inserts the given data into the index at heap->size. Heapify up is then called to fix the heap if necessary.

```C
void heap_insert(heap_t* heap, void* data);
```
 
## Heapify Up:
An internal function that is called to restore heap properties. It compares the current element with its parent. If needed, it will swap the elements and continue. When swapping the current element with its parent, the function also updates the location attribute using the **location_offset**. Thus ensuring accessing an element is a constant time operation.

```C
void heapify_up(heap_t* heap, int location)
```
## Heapify Down:
Like Heapify Up, Heapify Down is an internal function that is called to restore heap properties. It compares the current element with both its left and right child. If needed, it will swap the elements and continue. When swapping the current element with its child, the function also updates the location attribute using the **location_offset**. Thus ensuring accessing an element is a constant time operation.

```C
void heapify_down(heap_t* heap, int location)
```
## Heap Remove:
Heap remove is implemented by, swaping the element to be removed with the last element in the array. It then runs Heapify Up/Down to restore heap properties if necessary. Then it returns the element at the last location.
```C
void* heap_remove_top(heap_t* heap);
void* heap_remove_at(heap_t* heap, int location);
```
## Heap Modify:
My implementation of modify is different from normal. The function does not modify an element at the given location. Instead, it takes an already modified element and restores the heap properties if necessary.
```C
void heap_modify_element(heap_t* heap, void* location_ptr);
```

## Heap Get Element:
The get_heap_top() function returns a const pointer to the top of the heap.
```C
void const* get_heap_top(heap_t* heap);
```

## Location attribute and why it is necessary/useful:
The location attribute allows the client to access an specific element in the heap given it's location. This is not originally supported in most heap implementations. But searching for a specific element is required in algorithms like Prim's MST. The action would be O(N) in the worst case with the standard heap implementation. With the location attribute attached to the input data, this action becomes a O(1) operation. Combined with Heapify Up/Down, it becomes O(Log N) at worst.

## Examples:

###Construct a min_heap:

```C
int min_data(void const* left_void_ptr, void const* right_void_ptr)
{
    element_t* left_element = (element_t*) left_void_ptr;
    element_t* right_element = (element_t*) right_void_ptr;
    int left_weight = left_element->distance;
    int right_weight = right_element->distance;

    if(left_weight < right_weight)
    {
        return -1;
    }

    if(left_weight > right_weight)
    {
        return 1;
    }

    return 0;
}
```

###Construct a max_heap:
```C
int max_heap_data(void const* left_ptr, void const* right_ptr)
{
    heap_data_t* left = (heap_data_t*) left_ptr;
    heap_data_t* right = (heap_data_t*) right_ptr;

    if(left->key > right->key)
    {
        return -1;
    }

    if(left->key < right->key)
    {
        return 1;
    }

    return 0;
}
```
### Print function:

```C
void print_heap_data(void const* ptr)
{
    heap_data_t* data = (heap_data_t*) ptr;
    printf("(%d, %s, %d)\n", data->key, data->value, data->heap_location);

    return;
}
```

### Find function:

```C
bool find_heap_data(void const* left_ptr, void const* right_ptr)
{
    heap_data_t* left = (heap_data_t*) left_ptr;
    heap_data_t* right = (heap_data_t*) right_ptr;

    return (left->key == right->key);
}
```