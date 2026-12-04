# Panda3D — Decision Log

This file is the authoritative summary of confirmed project choices and decisions still awaiting evidence or owner approval. Update it when a decision changes; do not silently rewrite history.

## Confirmed decisions

| ID | Decision | Status | Notes |
|---|---|---|---|
| D-001 | Target Minecraft Java 1.21.1 on Fabric | Accepted | Keep mappings and mixin targets version-specific |
| D-002 | Panda3D is a custom renderer built from scratch | Accepted | The upstream Panda3D engine is not the renderer dependency |
| D-003 | Replace the client rendering and presentation path, not gameplay | Accepted | Long-term scope includes window/context integration, world rendering, HUD, screens and GUI drawing |
| D-004 | Use GLFW for windowing | Accepted | Integrate with Minecraft's existing GLFW/LWJGL environment; avoid a duplicate visible window/context |
| D-005 | Use a hybrid Forward+ rendering pipeline | Accepted | Clustered Forward+ selected in D-011 |
| D-006 | Use a dedicated 2D GUI pipeline | Accepted | Shares GPU resource infrastructure with the 3D renderer |
| D-007 | AZDO-style low-overhead OpenGL is a core design goal | Accepted | Techniques must be capability-gated and benchmarked |
| D-008 | Implement in small, incremental stages | Accepted | Establish working checkpoints and validate each replacement surface |
| D-009 | OpenGL 4.2 Core is the hard minimum; prefer 4.5, then 4.3 | Accepted | Request 4.5 → 4.3 → 4.2 Core; 4.2 needs fallbacks for compute/SSBO/MDI |
| D-010 | Support Windows and Linux; exclude macOS | Accepted | macOS's OpenGL ceiling is 4.1, below the required floor |
| D-011 | Use clustered Forward+ | Accepted | GPU-driven cluster/light-list work targets lower CPU overhead; it does not eliminate CPU work |
| D-012 | Preserve Minecraft's Window lifecycle and hook GLFW context creation | Accepted | Mixin the existing glfwCreateWindow call site; do not create a second window |
| D-013 | Use high-level world/GUI interception with a thin legacy compatibility shim | Accepted | Fast paths at LevelRenderer and Yarn 1.21.1 DrawContext; adapt BufferBuilder/RenderSystem where feasible |
| D-014 | Use an Ordered Pass Executor (OPE), not a render graph | Accepted | Fixed deterministic core order, predefined mod extension points, no arbitrary reordering; OPE owns Panda3D's frame through presentation |
| D-015 | Fabric Renderer API v1 is mandatory | Accepted | Panda3D is the active Renderer provider; declare fabric-renderer-api-v1:contains_renderer to disable default Indigo; only one provider may be active |
| D-016 | Adopt a tiered Fabric/legacy/raw-GL compatibility contract | Accepted | Preserve documented Fabric event semantics; adapt common legacy submission; allow direct GL only at documented OPE hooks; private internals and competing renderers are unsupported/best-effort |
| D-017 | Pin Fabric API 0.116.18+1.21.1 as the development baseline | Accepted | Latest stable release published for Minecraft 1.21.1 as of 2026-12-04; no automatic updates, only deliberate reviewed upgrades |
| D-018 | Keep Minecraft text semantics; replace glyph GPU storage and drawing | Accepted | Retain FontManager/TextRenderer/TextHandler/font-provider behavior; Panda3D owns glyph atlas GPU storage/uploads and routes glyph geometry through its 2D pipeline |
| D-019 | Implement Panda3D entirely in Java 21 initially | Accepted | No project-owned JNI bridge or C/C++/Rust renderer core; use Minecraft's existing JVM and bundled LWJGL bindings; revisit native code only with measured evidence |
| D-020 | Pin JDK 21, Fabric Loom 1.17.21, and Gradle 9.9.3 | Accepted | Loom 1.17 line is Java-21-built; use the remapping plugin ID and verify the Loom/Gradle pair in first CI build |
| D-021 | Pin Fabric Loader 0.20.1 for development/testing | Accepted | Development baseline only; minimum loader version advertised to players is a separate tested compatibility decision |
| D-022 | Use one Gradle project and Groovy DSL initially | Accepted | Keep versions in gradle.properties/build.gradle; no version catalog, buildSrc, composite build, or multi-project setup until justified |
| D-023 | Keep production dependencies minimal and reuse Minecraft/Fabric libraries | Accepted | No duplicate LWJGL/GLFW/JOML/Mixin/native dependencies; no extra runtime framework; test libraries are test-only and added when needed |
| D-024 | Use a verified binary Gradle Wrapper and minimal CI artifacts | Accepted | Commit wrapper, use Gradle 9.9.3-bin with distribution SHA-256, Temurin 21 in CI, and publish only the remapped mod JAR |

## Remaining open decisions

| ID | Question | Options / evidence needed | Current guidance |
|---|---|---|---|
| O-009 | Chunk geometry ownership | Keep Minecraft's CPU mesh generation and replace upload/draw first, or replace more of chunk build submission | Preserve vanilla mesh semantics initially; measure rebuild and upload costs before redesigning them |
| O-010 | Vanilla lighting and modded dynamic lights | Preserve lightmap-only path, optional dynamic lights, or a broader lighting extension interface | Preserve 1.21.1's sky/block lightmap exactly; clustered lists serve actual dynamic lights, not as a substitute for the lightmap |
| O-011 | Compatibility test pack and exact API/event audit | Verify the pinned Renderer API v1 initialization, Indigo exclusion, event contexts, and representative mods | Build reproducible tests for API models, callbacks, legacy submission, and the approved direct-GL boundary |

## Resolved question history

- **O-008 — Render graph and pass scheduler:** Resolved as **D-014**. Panda3D uses a fixed, deterministic Ordered Pass Executor for the complete renderer frame. Third-party passes are allowed only at predefined extension points; core passes cannot be reordered or replaced. Resource lifetime remains with resource-management systems, and synchronization stays explicit rather than inferred by a render graph.
- **O-005 — Fabric renderer compatibility contract:** Resolved as **D-015 and D-016**. Fabric Renderer API v1 is mandatory and Panda3D is the sole active provider. Documented Fabric event semantics are preserved; common legacy APIs receive targeted adapters; raw OpenGL is supported only at documented OPE extension points. Exact API/event verification and the compatibility test pack remain tracked in O-011.
- **O-006 — GUI text path:** Resolved as **D-018**. Keep Minecraft font providers, text measurement/layout, ordered-text/style behavior, glyph metrics and rasterizer semantics; Panda3D replaces GPU atlas ownership/uploads and glyph drawing. Audit the exact FontStorage/GlyphAtlasTexture/RenderableGlyph upload path before selecting Mixin targets.
- **O-007 — Language and build/dependency policy:** Resolved as **D-019 through D-024**. Java 21 only; Fabric Loom 1.17.21 with Gradle 9.9.3 and JDK 21; Fabric Loader 0.20.1 development baseline; one Groovy Gradle project; minimal runtime dependencies reusing Minecraft/Fabric's bundled libraries; verified binary Wrapper and small CI artifacts. The exact Loom/Gradle pair must pass the first clean CI build before the build foundation is considered operational.


- **O-009 — Chunk geometry ownership:** Resolved as **D-025**. Panda3D owns the SectionRenderDispatcher/meshing-worker pipeline and feeds compact mesh data into its GPU vertex arenas; see the implementation audit requirements in DESIGN and ROADMAP.

## Decision rules

1. Confirmed choices should not be changed by an implementation agent without explicit project-owner approval.
2. An open question may be resolved by research or a measured prototype, but the evidence and trade-off must be written here.
3. A feature being available in OpenGL does not make it a requirement. Optional features need fallbacks unless a minimum-version decision explicitly excludes them.
4. Do not use performance claims from vendor presentations as a substitute for Panda3D benchmarks.
5. Any version-specific API claim must be checked against Minecraft 1.21.1 mappings and the actual runtime libraries.
6. Keep the renderer/gameplay boundary intact. A proposed change that replaces simulation or game rules is out of scope.


## D-025 — Panda3D owns chunk mesh building and submission (accepted)

Panda3D will replace the chunk-building pipeline, not merely intercept vanilla mesh uploads. Implement a custom SectionRenderDispatcher/meshing-worker path that produces Panda3D-owned compact mesh data and feeds it into compact GPU vertex arenas for batched submission, using multi-draw indirect when available.

Minecraft remains the source of truth for chunk/world state, block states, baked models, and resource-pack semantics. Panda3D owns meshing task scheduling/execution, its CPU mesh representation, GPU upload, arena lifetime, and chunk draw submission. Worker threads are CPU-only; GL work stays on the context-owning render thread. Stale build results must be rejected, and arena reuse must be fence-safe. The 4.2 fallback must remain correct without MDI.

Reason: keeping vanilla chunk meshing would preserve an important legacy pipeline and constrain the renderer's data layout, batching, and upload strategy. Owning the pipeline allows compact mesh output to flow directly into Panda3D's arenas and OPE submission path. This is a high-impact replacement and must be implemented incrementally with correctness parity, lifecycle auditing, and a vanilla diagnostic fallback.


## D-026 — Native Dynamic Light API with targeted adapters (accepted)

Panda3D will provide its own lightweight Dynamic Light API as the primary interface for dynamic illumination. Dedicated compatibility adapters will be provided for LambDynamicLights and RyoamicLights. Panda3D will not attempt blanket compatibility with every legacy dynamic-light mod; additional adapters require explicit evaluation and approval.

The native API owns light registration/update/removal semantics and feeds Panda3D's Clustered Forward+ pipeline. Adapters translate supported external light sources into Panda3D-owned light data. They must not expose or control internal cluster buffers or GPU layouts. Vanilla lightmap/block/sky semantics remain authoritative; dynamic lights are additive and do not cause chunk remeshing or vanilla light propagation. Dynamic shadows remain separate and optional.

Reason: a small renderer-owned API keeps the core independent of third-party implementation details while targeted adapters cover selected existing ecosystems without an unbounded compatibility burden.


## O-011 — Initial compatibility test matrix (accepted)

Adopt the six-category compatibility test pack documented in the O-011 section of the roadmap: Fabric Renderer API v1/custom models (Continuity plus Camouflage or FramedBlocks; Better Grassify as an alternative), world-render events (MiniHUD; WorldEdit CUI additional), entity/block-entity rendering (EMF + ETF and a storage mod), GUI/custom fonts (REI and a separately evaluated font/UI test), dynamic-light adapters (LambDynamicLights and RyoamicLights in separate profiles), and best-effort legacy GL (Xaero's Minimap or VoxelMap plus Litematica).

Tests must record exact versions/configurations, distinguish pass/fail/partial/unsupported, and exercise both GL 4.2 fallback and GL 4.3+ paths. Compatibility is scoped to tested versions, not implied for all releases. Dynamic-light adapters feed common CPU-side light data; SSBOs remain an internal 4.3+ upload path. The active depth convention is tested; reverse-Z is not presumed to be selected.


## D-027 — Four-scope resource ownership (accepted)

Panda3D will organize resource lifetimes into four explicit scopes: Context, Renderer, World, and Reload. Context scope owns context-bound capabilities/state; Renderer scope owns shared renderer infrastructure; World scope owns world-specific CPU/GPU data; Reload scope stages replacement resources and publishes them atomically.

Every resource has one authoritative owner and one cleanup path. A resource manager tracks scope, dependencies, and cleanup order without becoming a monolithic subsystem owner. GL creation, mutation, and destruction stay on the context-owning render thread; worker threads remain CPU-only. Panda3D never owns or destroys Minecraft's GLFW window and never terminates GLFW. Shutdown must quiesce workers and release context-dependent resources before Minecraft destroys the context. Failed initialization/reload must unwind safely without exposing partially built resources.

Reason: explicit lifetimes prevent world transitions, resource reloads, and shutdown from accidentally invalidating shared resources or reusing GPU memory still in flight.


## D-028 — Transactional resource reloads (accepted)

Resource reloads are all-or-nothing. Panda3D builds and validates a complete candidate generation in isolation without mutating the currently published generation. On success, the candidate is atomically published at a safe render-thread frame boundary, so OPE uses one coherent generation for a whole frame. The previous generation is retained until all GPU work that could reference it has completed, then destroyed through its owning scope.

On any candidate build or validation failure, discard the candidate safely, keep the old working generation active, and report a useful diagnostic. A failed reload must not disable Panda3D or force a vanilla renderer fallback while the old generation remains valid. Required-resource failures abort the transaction; optional-resource fallbacks must be explicit.

Reason: incremental mutation can leave the renderer with mixed-generation resources or destroy assets still in use by the GPU. Transactional publication preserves a known-good renderer state.


## D-029 — Fence-guarded deferred GPU resource retirement (accepted)

Panda3D will use a deferred GPU resource retirement queue for GPU allocations whose final use may still be in flight. Retirement prevents new references/submissions but does not immediately destroy or recycle the allocation. The queue associates retirement with a fence placed after the allocation's final GPU use, polls completion without blocking normal rendering, and destroys or recycles the resource on the render thread only after the fence signals.

Batch multiple retirements behind shared submission/frame fences where practical; do not create one fence per resource by default. A timeout is simply not-ready. Failed fence creation or wait status must be reported and must never be treated as permission to free the resource. Shutdown quiesces workers and submissions, completes/drains pending GPU work while the context is valid, then releases queued resources. Context loss requires a separate teardown path and must not issue GL calls against an invalid context.

Reason: CPU-side lifetime does not imply GPU completion. Fence-guarded retirement prevents use-after-free and unsafe arena reuse without introducing avoidable stalls into normal frames.


## D-030 — Generation-tagged meshing jobs with cooperative cancellation (accepted)

All chunk meshing jobs and results carry a world-generation ID and a section/rebuild revision. World unload/replacement invalidates the prior generation. Queued obsolete jobs are cancelled where possible; running workers cooperatively check cancellation at safe boundaries. Completed results are validated before upload-queue insertion and again on the render thread immediately before GPU upload/publication. Stale results are discarded and their CPU-side data released; they must never allocate or modify GPU resources.

Workers are CPU-only. They do not issue GL calls or upload directly. Cancellation is best-effort; generation/revision validation is the correctness guarantee. Generation identifiers must not be reused in a way that could make stale work appear current. Shutdown stops scheduling, invalidates outstanding work, cancels queued jobs, quiesces running workers, and drains render-thread cleanup before context teardown.

Reason: world transitions and rapid section rebuilds can leave obsolete jobs in flight. Generation tagging and stale-result rejection prevent old meshes from appearing in a new world or overwriting newer section results, while cooperative cancellation avoids wasting CPU without unsafe forced interruption.


## D-031 — Bounded priority meshing worker pool (accepted)

Use a bounded pool of long-lived CPU-only workers for chunk meshing. Do not create threads per section or per job. Schedule jobs through a bounded queue with explicit backpressure and priority ordering. Prioritize visible sections near the camera and urgent visible-section rebuilds, then nearby likely-visible work, then less relevant distant work. Apply priority aging or equivalent fairness so low-priority work cannot starve indefinitely.

Coalesce superseded queued jobs for the same section where possible; invalidate/remove stale world generations and section revisions under D-030. When the queue is full, preserve high-value work and explicitly defer/reject/replace lower-priority jobs without permanently losing required visible rebuilds. Worker count is configurable and bounded, with a conservative default that accounts for render-thread and general game CPU load. Workers remain CPU-only; GPU uploads stay on the render thread.

Reason: unbounded thread creation and queues create CPU contention, memory growth, and unpredictable frame times. A bounded, relevance-aware scheduler provides predictable resource use while keeping visible geometry responsive and distant work fair.


## D-032 — Batched asynchronous chunk upload pipeline (accepted)

Separate CPU meshing from GPU upload. Completed mesh results enter a bounded, priority-aware upload queue; meshing workers remain CPU-only and never issue GL calls, allocate GPU arena ranges, or mutate renderer-owned GPU resources. The context-owning render thread revalidates each result's world-generation ID and section/rebuild revision immediately before upload, then drains eligible work in batches.

Batching groups compatible uploads to reduce API/driver submission overhead. Per-frame draining is limited by configurable byte and/or time budgets so upload bursts cannot monopolize rendering. Queue item count and retained CPU bytes are bounded. Apply backpressure, coalesce superseded pending uploads per section where possible, prioritize urgent visible work, and use fairness/aging for lower-priority work. Stale or rejected results release CPU storage without creating GPU allocations. Do not publish a section as drawable until its upload and allocation metadata are valid.

Preserve render-layer/material and vertex-format boundaries and keep independently rebuildable section allocations. Provide a correct OpenGL 4.2 upload fallback; persistent-mapped staging/ring-buffer paths are optional capability-gated optimizations with explicit range ownership and synchronization. Upload submission is not GPU completion. D-029 fences continue to protect destination arena ranges and retired resources until their final GPU reads complete. Normal rendering must not use glFinish or blocking waits to force completion.

Reason: a separate bounded upload stage smooths meshing bursts, reduces per-mesh submission overhead, and protects frame time and memory while preserving strict GL-thread ownership and GPU lifetime safety. Batch sizes, budgets, and staging strategies remain benchmark-driven rather than assumed constants.


## D-033 — Suballocated GPU vertex arenas (accepted)

Store chunk geometry in large Panda3D-owned GPU backing buffers and suballocate independently managed ranges to sections/mesh partitions. A section owns allocation handles and metadata, not a dedicated GL buffer. Record arena identity, offset, size/capacity, alignment, and relevant world-generation/section-revision ownership. Keep allocation and lifetime metadata explicit.

For rebuilds, reserve and upload replacement ranges through D-032 without overwriting the currently published geometry. Publish the replacement allocation set atomically on the render thread only after all required uploads and metadata are valid. If a partial upload fails, retain the previous drawable allocation and safely discard/retire the candidate ranges. Retire replaced ranges through D-029; do not return them to the free allocator until fences covering their final GPU use signal.

The allocator must handle variable sizes, alignment, fragmentation, free-range coalescing, and bounded memory. Start with the simplest benchmarkable free-range allocator; do not select a buddy/slab/hybrid scheme without measured justification. Avoid moving live allocations for compaction unless a separately designed fence-safe relocation path is justified. Arena growth must preserve existing live allocations, for example by adding a new backing arena/capacity generation and routing new allocations there. Define explicit memory-budget exhaustion behavior; never overwrite live/in-flight ranges to make room.

All GL allocation/upload/destruction stays on the context-owning render thread. Provide a correct GL 4.2 path; persistent mapping is optional and capability-gated. Arena storage is independent of MDI availability: use MDI on capable contexts and a correct non-MDI 4.2 submission fallback.

Reason: suballocation reduces per-section GL object overhead and supports efficient batched upload/submission while preserving independent section rebuilds and safe GPU lifetimes. Allocator complexity and growth policy remain benchmark-driven.


## D-034 — Panda3D packed 20-byte chunk vertex format (accepted)

Panda3D will use an explicitly packed chunk vertex format with an exact stride of **20 bytes per vertex: five 32-bit unsigned words (5 × uint32)**. This is the canonical GPU-facing representation across CPU mesh output, upload batching, suballocated vertex arenas, GL vertex input, and shader decoding. Do not use a larger vanilla vertex structure as the renderer's GPU storage format by default.

The five words form a documented, versioned bitfield schema. Before implementation, specify each field's bit range, signedness, quantization, precision/error bounds, valid ranges, reserved bits, byte order, GL attribute interpretation, and shader unpacking. Preserve required Minecraft/Fabric semantics for position, UV, block/sky light, color/tint, normals, and material/render distinctions. Do not silently omit semantics or change bit assignments. If the full required data cannot fit at acceptable precision in 160 bits, stop and bring measured evidence back for an explicit format decision rather than quietly expanding or corrupting the layout.

Use explicit CPU pack/unpack routines and matching GL attribute declarations and GLSL decode logic; avoid implicit struct-layout assumptions. Add boundary/round-trip and GPU interpretation tests, including GL 4.2. Benchmark decode cost and memory/bandwidth behavior. The 20-byte stride is accepted; exact field bit allocation remains a required specification task before implementation.

Reason: a fixed compact format reduces vertex bandwidth and arena footprint while giving Panda3D consistent ownership of the CPU-to-GPU mesh contract. Explicit versioning and tests prevent packing, VAO, and shader layouts from diverging.


## D-035 — GPU-side material table with uint16 IDs (accepted)

Panda3D will maintain a GPU-side material table addressed by compact **uint16 material IDs**. Material properties are stored once in the table rather than repeated in each vertex. IDs are packed into the existing D-034 20-byte/five-uint32 vertex schema when per-vertex material references are required; do not add another vertex word or increase the 20-byte stride. A mesh/partition-level ID is acceptable where the material is uniform and this does not compromise batching or semantics. Exact bit placement is coordinated with the pending D-034 field schema.

The primary storage path is an SSBO on OpenGL 4.3+. Because core OpenGL 4.2 has no SSBO support, the required 4.2 path uses a separately validated compatible representation, with a texture buffer object as the preferred fallback. Both paths implement the same logical record schema and material-ID behavior. Never assume SSBO availability on the 4.2 baseline.

Specify the table record schema, reserved/sentinel IDs, capacity, allocation/exhaustion behavior, bounds checks, update synchronization, and safe reuse. Do not reuse an ID while any queued mesh, published geometry, in-flight draw, or deferred resource can still refer to its previous record. Tie table generations and replacement to transactional reload and fence-guarded retirement (D-028/D-029); publish coherent updates at a frame boundary. Separate table-driven material parameters from pipeline state that requires distinct draw compatibility, and preserve ordering constraints such as translucency.

Reason: a shared GPU table reduces per-vertex material data and supports compact geometry and efficient batching while retaining a correct GL 4.2 baseline. The SSBO is a capability-tier optimization, not a minimum-version requirement.
