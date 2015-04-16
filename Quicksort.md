# Quicksort Implementation:
This page discusses the particulars of my [implementation] (https://github.com/kakaman/C-Templates/tree/master/Quicksort) of a Quicksort data structure.
My quicksort algorithm is based on the one outlined in the wikipedia article about [Quicksort](http://en.wikipedia.org/wiki/Quicksort).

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
The most critical part of Quicksort is the choice of pivot (around which the array is sorted). The worst pivots would be choosing the either the smallest or largest element in the array. The best pivot would split the array of elements in half. Thus, the best pivot would be the median of the elements, but to find the actual median the array needs to be sorted first. A solution would be to take a random index as the pivot. I implemented the median-of-three version. I take three indexes and compare their elements. I choose the index whose element is the "median" (in between the other two elements) as the pivot. 
```C
int compute_median(qs_t* array, int min, int max)
{
    int mid = min + (max - min) / 2;

    void* min_ptr = array->data[min];
    void* mid_ptr = array->data[mid];
    void* max_ptr = array->data[max];

    int min_mid = array->compare(min_ptr, mid_ptr); // Returns 1 if min is larger than min. -1 if smaller.
    int mid_max = array->compare(mid_ptr, max_ptr); // Returns 1 if mid is larger than max. -1 if smaller.
    int min_max = array->compare(min_ptr, max_ptr); // Returns 1 if min is larger than max. -1 if smaller.

    // if((mid >= max && mid <= min) || (mid >= min && mid <= max)
    if((mid_max >=0 && min_mid >= 0) || (min_mid <= 0 && mid_max <= 0))
    {
        return mid;
    }
    // if((min <= mid && min >= max) || min >= mid && min <= max)
    else if((min_mid <= 0 && min_max >= 0) || (min_mid >= 0 && min_max <= 0))
    {
         return min;
    }

    return max;
}
```

## Partition:
After the pivot is chosen by compute_median, my partition function actually sorts the elements in the array using the pivot provided. As intended, it does this in-place; not requiring extra arrays/memory like Mergesort.
```C
int partition(qs_t* array, int min, int max)
{
    void* min_ptr = array->data[min];

    int pivot_index = min + 1;
    for (int j = min + 1; j <= max; j++)
    {
        void* temp = array->data[j];
        int comp = array->compare(min_ptr, temp);
        if (comp == 1)
        {
            void* temp = array->data[j];
            array->data[j] = array->data[pivot_index];
            array->data[pivot_index] = temp;
            pivot_index++;
        }
    }

    void* temp = array->data[min];
    array->data[min] = array->data[pivot_index - 1];
    array->data[pivot_index - 1] = temp;

    return (pivot_index - 1);
}
```

## Quicksort:
The function call that takes an array as an input along with the min and max indexes. It then computes a pivot using compute_median and sorts using partition. The resulting structure is sorted based on the compare function given by the client.
```C
int quicksort(qs_t* array, int min, int max)
{
    if (max < min || min > max || min == max)
    {

        return 0;
    }

    int comparisons = (max - min); // The number of comparisons is the size of the array.

    int median = compute_median(array, min, max);

    void* temp = array->data[min];
    array->data[min] = array->data[median];
    array->data[median] = temp;

    int pivot = partition(array, min, max);

    comparisons += quicksort(array, min, pivot - 1);
    comparisons += quicksort(array, pivot + 1, max);

    return comparisons;
}
```

## Examples:
The following are examples of functions that are given by the client to sort the array.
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