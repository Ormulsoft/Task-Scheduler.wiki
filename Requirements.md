# Overall Goal
To develop a branch-and-bound type algorithm that solves the scheduling problem optimally for small input graphs.

## Visualization of search Requirements
The base requirement as set by the client is to provide live visual feedback of the search for the optimal solution.
<br>
* Live update of the search while it's in progress
* Presented information should be meaningful and a reflection of the search
* Must be more than a progress bar or anything akin to it.
Everything else is up to our team to design and implement.

## Implementation technologies
### Languages & Libraries
* Must be implemented in JAVA
* External libraries can be used but must be separated from our work
* For parallelization, we have to use either Parallel Task or Pyjama
### OS
Must work for both Linux and windows
### Interface
Must be packed in a jar and be invokable in the command line with parameters
<br>

Java —jar scheduler .jar 
<br>

INPUT.dot P (OPTION) INPUT. dot a task graph with integer weights in dot format 
<br>

P number of processors to schedule the INPUT graph on 
Optional:
<br>

—p N use N cores for execution in parallel (default is sequential) 
<br>

—v visualise the search 
<br>

—o °Timm output file is named OUTPUT (default is INPUT—output.dot) 