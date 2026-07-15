# Mental Model: Data Structures and Algorithms as a System

This file is the canonical map of the handbook vocabulary. Read it top-down to move from the basic reasoning model through cost and memory, concrete data structures, algorithms, design patterns, distributed communication, resilience, and practical composition. Every listed term links to one focused file in [terms/](terms/); the longer implementation material lives in [guides/](guides/README.md).

## Contents

- [The problem-solving model](#the-problem-solving-model) — [Data Structure](terms/data-structure.md) · [Algorithm](terms/algorithm.md) · [Invariant](terms/invariant.md) · [Precondition](terms/precondition.md) · [Correctness](terms/correctness.md) · [Complexity](terms/complexity.md) · [Workload Shape](terms/workload-shape.md) · [Trade-off](terms/trade-off.md)
- [Cost and memory](#cost-and-memory) — [Time Complexity](terms/time-complexity.md) · [Space Complexity](terms/space-complexity.md) · [Big-O Notation](terms/big-o-notation.md) · [Worst, Average, and Best Case](terms/worst-average-and-best-case.md) · [Amortized Analysis](terms/amortized-analysis.md) · [Memory Hierarchy](terms/memory-hierarchy.md) · [Cache Line](terms/cache-line.md) · [Spatial Locality](terms/spatial-locality.md) · [Temporal Locality](terms/temporal-locality.md) · [Prefetching](terms/prefetching.md)
- [Core data structures](#core-data-structures) — [Array](terms/array.md) · [Dynamic Array](terms/dynamic-array.md) · [Linked List](terms/linked-list.md) · [Singly Linked List](terms/singly-linked-list.md) · [Doubly Linked List](terms/doubly-linked-list.md) · [Stack](terms/stack.md) · [Queue](terms/queue.md) · [Deque](terms/deque.md) · [Ring Buffer](terms/ring-buffer.md) · [Hash Table](terms/hash-table.md) · [Hash Function](terms/hash-function.md) · [Hash Collision](terms/hash-collision.md) · [Load Factor](terms/load-factor.md) · [Collision Resolution](terms/collision-resolution.md) · [Binary Search Tree](terms/binary-search-tree.md) · [Balanced Search Tree](terms/balanced-search-tree.md) · [AVL Tree](terms/avl-tree.md) · [Red-Black Tree](terms/red-black-tree.md) · [B-Tree](terms/b-tree.md) · [B+ Tree](terms/b-plus-tree.md) · [Skip List](terms/skip-list.md) · [Heap](terms/heap.md) · [Priority Queue](terms/priority-queue.md) · [Trie](terms/trie.md) · [Radix Trie](terms/radix-trie.md) · [Graph](terms/graph.md) · [Adjacency List](terms/adjacency-list.md) · [Adjacency Matrix](terms/adjacency-matrix.md) · [Directed Acyclic Graph](terms/directed-acyclic-graph.md) · [Union-Find](terms/union-find.md) · [Path Compression](terms/path-compression.md) · [Bloom Filter](terms/bloom-filter.md) · [Count-Min Sketch](terms/count-min-sketch.md) · [HyperLogLog](terms/hyperloglog.md)
- [Core algorithms](#core-algorithms) — [Sorting](terms/sorting.md) · [Stable Sort](terms/stable-sort.md) · [Comparison Sort](terms/comparison-sort.md) · [Quicksort](terms/quicksort.md) · [Mergesort](terms/mergesort.md) · [Heapsort](terms/heapsort.md) · [Counting Sort](terms/counting-sort.md) · [Binary Search](terms/binary-search.md) · [Monotonic Predicate](terms/monotonic-predicate.md) · [Binary Search on the Answer](terms/binary-search-on-the-answer.md) · [Two Pointers](terms/two-pointers.md) · [Sliding Window](terms/sliding-window.md) · [Prefix Sum](terms/prefix-sum.md) · [Recursion](terms/recursion.md) · [Divide and Conquer](terms/divide-and-conquer.md) · [Breadth-First Search](terms/breadth-first-search.md) · [Depth-First Search](terms/depth-first-search.md) · [Visited Set](terms/visited-set.md) · [Shortest Path](terms/shortest-path.md) · [Edge Relaxation](terms/edge-relaxation.md) · [Dijkstra Algorithm](terms/dijkstra-algorithm.md) · [Bellman-Ford Algorithm](terms/bellman-ford-algorithm.md) · [Topological Sort](terms/topological-sort.md) · [Greedy Algorithm](terms/greedy-algorithm.md) · [Dynamic Programming](terms/dynamic-programming.md) · [Memoization](terms/memoization.md) · [Tabulation](terms/tabulation.md) · [Backtracking](terms/backtracking.md) · [Pruning](terms/pruning.md)
- [Software design patterns](#software-design-patterns) — [Design Pattern](terms/design-pattern.md) · [Indirection](terms/indirection.md) · [Composition](terms/composition.md) · [Dependency Injection](terms/dependency-injection.md) · [Factory](terms/factory.md) · [Builder](terms/builder.md) · [Functional Options](terms/functional-options.md) · [Singleton](terms/singleton.md) · [Prototype](terms/prototype.md) · [Object Pool](terms/object-pool.md) · [Adapter](terms/adapter.md) · [Decorator](terms/decorator.md) · [Proxy](terms/proxy.md) · [Facade](terms/facade.md) · [Composite Pattern](terms/composite-pattern.md) · [Strategy](terms/strategy.md) · [Observer](terms/observer.md) · [Command Pattern](terms/command-pattern.md) · [State Machine](terms/state-machine.md) · [Iterator](terms/iterator.md) · [Template Method](terms/template-method.md) · [Visitor](terms/visitor.md)
- [Communication and distributed systems](#communication-and-distributed-systems) — [Request-Response](terms/request-response.md) · [Remote Procedure Call](terms/remote-procedure-call.md) · [Timeout](terms/timeout.md) · [Deadline](terms/deadline.md) · [Retry](terms/retry.md) · [Idempotency](terms/idempotency.md) · [Idempotency Key](terms/idempotency-key.md) · [Message Queue](terms/message-queue.md) · [Competing Consumers](terms/competing-consumers.md) · [Acknowledgement](terms/acknowledgement.md) · [Redelivery](terms/redelivery.md) · [Delivery Semantics](terms/delivery-semantics.md) · [Dead-Letter Queue](terms/dead-letter-queue.md) · [Queue Depth](terms/queue-depth.md) · [Publish-Subscribe](terms/publish-subscribe.md) · [Event](terms/event.md) · [Command Message](terms/command-message.md) · [Event-Driven Architecture](terms/event-driven-architecture.md) · [Eventual Consistency](terms/eventual-consistency.md) · [Choreography](terms/choreography.md) · [Orchestration](terms/orchestration.md) · [Compensation](terms/compensation.md) · [Event Sourcing](terms/event-sourcing.md) · [Schema Evolution](terms/schema-evolution.md) · [Transactional Outbox](terms/transactional-outbox.md) · [Stream](terms/stream.md) · [Backpressure](terms/backpressure.md) · [Flow Control](terms/flow-control.md) · [Event Time and Processing Time](terms/event-time-and-processing-time.md) · [Resumability](terms/resumability.md) · [Circuit Breaker](terms/circuit-breaker.md) · [Bulkhead](terms/bulkhead.md) · [Exponential Backoff and Jitter](terms/exponential-backoff-and-jitter.md) · [Rate Limiting](terms/rate-limiting.md) · [Load Shedding](terms/load-shedding.md) · [Fallback](terms/fallback.md)
- [Practical composition and selection](#practical-composition-and-selection) — [Composite Data Structure](terms/composite-data-structure.md) · [LRU Cache](terms/lru-cache.md) · [Ordered Map](terms/ordered-map.md) · [Top-K](terms/top-k.md) · [Index](terms/index-structure.md) · [Data-Structure Selection](terms/data-structure-selection.md) · [Scale Threshold](terms/scale-threshold.md)

## The problem-solving model

Start with the objects of reasoning. A structure stores information, an algorithm transforms it, and an invariant explains why the transformation remains correct.

**[Data Structure](terms/data-structure.md)** A data structure is a deliberate arrangement of data that makes selected operations cheap while making other operations more expensive. Choosing one means choosing which questions the system must answer quickly: lookup, order, priority, prefix, connectivity, or sequential access.

**[Algorithm](terms/algorithm.md)** An algorithm is a finite procedure that transforms an input into an output while preserving a defined notion of correctness. Its useful description includes not only the steps, but also the preconditions, invariant, termination argument, and cost as the input grows.

**[Invariant](terms/invariant.md)** An invariant is a property that remains true before and after every valid operation or loop iteration. It is the shortest route from implementation details to correctness: if you know what must stay true, you can usually re-derive the code.

**[Precondition](terms/precondition.md)** A precondition is an assumption that must already be true before an operation or algorithm can produce its promised result. Binary search needs sorted data, Dijkstra needs non-negative edge weights, and a hash table needs stable equality and hashing; ignoring such assumptions creates plausible but wrong results.

**[Correctness](terms/correctness.md)** Correctness means that an algorithm returns the required result for every input that satisfies its preconditions. Performance does not compensate for a broken invariant or an omitted case; the fastest wrong answer is still wrong.

**[Complexity](terms/complexity.md)** Complexity describes how an algorithm’s resource consumption grows as one or more input dimensions grow. It is a growth model rather than a stopwatch reading, so it guides scalability decisions while constant factors and memory behavior decide many real-world crossovers.

**[Workload Shape](terms/workload-shape.md)** Workload shape is the combination of data size, operation mix, ordering, update rate, key distribution, concurrency, and latency requirements a design must serve. A structure is only good relative to this shape: a sorted slice may beat a hash table for tiny static data, while a B-tree wins when range scans and storage locality dominate.

**[Trade-off](terms/trade-off.md)** A trade-off is an intentional exchange of one desirable property for another, such as memory for speed, ordering for constant-time lookup, or decoupling for operational complexity. Good engineering makes the exchange explicit and ties it to a workload instead of treating a pattern or structure as universally superior.

## Cost and memory

Complexity predicts growth; memory hierarchy explains why two algorithms with similar growth can behave very differently on real hardware.

**[Time Complexity](terms/time-complexity.md)** Time complexity models how the amount of work grows with the size of the input. It usually counts dominant operations and ignores machine-specific constants so that growth can be compared across implementations.

**[Space Complexity](terms/space-complexity.md)** Space complexity models how much additional memory an algorithm needs as the input grows. It includes auxiliary structures and recursion frames; an in-place algorithm can save memory even when its time complexity is unchanged.

**[Big-O Notation](terms/big-o-notation.md)** Big-O notation gives an asymptotic upper bound on growth, such as O(1), O(log n), O(n), or O(n log n). It removes lower-order terms and constants to expose the shape that dominates at scale, but it does not mean “exact runtime” or automatically mean “fast.”

**[Worst, Average, and Best Case](terms/worst-average-and-best-case.md)** Worst-, average-, and best-case complexity describe different input-dependent costs for the same algorithm. The relevant case depends on the risk model: adversarial services care about worst case, while randomized or well-distributed workloads may justify expected cost.

**[Amortized Analysis](terms/amortized-analysis.md)** Amortized analysis spreads occasional expensive operations across a longer sequence of cheap operations. Dynamic-array growth is the classic example: an individual append may copy O(n) elements, but geometric growth makes the average cost per append O(1).

**[Memory Hierarchy](terms/memory-hierarchy.md)** The memory hierarchy is the layered path from CPU registers and caches through RAM to persistent storage, with larger layers becoming progressively slower. Algorithms that touch less data and reuse nearby data often outperform theoretically similar algorithms that cause frequent cache misses or storage reads.

**[Cache Line](terms/cache-line.md)** A cache line is the fixed-size block of adjacent memory transferred between main memory and a CPU cache. Reading one element often fetches its neighbors too, which makes compact arrays efficient and pointer-heavy structures expensive despite similar Big-O notation.

**[Spatial Locality](terms/spatial-locality.md)** Spatial locality is the tendency to access memory addresses close to addresses accessed recently. Sequential scans exploit it because one cache-line fetch supplies several upcoming elements.

**[Temporal Locality](terms/temporal-locality.md)** Temporal locality is the tendency to reuse the same data or instructions within a short period. Frequently reused working sets remain in fast caches, while data revisited only after a long delay is more likely to be fetched again from slower memory.

**[Prefetching](terms/prefetching.md)** Prefetching is the act of loading data before the processor explicitly requests it, either automatically by hardware or deliberately by software. Predictable sequential access is easy to prefetch; irregular pointer chasing is not, which is another reason contiguous structures often win.

## Core data structures

Data structures are grouped by the question they answer cheaply: position, arrival order, exact key, sorted order, priority, prefix, relationship, connectivity, or approximate membership.

**[Array](terms/array.md)** An array is a contiguous block of same-sized elements addressed by numeric position. Contiguity gives O(1) indexing and strong locality, while insertion or removal in the middle requires shifting elements.

**[Dynamic Array](terms/dynamic-array.md)** A dynamic array is an array-backed sequence that allocates a larger backing array when its capacity is exhausted. Geometric growth keeps append amortized O(1), but growth copies elements and slices may alias the same backing storage.

**[Linked List](terms/linked-list.md)** A linked list stores elements in separate nodes connected by references rather than in one contiguous block. It supports local insertion and removal when a node is already known, but loses cache locality and does not provide O(1) positional lookup.

**[Singly Linked List](terms/singly-linked-list.md)** A singly linked list gives each node a reference to the next node. It is compact and easy to prepend to, but traversal is one-way and deleting a node normally requires its predecessor.

**[Doubly Linked List](terms/doubly-linked-list.md)** A doubly linked list gives each node references to both the previous and next nodes. The extra pointer enables O(1) removal and movement when the node is known, which is why LRU caches pair it with a hash table.

**[Stack](terms/stack.md)** A stack is a last-in, first-out structure: the newest item is removed first. It models nesting, undo, expression evaluation, and depth-first exploration; recursion uses the call stack implicitly.

**[Queue](terms/queue.md)** A queue is a first-in, first-out structure: the oldest item is removed first. It models arrival order, fairness, breadth-first search, and work waiting for consumers.

**[Deque](terms/deque.md)** A deque is a double-ended queue that supports insertion and removal at both ends. It can behave as either a stack or queue and supports monotonic-window algorithms that discard obsolete items from both ends.

**[Ring Buffer](terms/ring-buffer.md)** A ring buffer stores a bounded queue in an array and wraps read and write indexes back to the beginning. It avoids shifting elements and repeated allocation, making it useful for bounded queues, streaming buffers, and recent-history windows.

**[Hash Table](terms/hash-table.md)** A hash table maps a key to an array location using a hash function and resolves collisions when multiple keys choose the same area. It provides O(1) expected exact lookup when the load factor is controlled, but it does not preserve key order.

**[Hash Function](terms/hash-function.md)** A hash function deterministically converts a key into a fixed-size value used to choose a table location. Equal keys must hash equally, and a well-designed table hash spreads ordinary and adversarial keys so that collisions remain manageable.

**[Hash Collision](terms/hash-collision.md)** A hash collision occurs when different keys map to the same table location or hash value. Collisions are inevitable, so correctness and performance depend on a collision-resolution strategy rather than on trying to eliminate them.

**[Load Factor](terms/load-factor.md)** Load factor is the ratio of stored entries to available hash-table slots. Keeping it below a design threshold limits probe or chain length; resizing restores the bound but may cause an O(n) insertion event.

**[Collision Resolution](terms/collision-resolution.md)** Collision resolution is the mechanism a hash table uses to distinguish keys that map to the same area. Separate chaining stores colliding entries in buckets, while open addressing probes other slots in the same array.

**[Binary Search Tree](terms/binary-search-tree.md)** A binary search tree stores smaller keys in the left subtree and larger keys in the right subtree. The ordering makes search, insertion, deletion, and sorted traversal proportional to tree height, which becomes O(n) if the tree degenerates.

**[Balanced Search Tree](terms/balanced-search-tree.md)** A balanced search tree maintains a height bound while keys are inserted and removed. The additional balance invariant guarantees O(log n) ordered operations instead of relying on favorable insertion order.

**[AVL Tree](terms/avl-tree.md)** An AVL tree is a balanced binary search tree that tightly limits the height difference between child subtrees. Its stricter balance gives fast lookups but may require more rotations during updates than a red-black tree.

**[Red-Black Tree](terms/red-black-tree.md)** A red-black tree is a balanced binary search tree whose coloring rules keep height logarithmic. Its looser balance reduces update rotations while still guaranteeing O(log n) search, insertion, and deletion.

**[B-Tree](terms/b-tree.md)** A B-tree is a balanced multiway search tree whose nodes hold many keys and children. High fan-out reduces tree height and storage-page reads, which is why databases and file systems use B-trees instead of pointer-heavy binary trees.

**[B+ Tree](terms/b-plus-tree.md)** A B+ tree is a B-tree variant that keeps records or record pointers in linked leaf nodes while internal nodes guide searches. Linked leaves make range scans efficient, and compact internal nodes preserve high fan-out.

**[Skip List](terms/skip-list.md)** A skip list maintains several probabilistic levels of forward links above an ordered linked list. The higher levels skip large ranges, producing expected O(log n) search and update with simpler concurrency behavior than many balanced trees.

**[Heap](terms/heap.md)** A heap is an array-backed tree with a weak order invariant, such as every parent being no greater than its children in a min-heap. The invariant exposes the minimum or maximum in O(1) and supports insertion and removal in O(log n), but does not keep all elements sorted.

**[Priority Queue](terms/priority-queue.md)** A priority queue removes the item with the highest or lowest priority rather than the oldest item. Heaps are the usual implementation because they support efficient incremental scheduling, top-k selection, and graph algorithms.

**[Trie](terms/trie.md)** A trie stores keys by spelling them along edges, so common prefixes share structure. Lookup cost depends mainly on key length rather than on the number of keys, making tries useful for autocomplete and prefix queries.

**[Radix Trie](terms/radix-trie.md)** A radix trie compresses chains of single-child trie nodes into multi-character edges. Path compression reduces memory and traversal overhead while preserving prefix-based lookup.

**[Graph](terms/graph.md)** A graph represents entities as vertices and relationships as edges. The representation exposes problems involving routes, dependencies, connectivity, reachability, and flows that do not fit a simple sequence or hierarchy.

**[Adjacency List](terms/adjacency-list.md)** An adjacency list stores, for each vertex, the vertices or edges directly connected to it. It uses O(V + E) space and is the default representation for sparse graphs and traversal algorithms.

**[Adjacency Matrix](terms/adjacency-matrix.md)** An adjacency matrix stores graph connectivity in a V-by-V table. It provides O(1) edge-existence checks but uses O(V²) space, making it appropriate mainly for dense or small graphs.

**[Directed Acyclic Graph](terms/directed-acyclic-graph.md)** A directed acyclic graph, or DAG, is a directed graph with no path that returns to its starting vertex. DAGs model dependency order, build graphs, workflows, and computations that can be topologically sorted.

**[Union-Find](terms/union-find.md)** Union-Find maintains a collection of disjoint sets under two operations: find an element’s representative and merge two sets. With path compression and union by rank or size, connectivity checks are effectively constant time for practical workloads.

**[Path Compression](terms/path-compression.md)** Path compression rewrites parent links during a Union-Find lookup so visited elements point closer to the set root. Repeated finds flatten the forest and are the main reason Union-Find approaches constant-time behavior.

**[Bloom Filter](terms/bloom-filter.md)** A Bloom filter is a compact probabilistic set that can prove an item is absent but may falsely report that it is present. It is useful as a cheap gate before expensive storage or network lookups when false positives are acceptable and false negatives are not.

**[Count-Min Sketch](terms/count-min-sketch.md)** A Count-Min Sketch estimates item frequencies in a stream using several small hash-indexed counters. It overestimates rather than underestimates and trades exact counts for bounded memory at very large cardinality.

**[HyperLogLog](terms/hyperloglog.md)** HyperLogLog estimates the number of distinct items by observing statistical patterns in hashed values. It provides useful cardinality estimates with tiny fixed memory, making it common in large-scale analytics.

## Core algorithms

Algorithms are best remembered by the invariant they maintain: ordered regions, shrinking boundaries, visited frontiers, relaxed distances, cached subproblems, or a reversible partial solution.

**[Sorting](terms/sorting.md)** Sorting rearranges records into an order defined by a comparison or key. Order is often a preprocessing investment that unlocks binary search, deduplication, merging, grouping, and simpler downstream algorithms.

**[Stable Sort](terms/stable-sort.md)** A stable sort preserves the original relative order of records whose sort keys compare equal. Stability allows several keys to be sorted in stages and preserves meaningful prior ordering among ties.

**[Comparison Sort](terms/comparison-sort.md)** A comparison sort learns order only by comparing pairs of elements. The decision-tree lower bound means general comparison sorting cannot beat O(n log n) in the worst case.

**[Quicksort](terms/quicksort.md)** Quicksort partitions elements around a pivot and recursively sorts the partitions. It is cache-friendly and fast on average, but poor pivot behavior causes O(n²) work unless implementations randomize or add safeguards.

**[Mergesort](terms/mergesort.md)** Mergesort recursively sorts halves and merges the sorted results. It guarantees O(n log n) time and is naturally stable, at the cost of extra memory for ordinary array implementations.

**[Heapsort](terms/heapsort.md)** Heapsort builds a heap and repeatedly removes its extreme element into the final sorted position. It guarantees O(n log n) time with O(1) auxiliary array space, but usually has worse locality and constants than tuned quicksort variants.

**[Counting Sort](terms/counting-sort.md)** Counting sort orders integer-like keys by counting how many times each key value occurs. It can run in O(n + k) without comparisons when the key range k is sufficiently small relative to the input.

**[Binary Search](terms/binary-search.md)** Binary search repeatedly discards half of an ordered search interval. Its invariant is that the answer remains inside the current interval, giving O(log n) search when the data or predicate is monotonic.

**[Monotonic Predicate](terms/monotonic-predicate.md)** A monotonic predicate changes truth value in only one direction across an ordered domain. Binary search can locate the first true or last false boundary even when no literal sorted array exists.

**[Binary Search on the Answer](terms/binary-search-on-the-answer.md)** Binary search on the answer searches a numeric or ordered solution space using a monotonic feasibility test. It converts “find the minimum capacity that works” into repeated yes-or-no checks instead of constructing every candidate.

**[Two Pointers](terms/two-pointers.md)** The two-pointers technique moves two indexes through a sequence while maintaining a relationship between the regions they delimit. When movement is monotonic, it often reduces nested O(n²) scans to O(n), especially on sorted data.

**[Sliding Window](terms/sliding-window.md)** A sliding window maintains incremental state for a contiguous region while its boundaries move forward. It avoids recomputing each region from scratch and works when adding and removing boundary elements updates validity predictably.

**[Prefix Sum](terms/prefix-sum.md)** A prefix sum stores cumulative values so that a range aggregate can be obtained from two prefix values. It trades O(n) preprocessing and memory for O(1) range-sum queries and often handles cases where a sliding window cannot shrink monotonically.

**[Recursion](terms/recursion.md)** Recursion solves a problem by calling the same procedure on a strictly smaller instance until a base case is reached. The call stack stores pending work, so correctness needs a reachable base case and resource safety needs bounded recursion depth.

**[Divide and Conquer](terms/divide-and-conquer.md)** Divide and conquer splits a problem into independent subproblems, solves them, and combines their results. It explains algorithms such as mergesort and often yields logarithmic recursion depth when each split is balanced.

**[Breadth-First Search](terms/breadth-first-search.md)** Breadth-first search explores a graph in layers using a queue. In an unweighted graph, the first time it reaches a vertex is through a shortest path measured in number of edges.

**[Depth-First Search](terms/depth-first-search.md)** Depth-first search follows one path as far as possible before backtracking. It exposes graph structure for cycle detection, component discovery, topological reasoning, and exhaustive search.

**[Visited Set](terms/visited-set.md)** A visited set records graph states that have already been discovered or fully processed. It prevents infinite revisits in cyclic graphs and determines whether traversal work stays O(V + E) instead of exploding through duplicate paths.

**[Shortest Path](terms/shortest-path.md)** A shortest-path problem asks for the minimum-cost route between vertices under a defined edge-cost model. The correct algorithm depends on the model: BFS for unweighted edges, Dijkstra for non-negative weights, Bellman-Ford when negative weights may occur.

**[Edge Relaxation](terms/edge-relaxation.md)** Edge relaxation tries to improve a known distance to one vertex by traveling through another vertex and an edge. Shortest-path algorithms differ mainly in the order and number of times they perform this same update.

**[Dijkstra Algorithm](terms/dijkstra-algorithm.md)** Dijkstra’s algorithm repeatedly finalizes the unsettled vertex with the smallest known distance and relaxes its outgoing edges. A priority queue makes it efficient, but correctness requires non-negative edge weights so finalized distances cannot later improve.

**[Bellman-Ford Algorithm](terms/bellman-ford-algorithm.md)** Bellman-Ford repeatedly relaxes every edge to compute shortest paths even when some edge weights are negative. It is slower than Dijkstra but can detect a reachable negative-weight cycle when distances continue improving after V−1 rounds.

**[Topological Sort](terms/topological-sort.md)** A topological sort orders the vertices of a DAG so every prerequisite appears before the vertices that depend on it. It turns dependency constraints into a valid execution order and also reveals a cycle when no full ordering exists.

**[Greedy Algorithm](terms/greedy-algorithm.md)** A greedy algorithm commits to the locally best available choice without revisiting earlier choices. It is correct only when the problem has a property, often proved by an exchange argument, showing that local choices can be part of an optimal global solution.

**[Dynamic Programming](terms/dynamic-programming.md)** Dynamic programming solves overlapping subproblems once and reuses their answers. Its practical design task is to define a sufficient state and recurrence; cost then becomes roughly the number of states times the work per transition.

**[Memoization](terms/memoization.md)** Memoization is top-down dynamic programming that caches results of recursive subproblems on demand. It often mirrors the mathematical recurrence closely and avoids computing unreachable states, while retaining recursion overhead and depth limits.

**[Tabulation](terms/tabulation.md)** Tabulation is bottom-up dynamic programming that fills a table in an order where every dependency is already available. It avoids recursion overhead and can enable memory compression, but requires a correct fill order and explicit base states.

**[Backtracking](terms/backtracking.md)** Backtracking performs depth-first search over partial solutions, choosing an option, exploring it, undoing the choice, and trying another. It is the direct model for permutations and constraint satisfaction, but its exponential search must be controlled with pruning and deduplication.

**[Pruning](terms/pruning.md)** Pruning stops exploring a partial solution when it cannot lead to a valid or better complete solution. Early, cheap pruning is the main source of practical speed in otherwise exponential backtracking searches.

## Software design patterns

Design patterns name recurring tensions in construction, composition, and behavior. The useful part is the trade-off and intent, not reproducing a ceremonial class diagram.

**[Design Pattern](terms/design-pattern.md)** A design pattern is a named, reusable resolution to a recurring design tension in a particular context. It supplies shared vocabulary and trade-offs, but should be introduced only after the variation or coupling it addresses is real.

**[Indirection](terms/indirection.md)** Indirection inserts a function, interface, wrapper, registry, or message between a caller and the thing that performs the work. It can isolate change and enable substitution, but every extra hop makes control flow and failure behavior less visible.

**[Composition](terms/composition.md)** Composition builds behavior by arranging smaller objects or functions rather than inheriting from a large hierarchy. It keeps responsibilities local and lets combinations vary per instance, which is why it is the dominant pattern mechanism in Go.

**[Dependency Injection](terms/dependency-injection.md)** Dependency injection supplies an object’s collaborators from the outside instead of constructing or locating them internally. Dependencies become visible in signatures, tests can substitute implementations, and lifetime ownership moves to the composition root.

**[Factory](terms/factory.md)** A factory centralizes the decision about which concrete implementation to construct and can return a shared interface. It earns its indirection when callers must not know the concrete type or when construction depends on runtime configuration.

**[Builder](terms/builder.md)** A builder accumulates construction choices and creates a validated object once configuration is complete. It is useful when construction has many optional or ordered steps, but partially built objects should not escape into normal use.

**[Functional Options](terms/functional-options.md)** Functional options represent optional constructor settings as functions applied to an object during construction. They give Go named, defaultable configuration without an ever-growing positional constructor or a mutable half-built object.

**[Singleton](terms/singleton.md)** A singleton enforces or exposes one process-wide instance of a component. The lifetime requirement may be legitimate, but hidden global access creates coupling and test pollution; constructing once and injecting the instance is usually safer.

**[Prototype](terms/prototype.md)** The prototype pattern creates a new object by copying an already configured exemplar. It can avoid repeated setup, but shallow copies of slices, maps, pointers, or nested objects may accidentally share mutable state.

**[Object Pool](terms/object-pool.md)** An object pool reuses expensive-to-create objects instead of allocating or initializing a new one for every use. Reuse is safe only when every object is fully reset and the pool does not retain more memory or resources than it saves.

**[Adapter](terms/adapter.md)** An adapter translates one interface or data model into another while preserving the underlying behavior. It belongs at boundaries and must keep vendor-specific types from leaking into the domain interface it claims to protect.

**[Decorator](terms/decorator.md)** A decorator wraps an object with the same interface and adds behavior before, after, or around delegation. Because the interface is preserved, decorators can form ordered chains such as HTTP middleware, where order becomes part of policy.

**[Proxy](terms/proxy.md)** A proxy preserves an interface while controlling access to the real object. It can add caching, authorization, lazy creation, or remoteness, but must not hide important cost or distributed failure modes from callers.

**[Facade](terms/facade.md)** A facade exposes a small, purpose-built interface over a larger subsystem. It reduces caller knowledge and allows the subsystem to change, but can become a god object if every special case is added to the same wrapper.

**[Composite Pattern](terms/composite-pattern.md)** The composite pattern gives individual objects and groups of objects the same interface. Clients can treat a leaf and a tree uniformly, making recursive structures such as file systems, UI trees, and syntax trees easier to traverse.

**[Strategy](terms/strategy.md)** A strategy represents a replaceable algorithm or policy as a function value or small interface. It is appropriate when behavior genuinely varies by request, configuration, or test; one permanent implementation does not justify the abstraction.

**[Observer](terms/observer.md)** An observer arrangement lets one component publish a notification to a changing set of reactions. The decoupling is useful only when delivery order, blocking, errors, and unsubscription are explicitly defined.

**[Command Pattern](terms/command-pattern.md)** The command pattern represents a request and its arguments as data that can be stored or passed around. Once reified, work can be queued, retried, logged, scheduled, or paired with an inverse operation for undo.

**[State Machine](terms/state-machine.md)** A state machine models a system as one explicit state plus a controlled set of legal transitions. It prevents contradictory boolean combinations and makes lifecycle rules, terminal states, and transition side effects auditable.

**[Iterator](terms/iterator.md)** An iterator separates traversal from the internal representation of a collection or generated sequence. Modern languages often provide this pattern directly through range loops, generators, or yield functions, so custom iterator objects are rarely necessary.

**[Template Method](terms/template-method.md)** Template method defines a stable algorithm skeleton while allowing selected steps to vary. In composition-oriented languages, passing the varying steps as functions or interfaces is usually safer than inheritance-based overriding.

**[Visitor](terms/visitor.md)** A visitor centralizes new operations over a fixed family of data variants. It favors adding operations over adding types; in Go, a type switch often performs the same job with less ceremony but weaker exhaustiveness guarantees.

## Communication and distributed systems

Once work crosses a process boundary, calls can time out, messages can duplicate, consumers can lag, and overload can spread. These terms describe the control mechanisms around that uncertainty.

**[Request-Response](terms/request-response.md)** Request-response is an interaction in which one party sends a request and waits for a corresponding result or failure. It is simple and direct but couples participants in time: both sides and the network path must be available within the caller’s deadline.

**[Remote Procedure Call](terms/remote-procedure-call.md)** A remote procedure call, or RPC, presents a network interaction through a function-like interface. The syntax may resemble a local call, but latency, partial failure, serialization, retries, and uncertain outcomes remain network concerns.

**[Timeout](terms/timeout.md)** A timeout is a local limit on how long an operation may wait before the caller stops waiting. It bounds resource retention and latency, but expiration does not prove that remote work failed or was cancelled.

**[Deadline](terms/deadline.md)** A deadline is the absolute time by which an operation and its downstream work should complete. Propagating one shared budget prevents each service hop from independently consuming a full timeout and exceeding the caller’s total latency bound.

**[Retry](terms/retry.md)** A retry repeats an operation after a transient failure or uncertain result. Retries improve availability only when the operation is safe to repeat, attempts are bounded, and backoff prevents added load from amplifying the original failure.

**[Idempotency](terms/idempotency.md)** An operation is idempotent when repeating the same logical request has the same intended effect as performing it once. Idempotency is the main correctness tool for retries and at-least-once delivery, especially for payments, reservations, and state transitions.

**[Idempotency Key](terms/idempotency-key.md)** An idempotency key is a stable identifier that lets a service recognize repeated attempts of the same logical request. The service stores or reconstructs the first outcome so later attempts do not repeat side effects.

**[Message Queue](terms/message-queue.md)** A message queue stores work until a consumer is ready to process it. It decouples producers and consumers in time and absorbs temporary rate differences, but introduces delivery semantics, lag, and operational state.

**[Competing Consumers](terms/competing-consumers.md)** Competing consumers are multiple workers reading from the same queue so each message is handled by one of them. They increase throughput, but global ordering is normally lost unless messages are partitioned by an ordering key.

**[Acknowledgement](terms/acknowledgement.md)** An acknowledgement tells a broker that a delivered message has been processed far enough to remove or advance it. Acknowledging before the result is durable risks message loss; acknowledging afterward allows redelivery and therefore requires idempotent handling.

**[Redelivery](terms/redelivery.md)** Redelivery is the broker sending a message again because the earlier delivery was not acknowledged or its lease expired. It is normal behavior in at-least-once systems, not an exceptional corner case, so consumers must detect or safely absorb duplicates.

**[Delivery Semantics](terms/delivery-semantics.md)** Delivery semantics describe whether a message may be lost, duplicated, or processed more than once. At-most-once favors no duplicates but may lose work; at-least-once favors no loss but requires idempotency; exactly-once is usually an end-to-end processing property rather than a broker promise.

**[Dead-Letter Queue](terms/dead-letter-queue.md)** A dead-letter queue stores messages that repeatedly fail normal processing or violate a policy. It isolates poison messages from the main flow, but it is useful only when monitored and paired with diagnosis, replay, or disposal procedures.

**[Queue Depth](terms/queue-depth.md)** Queue depth is the number of messages waiting to be processed. A persistently rising depth signals that arrival rate exceeds sustainable processing rate or that consumers are failing, blocked, or underprovisioned.

**[Publish-Subscribe](terms/publish-subscribe.md)** Publish-subscribe delivers each published message to multiple interested subscribers rather than to one competing worker. It decouples producers from knowledge of consumers, allowing independent reactions while multiplying delivery and observability concerns.

**[Event](terms/event.md)** An event is a statement that something already happened in a domain or system. Consumers decide how to react; naming an instruction as an event hides ownership and turns a factual record into a command in disguise.

**[Command Message](terms/command-message.md)** A command message asks a specific capability or owner to perform an action. Unlike an event, it expresses intent and may be accepted or rejected, so ownership, idempotency, and result handling must be clear.

**[Event-Driven Architecture](terms/event-driven-architecture.md)** Event-driven architecture coordinates components through emitted facts and asynchronous reactions. It reduces direct coupling but creates eventual consistency, hidden control flow, schema-evolution obligations, and a need for correlation and replay tooling.

**[Eventual Consistency](terms/eventual-consistency.md)** Eventual consistency means replicas or services may temporarily disagree but converge after pending updates propagate and are processed. The user experience and business rules must tolerate intermediate states instead of assuming every read immediately reflects every prior write.

**[Choreography](terms/choreography.md)** Choreography coordinates a workflow through participants reacting to events without one central controller. It keeps services autonomous but can create long, implicit event chains that are hard to trace and change safely.

**[Orchestration](terms/orchestration.md)** Orchestration coordinates a workflow through a component that explicitly directs each step and records progress. It makes control flow and recovery visible, at the cost of a central workflow dependency and stronger knowledge of participating capabilities.

**[Compensation](terms/compensation.md)** A compensation is a business action that counteracts the effect of an earlier completed step when a distributed workflow cannot continue. It is not database rollback: the original action happened and the compensating action may have different rules, costs, and failure modes.

**[Event Sourcing](terms/event-sourcing.md)** Event sourcing stores an entity’s sequence of state-changing events as the source of truth and derives current state by replaying them. It gives history and temporal reconstruction, but requires durable event schemas, deterministic evolution, snapshots, and careful correction procedures.

**[Schema Evolution](terms/schema-evolution.md)** Schema evolution is the controlled change of message or event formats while old producers, stored data, and consumers may still exist. Compatible defaults, versioning rules, and tolerant readers prevent a deployment from breaking asynchronous history.

**[Transactional Outbox](terms/transactional-outbox.md)** A transactional outbox writes a state change and a pending message record in the same local database transaction. A separate publisher later sends the message, eliminating the dual-write gap in which business data commits but the corresponding event is lost.

**[Stream](terms/stream.md)** A stream is a potentially unbounded ordered flow of records processed incrementally rather than as one finite batch. Streaming systems must define partition ordering, flow control, recovery position, and how time-based computations handle late data.

**[Backpressure](terms/backpressure.md)** Backpressure is a signal or mechanism that prevents a fast producer from overwhelming a slower consumer. It must propagate end to end through bounded buffers, demand, credits, blocking, dropping, or degradation; an unbounded queue only postpones failure.

**[Flow Control](terms/flow-control.md)** Flow control regulates how much data a sender may have in flight based on receiver capacity. Pull protocols, credits, bounded concurrency, and window sizes make capacity explicit and keep memory use predictable.

**[Event Time and Processing Time](terms/event-time-and-processing-time.md)** Event time is when a record’s real-world event occurred, while processing time is when the system handled it. Out-of-order and delayed records make the distinction essential for correct windows, alerts, and analytics.

**[Resumability](terms/resumability.md)** Resumability is the ability to restart a stream or long-running transfer from a known durable position. Offsets, checkpoints, sequence numbers, and idempotent sinks prevent a transient disconnect from forcing complete replay or losing data.

**[Circuit Breaker](terms/circuit-breaker.md)** A circuit breaker stops calling a dependency after failures cross a threshold and later allows controlled probes for recovery. It converts repeated slow failure into fast failure, protects resources, and gives the dependency time to recover.

**[Bulkhead](terms/bulkhead.md)** A bulkhead isolates resource pools so overload or failure in one dependency or workload cannot consume all shared capacity. Separate worker pools, connection pools, and concurrency limits contain blast radius even when the failing path remains active.

**[Exponential Backoff and Jitter](terms/exponential-backoff-and-jitter.md)** Exponential backoff increases delay between retries, while jitter randomizes the delay across clients. Together they reduce synchronized retry storms and give a recovering dependency a chance to serve useful work.

**[Rate Limiting](terms/rate-limiting.md)** Rate limiting enforces how much traffic a caller, tenant, or workload may submit over time. It protects fairness and planned capacity before the system is saturated, often using token-bucket or leaky-bucket models.

**[Load Shedding](terms/load-shedding.md)** Load shedding deliberately rejects or degrades work when the system lacks capacity to complete it reliably. Rejecting early preserves latency and recovery for admitted requests; accepting everything creates longer queues and broader failure.

**[Fallback](terms/fallback.md)** A fallback returns an alternative result or reduced capability when the preferred dependency is unavailable. It is safe only when stale, cached, partial, or default data is acceptable and does not silently violate business correctness.

## Practical composition and selection

Real designs often combine simple structures. Selection starts from required operations and scale, then composes indexes, ordering structures, queues, and caches where one structure cannot satisfy every requirement.

**[Composite Data Structure](terms/composite-data-structure.md)** A composite data structure combines two or more ordinary structures so each supplies an operation the others cannot provide efficiently. The design must maintain a cross-structure invariant so updates cannot leave the indexes or ordering views inconsistent.

**[LRU Cache](terms/lru-cache.md)** A least-recently-used cache evicts the entry that has gone unused for the longest time. A hash table provides O(1) lookup while a doubly linked list provides O(1) recency updates and eviction; both must be updated atomically.

**[Ordered Map](terms/ordered-map.md)** An ordered map combines key-based lookup with a defined iteration order. It may use a balanced tree for key order or a hash table plus linked order for insertion or access order, depending on which meaning of “ordered” is required.

**[Top-K](terms/top-k.md)** A top-k problem asks for the k largest, smallest, or highest-priority items without necessarily sorting the full input. A bounded heap reduces work and memory when k is much smaller than n, while full sorting is simpler when complete order is needed anyway.

**[Index](terms/index-structure.md)** An index is an auxiliary structure that makes selected queries faster by storing an additional searchable view of data. The speedup costs memory and write work because every relevant update must also maintain the index.

**[Data-Structure Selection](terms/data-structure-selection.md)** Data-structure selection is the process of matching required operations and workload constraints to the structure whose invariant makes those operations cheap. Start with the dominant operation, required ordering, update pattern, data size, and failure constraints rather than with a favorite implementation.

**[Scale Threshold](terms/scale-threshold.md)** A scale threshold is the point at which a previously acceptable algorithm or structure becomes dominated by growth, memory movement, or operational overhead. Thresholds depend on constants and hardware as well as Big-O, so measurement should confirm the crossover predicted by the mental model.
