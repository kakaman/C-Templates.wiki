# Floyd-Warshall Algorithm

This is my implementaion of the Floyd-Warshall shortest path algorithm. It is based on the pseudocode written at the [Floyd-Warshall] (http://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm) wikipedia page.
My implementation is based on the [Graph] (https://github.com/kakaman/C-Templates/wiki/Graph) and [Disjoint Sets] (https://github.com/kakaman/C-Templates/wiki/Disjoint-Sets) data structures. 
Descriptions for those can be found in their respective wiki pages.

The Floyd-Warshall algorithm is unique in its approach to finding/seting edge weights. A 2D integer array of size |V| x |V| represents the distance to of each edge. Initially the array is set to infinity. However, the edges representing self-loops are set to 0.
```C
    int distance = calloc(num_vertices, sizeof(int*));
    for(int i = 0; i < num_vertices; i++)
    {
        distance[i] = malloc(sizeof(int) * num_vertices);
        memset(distance[i], INFINITY, sizeof(int) * num_vertices);
        distance[i][i] = 0;
    }
```

Then, the distances array is updated by looping over every edge and setting its value to the weight of the corresponding edge, if an edge exists.
```C
    for(int i = 0; i < num_edges; i++)
    {
        edge_t* edge = graph->edges[i];

        int source = edge->src->index;
        int destination = edge->dest->index;
        int weight = edge->weight;

        distance[source][destination] = weight;
    }
```

After the initial set up is finished, each the distance array is repeatedly updated. The value is only updated if the route to get there is less than the current value.
```C
    for(int k = 0; k < num_vertices; k++)
    {
        for(int i = 0; i < num_vertices; i++)
        {
            for(int j = 0; j < num_vertices; j++)
            {
                int cost = distance[i][k] + distance[k][j];
                if (distance[i][j] >= cost)
                {
                    distance[i][j] = cost;
                }
                else // Not negative cycle. It just takes a longer route to get to the current vertice.
                {
                    negative_cycles++;
                    printf("The graph contains a negative edge cycle.\n");
                    printf("Current negative cycles: %d\n", negative_cycles);
                }
            }
        }
    }
```