# Bellman-Ford Algorithm

This is my implementaion of the Bellman-Ford shortest path algorithm. It is based on the pseudocode written at Wikipedia's description.

The Bellman-Ford algorithm is very similar to Dijkstra's algorithm. While Dijkstra's algorithm finds the minimum edge greedly, Bellman-Ford relaxes the rules.

My implementation is based on the [Graph] (https://github.com/kakaman/C-Templates/wiki/Graph) and [Disjoint Sets] (https://github.com/kakaman/C-Templates/wiki/Disjoint-Sets) data structures. 
Descriptions for those can be found in their respective wiki pages.

## Implementation:
### Step 1: Create the necessary variables
```C
    int negative_cycles = 0;

    int num_vertices = graph->num_vertices;
    int num_edges = graph->num_edges;

    // Step 1: Initialize the graph.
    int* distance = malloc(sizeof(int) * num_vertices);
    memset(distance, INFINITY, sizeof(int) * num_vertices);
    distance[source_index] = 0;

    int* via = malloc(sizeof(int) * num_vertices);
    memset(via, INVALID, sizeof(int) * num_vertices);
```
    
### Step 2: Relax edges repeatedly
```C
    for(int i = 0; i < num_vertices; i++)
    {
        for(int edge_index = 0; edge_index < num_edges; edge_index++)
        {
            edge_t* edge = graph->edges[edge_index];
            int source = edge->src->index;
            int destination = edge->dest->index;
            int weight = edge->weight;

            if(distance[source] + weight < distance[destination])
            {
                distance[destination] = distance[source] + weight;
                via[destination] = source;
            }
        }
    }
```

### Step 3: Check for negative-weight cycles
```C
    for(int i = 0; i < graph->num_edges; i++)
    {
        edge_t* negative_edge = graph->edges[i];
        int negative_source = negative_edge->src->index;
        int negative_destination = negative_edge->dest->index;
        int negative_weight = negative_edge->weight;

        if(distance[negative_source]  + negative_weight < distance[negative_destination])
        {
            negative_cycles++;
            printf("The graph contains a negative edge cycle.\n");
            printf("Current negative cycles: %d\n", negative_cycles);
        }
    }
```