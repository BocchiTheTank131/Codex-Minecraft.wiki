# Chunk streaming

Chunk streaming loads terrain around the player while retaining separate render and simulation distances. Work is asynchronous, but main-thread integration, lighting and driver operations can still take measurable time.

## Work ownership

Generation workers compute deterministic chunk data. The main thread integrates relevant results and captures immutable mesh inputs, including neighboring block/light halos. Mesh workers build CPU geometry, and the graphics thread validates and uploads completed results. Revision, identity and epoch checks reject stale work after edits, travel or world changes.

## Priorities and backpressure

Distance dominates the priority score, with heading bias and urgent player edits affecting ordering. Looking away defers work rather than permanently excluding it. This is not a guarantee that sprinting or flight never causes pop-in. Admission limits bound queues, neighbor arrivals are coalesced to avoid redundant remeshing, and obsolete requests/results are discarded.

Worker plans consider hardware and streaming quality; dynamic activity can rebalance when meshing falls behind generation. Condition variables let idle workers sleep. Integration, mesh dispatch and uploads use soft per-stage budgets and job counts. These limits do not sum to a guaranteed maximum frame duration.

## Unloading and reuse

Distant chunks detach resources. GPU retirement fences delay reuse until safe, and bounded cleanup spreads releases over frames. CPU block/light payloads can be freed by background workers. Shared pages and capped reusable scratch storage reduce churn while retaining some memory for later work. OpenGL operations stay on the graphics thread.

## Related pages

[Rendering System](Rendering-System) · [Engine Architecture](Engine-Architecture) · [Performance and Optimization](Performance-and-Optimization)

## Sources

[src/WorldStreaming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldStreaming.cpp) · [src/ChunkStreaming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/ChunkStreaming.cpp) · [src/World.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/World.cpp)
