Our implementation of this project relies primarily on a standard A* algorithm (adapted to the problem space), but reverts to a DFS algorithm when memory issues or a timeout are encountered. This allows for an extremely fast runtime (thanks to A*), while still retaining robustness due to DFS acting as a slower but less memory-hungry failsafe.

# A* Algorithm
Our A* implementation is based heavily on the work of Oliver Sinnen (see: Reducing the solution space of optimal task scheduling https://researchspace.auckland.ac.nz/handle/2292/30213). Thanks to Oliver's research, we were able to implement several pruning techniques to greatly reduce the search space and therefore improve both speed and resource use. These techniques are as follows:

## Closed List
## Processor Normalization
## Identical Tasks
## Fixed Task Order

# DFS Algorithm