# Panda3D

**Panda3D is a from-scratch Minecraft client renderer and presentation-stack replacement.** The name refers to this project; it does not mean that the upstream Panda3D game engine is used as a dependency.

The target is **Minecraft Java 1.21.1 on Fabric**. Panda3D is intended to replace the client-side rendering and presentation path incrementally, from GLFW window/context integration through 3D world rendering and the 2D GUI/HUD.

Panda3D is **not** a replacement for Minecraft's gameplay engine. Minecraft continues to own world simulation, blocks, entities, inventories, networking, game rules, resource definitions, and other gameplay systems. Panda3D owns how client content is drawn and presented.

## Initial design direction

| Area | Direction |
|---|---|
| Minecraft target | 1.21.1 |
| Mod platform | Fabric |
| Implementation language | Java 21; no custom JNI/native renderer core |
| Build toolchain | Temurin 21 · Loom 1.17.21 · Gradle 9.9.3 · Groovy DSL |
| Fabric Loader | 0.20.1 development baseline |
| Fabric API | `0.116.18+1.21.1` (pinned stable baseline) |
| Windowing | GLFW; preserve Minecraft's existing Window lifecycle |
| Graphics API | OpenGL 4.2 Core minimum; prefer 4.5, then 4.3 |
| Supported OS | Windows and Linux |
| Rendering model | Hybrid Clustered Forward+ |
| Frame scheduler | Ordered Pass Executor (OPE), fixed core order |
| GUI | Dedicated 2D pipeline; Minecraft text layout with Panda3D-owned glyph GPU atlases/drawing |
| Fabric model compatibility | Fabric Renderer API v1 is mandatory; Panda3D is the active provider |
| Compatibility | Fabric event semantics, thin legacy adapters, controlled direct-GL hooks |
| Performance goal | AZDO-inspired low CPU/driver overhead, measured rather than assumed |

The selected Fabric API baseline is the latest stable release published for Minecraft 1.21.1 as of **December 4, 2026**. It is pinned deliberately; Panda3D will not automatically track new Fabric API releases. Dependency upgrades require an explicit review and compatibility test pass.
## Project status

**Phase 0 — Brainstorming and research.** No renderer implementation has been started in this repository yet. Phase 0 is where the scope, compatibility boundaries, capability tiers, and first implementation milestones are documented before code begins.

## Documentation

- [Project design and architecture](docs/DESIGN.md)
- [Decision log and unresolved choices](docs/DECISIONS.md)
- [Roadmap](docs/ROADMAP.md)
- [Minecraft 1.21.1 source audit and technical research](docs/RESEARCH.md)
- [Project memory for future sessions and coding agents](docs/PROJECT_MEMORY.md)
- [Instructions for contributors and coding agents](AGENTS.md)

## Guiding principles

1. Replace rendering and presentation systems, not Minecraft gameplay.
2. Work in small, verifiable stages. Keep a working fallback during early integration.
3. Design for low submission overhead, but benchmark every optimization on real scenes and drivers.
4. Treat OpenGL features as capabilities discovered at runtime, not as universal hardware guarantees.
5. Keep the target pinned to Minecraft 1.21.1. Do not copy APIs from later Minecraft versions without an explicit porting decision.
6. Preserve Minecraft and Fabric-facing data contracts where practical so game logic and mod integrations do not needlessly break.

## License

MIT. See [LICENSE](LICENSE).

## Chunk geometry ownership

Panda3D takes ownership of the chunk-building pipeline, including a custom SectionRenderDispatcher/meshing-worker replacement. Worker threads produce Panda3D-owned compact mesh data; completed meshes are uploaded into compact GPU vertex arenas and submitted through batched multi-draw-indirect paths where capabilities permit. Minecraft remains authoritative for world/chunk state and block/model semantics.


## Dynamic lighting

Panda3D provides its own lightweight Dynamic Light API as the primary interface for dynamic illumination. Dedicated compatibility adapters are planned for LambDynamicLights and RyoamicLights. Other legacy dynamic-light systems are not supported by default; additional adapters require explicit evaluation. Vanilla sky/block lightmap semantics remain authoritative, and dynamic lights are evaluated separately through Clustered Forward+ without triggering chunk remeshing or vanilla light propagation.


## Compatibility validation

The initial compatibility matrix covers Fabric Renderer API v1/custom models, world-render events, entity and block-entity rendering, GUI/custom fonts, the LambDynamicLights and RyoamicLights adapters, and best-effort legacy OpenGL integrations. See [O-011 in the roadmap](docs/ROADMAP.md) for the test matrix and execution policy.


## Resource ownership and lifecycle

Panda3D uses four explicit resource scopes: Context, Renderer, World, and Reload. Each resource has one authoritative owner and one cleanup path. See D-027 in docs/DECISIONS.md and the lifecycle audit in docs/DESIGN.md.


## Transactional resource reloads

Resource reloads are transactional: build and validate a complete replacement generation in isolation, publish it atomically at a safe frame boundary, and retain the old generation until its last GPU use completes. On failure, discard the candidate, keep the old generation active, and report the error. See D-028.


## Deferred GPU resource retirement

Panda3D uses a fence-guarded deferred GPU resource retirement queue. Retired resources are no longer assigned new work, but are destroyed or recycled only after a GPU fence covering their final use signals. Normal rendering must not block waiting for retirement. See D-029.


## Generation-tagged meshing jobs

Chunk meshing jobs carry a world-generation ID, use cooperative cancellation, and have stale results rejected before upload or publication. Workers perform CPU-only work; GPU uploads remain on the context-owning render thread. See D-030.


## Bounded priority meshing scheduler

Chunk meshing runs on a bounded pool of long-lived workers with priority scheduling, queue backpressure, stale-job invalidation, and starvation protection. No thread is created per section. See D-031.


## Batched asynchronous chunk uploads

Completed CPU meshes enter a bounded, priority-aware upload queue. The render thread validates each result again and drains uploads in batches under a configurable per-frame byte/time budget, grouping compatible work to reduce submission overhead without monopolizing a frame. Workers never call OpenGL. Queue memory is bounded with backpressure, stale-result rejection, and per-section coalescing. Upload completion is distinct from GPU completion: arena ranges remain protected by D-029 fences until their final GPU use has completed. OpenGL 4.2 has a correct fallback; persistent mapping and newer upload paths are capability-gated. See D-032.


## Suballocated GPU vertex arenas

Chunk geometry lives in large Panda3D-owned GPU backing buffers divided into independently managed allocation ranges. Sections own ranges, not whole GL buffers. Rebuilds publish replacement ranges without overwriting geometry that may still be in flight; old ranges return to the allocator only after D-029 retirement fences signal. Arena growth must preserve existing live allocations, and allocator behavior must account for fragmentation, alignment, and bounded memory. See D-033.


## Packed chunk vertex format

Chunk geometry uses a Panda3D-owned, explicitly packed **20-byte vertex** consisting of five 32-bit unsigned words. The layout is shared by CPU mesh output, batched uploads, GPU arenas, and shader decoding. Exact bit allocations, precision/ranges, attribute declarations, and shader unpacking are specified and tested before implementation; do not silently change the layout. Preserve Minecraft/Fabric model semantics, including position, UVs, light, tint/color, normals, and material/render distinctions. See D-034.


## GPU material table

Panda3D uses a GPU-side material table addressed by compact **uint16 material IDs**. Material properties are stored once in the table rather than redundantly per vertex; IDs are packed into the existing 20-byte vertex representation where per-vertex material selection is required. OpenGL 4.3+ uses an SSBO; the OpenGL 4.2 baseline uses a capability-compatible texture-buffer-backed table (or another explicitly validated 4.2 path), never an assumed SSBO. See D-035.
