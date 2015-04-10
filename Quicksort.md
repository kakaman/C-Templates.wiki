# Quicksort Implementation:
This page discusses the particulars of my implementation of the Quicksort data structure.
My heap is originally based on the pseudocode written in the wikipedia article about [Quicksort](http://en.wikipedia.org/wiki/Quicksort).

## The Quicksort structure
```C
typedef struct _qs_t
{
    int size;
    int allocated_size;
    int (*compare)(void*, void*);
    void (*print)(void*);
    void** data;
} qs_t;

```

* **size**: attribute represents the number of elements inside the Quicksort structure. It also functions as an index for inserting new elements.
* **allocated_size**: represents the amount of memory allocated in the data array. Increases by *= 2 when more memory is needed. Decreases by /= 2 when there is a large excess of allocated memory.
* **compare**: a function pointer that compares the Quicksort elements. It must be written by the client. See example below.
* **print**: a function pointer that prints the data in the heap. It must be written by the client. See example below.
* **data**: a void pointer that points to an array of pointers.

## Quicksort Construction:
There are two difference ways to initialize the qs_t struct. Both quicksort_init() and qs_init() take pre-built array of type void* (Any datatype given by client). quicksort_init() returns the qs_t array to the client, while qs_init() just initializes the qs_t variables.

```C
void qs_init(qs_t* qs, void* array, int size, int (*compare)(void*, void*), void (*print)(void*))
{
    qs->size = size;
    qs->allocated_size = size;
    qs->print = print;
    qs->compare = compare;
    qs->data = array;

    return;
}

qs_t* quicksort_init(void* array,
                     int size,
                     int (*compare)(void*, void*),
                     void (*print)(void*))
{
    qs_t* qs = malloc(sizeof(qs_t));
    qs_init(qs, array, size, compare, print);

    return qs;
}
```

## Quicksort Insert:
Quicksort_insert() inserts the given value into the array->data. It **does not** sort the array after inserting. This function is meant to be used if the client decides to input data one at a time.
```C
void quicksort_insert(qs_t* array, void* data)
```

## Quicksort Remove:
Quicksort remove is implemented by, swaping the element to be removed with the last element in the array. It then re-runs Quicksort to restore the sort properties if necessary. It returns the element at the last location.
```C
void* quicksort_remove_end(qs_t* array)
void* quicksort_remove_at(qs_t* array, int index);
```
## Compute Median:

```C
int compute_median(qs_t* array, int min, int max)
```

## Partition:

```C
int partition(qs_t* array, int min, int max);
```

## Quicksort:
Sorts the array based on quicksort properties.
```C
int quicksort(qs_t* array, int min, int max);
```

## Examples:

###Sort min:

```C
int min_compare(void* left_ptr, void* right_ptr)
{
    edge_t* left_edge = (edge_t*) left_ptr;
    edge_t* right_edge = (edge_t*) right_ptr;

    if(left_edge->weight < right_edge->weight)
    {
        return -1;
    }

    if(left_edge->weight > right_edge->weight)
    {
        return 1;
    }

    return 0;
}
```

###Sort Max:
```C
int max_data(void const* left_ptr, void const* right_ptr)
{
    data_t* left = (data_t*) left_ptr;
    data_t* right = (data_t*) right_ptr;

    if(left->value > right->value)
    {
        return -1;
    }

    if(left->value < right->value)
    {
        return 1;
    }

    return 0;
}
```
### Print function:

```C
void print_edges(void* ptr)
{
    edge_t* edge_ptr = (edge_t*) ptr;
    printf("Location: %d Weight: %d Src: %d Dest: %d\n", edge_ptr->index, edge_ptr->weight, edge_ptr->src->id, edge_ptr->dest->id);

    return;
}
```