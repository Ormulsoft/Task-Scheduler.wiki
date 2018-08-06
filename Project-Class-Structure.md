Our project currently operates with the below classes and package structure. We have used standard OO thinking to separate classes into packages based on their function/module.

The Javadocs are available [here](https://eugene-bulog.github.io/Softeng-306-Group-15/).

# alg Package
This package contains the classes representing different algorithms. Each algorithm implements the Algorithm interface, for easy switching.
### alg.AStarAlgorithm Class implements alg.Algorithm
### alg.Algorithm Interface
### alg.AlgorithmStub Class implements alg.Algorithm
### alg.SequentialAlg Class implements alg.Algorithm
## alg.cost Package
This package contains the Cost interface, and any classes that implement it. These classes are used for the algorithm cost function, and can be easily swapped out for each other.
### alg.cost.CostFunction Interface
### alg.cost.TestCostFunction Class implements alg.cost.CostFunction

# io Package
This package contains the reading and writing components of the project. It also contains the Main class, which is the entry point of the program.
### io.Input Class
### io.Main Class
### io.Output Class

# util Package
This package contains various utility classes such as classes extending those of third party libraries, and useful tools like a benchmarker.
### util.BenchmarkSingleton Class
### util.PartialScheduleGrph Class extends util.ScheduleGrph
### util.ScheduleDotWriter Class
### util.ScheduleGrph Class
