## The Minimalist Architecture: Lua + Graph Algorithms + Task-Specific Modules

Combining the **Unix philosophy**, **Data-Oriented Design**, and **capability-based sandboxing** strips away decades of enterprise OOP and "batteries-included" bloat. 

A mental model built around **Lua + Graph Algorithms + Task-Specific Modules** covers nearly every real-world computing problem:

* **Most software problems are just graphs in disguise.** Build systems, Git commit histories, package dependency trees, compilers (ASTs/CFGs), UI layout trees, state machines, routing tables, and task schedulers—almost every non-trivial problem boils down to nodes, edges, and traversals. Once you have solid graph primitives, half of what people write giant frameworks for turns into a 50-line topological sort or BFS.
* **Lua is the universal glue.** Lua's single data structure (the table) effortlessly represents trees, graphs, lists, and associative arrays without forcing rigid class hierarchies, type gymnastics, or heavy runtime overhead. It stays out of the way and lets you express pure logic.
* **Task-specific modules enforce strict boundaries.** Instead of dumping sockets, HTTP servers, and process spawners into the global namespace by default, you load *only* the exact C/Rust/Zig module the task requires—and nothing else. A build tool gets filesystem-read and process-spawn; a config evaluator gets pure math and strings; a router gets packet buffers.

[Programming_Paradigms](Theory/Programming_Paradigms/README.md)


[Jokes.md](Misc/Jokes.md)
