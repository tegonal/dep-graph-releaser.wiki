Dependent Graph Releaser is a tool which helps you with releasing a project and its dependent projects.
Its aim is to simplify the process of using up-to-date internal dependencies.
 
A simple example: having project `A -> B -> C` we want to automate the following process:
- release C
- update the dependency in B
- release B
- update the dependency in A
- release A

It will start of with supporting only maven projects and requires Jenkins integration.

You can also merely use it to get an HTML which represents a pipeline showing you, how you would need to release the projects manually. It generates kind of a bottom up dependency graph, or in other words a dependents graph.
**Visit** the [online example](https://loewenfels.github.io/dep-graph-releaser/#./release.json) to get a first impression.


The following pages shall help you setting up dep-graph-releaser in your environment.
- [[Local Usage|Local Usage]]
- [[Jenkins Server|Jenkins Server]]
- [[Known Limitations|Known Limitations]]

Have a look at [[Pipeline|Pipeline]], [[Menu Bar|Menu Bar]] and [[Context Menu|Context Menu]] to get to know the functionalities dep-graph-releaser provides.

# License
Dependent Graph Releaser is licensed under [EUPL 1.2](https://joinup.ec.europa.eu/collection/eupl/eupl-text-11-12).

# Contributors
See table in [README](https://github.com/loewenfels/dep-graph-releaser#contributors)