## Structure

The grain graph is a DAG constructed post-execution using profiled data. Nodes of the graph denote grains and runtime system operations, and edges denote control-flow. A grain is a task or for-loop chunk instance created during execution. To maintain a predictable programmer perspective, parent and child grains are placed in close proximity without timing as a placement constraint.

Shown below is the grain graph of the Fibonacci program for a small input of n equal to 2. 

<img src="figures/fibonacci-graph.png" width="500px">

The graph begins at the top with the fragment grain representing the implicit task created at line 32. This grain creates an instance of the task defined at line 7 at the first fork point and proceeds to its next fragment, which in turn creates an instance of the task defined at line 10. Its next fragment synchronizes with the child tasks at the join point before moving on to the next fragment which concludes the parallel region.

See the debut [paper](http://dl.acm.org/citation.cfm?id=2851156) and Ananya Muddukrishna's [dissertation](http://urn.kb.se/resolve?urn=urn:nbn:se:kth:diva-179670) to learn how parallel for-loop chunks are shown on grain graphs.

The grain graph is laid out hierarchically using [Sugiyama layout](http://ieeexplore.ieee.org/abstract/document/4308636/). The layout removes cycles, places nodes in layers, and prevents edge crossings. These features are essential to depict fork-join control-flow in an uncluttered manner to programmers.

## Annotations and aggregations

Properties and performance of grains measured during profiling are added as annotations on graph elements. These include standard metrics such as execution time, critical path, and memory system behavior such as cache miss ratios.

<img src="figures/graph-annotations.png" width="400px">

Simple aggregations that reduce the size of the grain graph without loss of programmer perspective are applied to speedup layout time. The aggregations group fork nodes of siblings, fragment nodes of parents, and book-keeping nodes of parallel for-loop chunks.

<img src="figures/graph-reductions.png" width="300px">

Some annotations are encoded as visual properties of graph elements for quick identification. The length of a grain is sized proportional to its execution time. Edges are highlighted in red if they are part of the critical path. 

<img src="figures/graph-small.png" width="600px">

## Derived metrics pinpoint problems

The graph structure is used to derive metrics such as work inflation, instantaneous parallelism, parallelization benefit, and load imbalance. Derived metrics are added as annotations to graph elements.

Derive metrics are used to pinpoint performance problems. For example, grains whose memory hierarchy utilization is lower than a sensible threshold are highlighted with a color that reflects severity and all other graph elements are dimmed. See the debut [paper](http://dl.acm.org/citation.cfm?id=2851156) and Ananya Muddukrishna's [dissertation](http://urn.kb.se/resolve?urn=urn:nbn:se:kth:diva-179670) to understand more about derived metrics and pinpointing problems.

<img src="figures/graph-problems.png" width="450px">

## Work-flow

The grain graph has a default view that shows structure and annotations. Problem views highlight a single problem per view. Programmers cycle through problem views to pick problems to tackle. In problem views, problematic grains are readily identified since they are highlighted and non-problematic grains are dimmed. Clicking on a grain in any view opens up a separate window that shows its performance and properties.

<img src="figures/graph-views.png" width="800px">

## Success stories

Grain graphs helped understand and solve performance problems in poor performing programs from SPEC-OMP 2012, Parsec, and BOTS. See the debut [paper](http://dl.acm.org/citation.cfm?id=2851156) and Ananya Muddukrishna's [dissertation](http://urn.kb.se/resolve?urn=urn:nbn:se:kth:diva-179670) to learn more.