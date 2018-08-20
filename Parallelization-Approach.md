# A* Parallelization

The A* algorithm was parallelized using basic Java threads. The number of threads created is based on the CLI number of cores input. These A* threads concurrently access the same data structures containing the current state space and closed states, and effectively speed up the algorithm.

# BB A* Parallelization

The Branch and Bound A* algorithm (named DFS) has a parallel implementation using the Fork-Join framework provided by the Java API. The number of cores specified in the CLI is inputted into the thread pool constructor, which invokes an initial DFSTask. Every algorithm recursion generates as a new DFSTask object which and fired on an individual fork thread.