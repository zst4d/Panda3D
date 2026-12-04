# Contributor and Coding-Agent Instructions

Before making changes, read:

1. README.md
2. docs/PROJECT_MEMORY.md
3. docs/DESIGN.md
4. docs/DECISIONS.md
5. docs/ROADMAP.md
6. docs/RESEARCH.md when working on Minecraft integration or OpenGL behavior

## Non-negotiable project boundaries

- Panda3D is a custom renderer built from scratch. Do not add the upstream Panda3D engine as a dependency.
- Target Minecraft Java 1.21.1 on Fabric unless the project owner changes the target.
- Implement Panda3D in Java 21 initially. Do not add a project-owned JNI bridge or C/C++/Rust renderer core without explicit owner approval and measured justification.
- Use the pinned build toolchain: Temurin JDK 21, Fabric Loom 1.17.21 with net.fabricmc.fabric-loom-remap, Gradle Wrapper 9.9.3, Fabric Loader 0.20.1, Fabric API 0.116.18+1.21.1, and Yarn 1.21.1+build.3. Do not float or auto-update these pins.
- Keep one Gradle project with Groovy DSL initially. Reuse Minecraft/Fabric LWJGL/GLFW/OpenGL/JOML/logging/Mixin libraries; do not duplicate native or runtime dependencies. Keep any testing libraries test-only.
- Reuse Minecraft's bundled LWJGL/GLFW/OpenGL/JOML and Fabric/Mixin dependencies. Keep production dependencies minimal and pinned; keep test-only libraries out of the distributable JAR.
- Pin Fabric API `0.116.18+1.21.1` for development and compatibility testing. Do not float or auto-update it; later upgrades require explicit review and a compatibility test pass.
- Replace rendering and presentation, not gameplay or simulation.
- Full replacement is the long-term end state; implement small pieces one at a time.
- GLFW is the chosen windowing backend.
- The selected rendering direction is hybrid Clustered Forward+.
- Use a lightweight Ordered Pass Executor (OPE), not a render graph: fixed deterministic core order, predefined third-party extension points, and no arbitrary core-pass reordering.
- Fabric Renderer API v1 is mandatory. Panda3D is the active Renderer provider; set fabric-renderer-api-v1:contains_renderer in fabric.mod.json so default Indigo is disabled.
- Preserve supported Fabric WorldRenderEvents, HudRenderCallback, and ScreenEvents semantics. Use thin adapters for tested legacy Minecraft rendering APIs.
- Raw OpenGL is only supported at documented OPE extension points, followed by Panda3D GL-state cache invalidation. Private renderer Mixins and competing renderer replacements are not generally supported.
- GUI drawing uses a dedicated 2D pipeline sharing GPU resource infrastructure.
- AZDO is a design goal, not evidence that a particular extension is faster on all drivers.

## Version discipline

- Use Yarn 1.21.1 mappings and Minecraft 1.21.1 runtime classes.
- Verify Mixin targets and descriptors against the exact target jar/mappings.
- Do not use later-version abstractions such as the modern GpuDevice/CommandEncoder/RenderPass stack as if they existed in 1.21.1.
- Do not infer extension support from the requested context version, GPU brand, or marketing name.

## OpenGL rules

- Discover the actual version, extension set, entry points, and relevant limits at runtime.
- Keep optional extension paths behind explicit capabilities.
- Preserve a correct fallback for every optional feature.
- Treat persistent mapped buffers as a synchronization problem that needs fences and explicit region ownership.
- Bindless textures are optional and must not be part of the mandatory baseline.
- Avoid GL calls from worker threads unless a separately designed context-sharing model explicitly permits them.
- Do not use glFinish or blocking readbacks as normal frame synchronization.

## Implementation quality

- Keep changes small and independently testable.
- Prefer a small number of clear modules over broad frameworks or abstraction layers without a concrete benefit.
- Do not add render-graph compilation, automatic pass reordering, or inferred resource dependencies; OPE synchronization is explicit.
- Preserve Minecraft's render-data semantics, including vertex formats, render-layer state, translucency, lightmap values, GUI clipping, and resource reload behavior.
- Keep Fabric Renderer API v1 independent of Panda3D's private GPU layouts; adapt API mesh/material/model semantics into internal types without leaking the vertex format.
- Preserve Minecraft's font-provider and text-layout semantics. Panda3D owns glyph-atlas GPU storage/uploads and final glyph drawing; verify the 1.21.1 FontStorage/GlyphAtlasTexture/RenderableGlyph path before targeting Mixins.
- Keep the vanilla path available while early integration is unstable.
- Add diagnostics for capability detection and GL errors.
- Measure CPU submission, GPU time, p50/p95/p99/max frame times, allocations, upload volume, and synchronization stalls. Do not report FPS alone.
- Test at least the minimum supported GL path and a newer capability path when both exist.

## Documentation maintenance

When a decision changes:
- Update docs/DECISIONS.md and record the reason/evidence.
- Update docs/DESIGN.md if architecture changes.
- Update docs/PROJECT_MEMORY.md so future sessions do not resurrect obsolete assumptions.
- Update docs/ROADMAP.md when phase status or exit criteria change.
- Add source links and version labels to new research claims in docs/RESEARCH.md.

Never mark a planned subsystem as implemented unless code and tests demonstrate it.
undefined
- Panda3D owns chunk mesh building: audit and replace the 1.21.1 SectionRenderDispatcher/meshing-worker pipeline; produce compact mesh data for GPU vertex arenas, keep worker threads CPU-only, reject stale tasks, fence-protect arena reuse, and preserve a correct GL 4.2 non-MDI fallback.

- Dynamic lighting policy (D-026): implement Panda3D's own lightweight Dynamic Light API as the primary interface. Target dedicated adapters for LambDynamicLights and RyoamicLights only; do not add blanket legacy-mod compatibility. Keep adapters isolated and translate external sources into Panda3D-owned light data. Preserve vanilla lightmap semantics; dynamic lights must not trigger chunk remeshing or vanilla light propagation.

- O-011 compatibility tests: use the six-category matrix in docs/ROADMAP.md. Pin exact mod/config versions; report pass/fail/partial/unsupported, not blanket compatibility. Run GL 4.2 and 4.3+ paths separately. Keep LambDynamicLights and RyoamicLights in separate profiles. Adapters feed common CPU-side light data, never SSBO internals. Do not assume reverse-Z is implemented.

- Resource ownership (D-027): use the four explicit scopes Context, Renderer, World, and Reload. Every resource has one authoritative owner and one cleanup path. GL work stays on the context-owning render thread; workers are CPU-only. Never destroy Minecraft's GLFW window or terminate GLFW.

- Transactional reloads (D-028): never mutate live resources incrementally. Build and validate a complete candidate generation separately; atomically publish at a safe frame boundary. On failure, discard the candidate, retain the old generation, and report the error. Retire old resources only after their final GPU use completes.

- GPU lifetime (D-029): use the fence-guarded deferred GPU resource retirement queue. Never destroy/reuse a retired allocation until a fence covering its final GPU use signals. Do not block normal rendering while polling. Batch retirements behind shared submission/frame fences where practical; avoid one fence per resource.

- Meshing job lifecycle (D-030): tag every job/result with its world-generation ID. World unload/switch advances or invalidates the generation; queued old-generation jobs are cancelled, running jobs cooperatively check cancellation, and stale results are rejected before upload/publication. Workers are CPU-only and must never issue GL calls or upload directly.

- Meshing scheduler (D-031): use a bounded pool of long-lived workers; never spawn a thread per section/job. Bound queued work and apply backpressure/coalescing. Prioritize visible and camera-near work, preserve urgent visible-section rebuilds, discard stale generations/revisions, and use priority aging/fairness so distant work cannot starve indefinitely. Worker count must be configurable and conservative by default; benchmark CPU contention and frame-time impact.

- Chunk uploads (D-032): completed CPU meshes enter a bounded upload queue; revalidate world-generation and section-revision tags on the render thread; batch compatible uploads within configurable per-frame byte/time budgets. Workers never call GL. Bound queue memory, apply backpressure/coalescing and priority fairness, preserve a correct GL 4.2 upload path, and fence-protect GPU arena reuse under D-029. Do not confuse upload submission/completion with completion of GPU reads.

- GPU vertex arenas (D-033): suballocate large Panda3D-owned backing buffers into independently tracked section ranges; do not create one GL buffer per section. Rebuild into a replacement range and publish only after valid upload; retire the old range through D-029 fences before reuse. Growth must preserve live allocations. Track alignment, fragmentation, capacity, and memory budgets; benchmark allocator strategies. Keep GL 4.2-compatible storage and capability-gate newer paths.

- Chunk vertex format (D-034): use Panda3D's fixed 20-byte format: exactly five 32-bit unsigned words per vertex. Keep CPU packing, upload stride/offsets, GL attribute declarations, and shader decoding in lockstep. Document bit allocations, precision/ranges, normalization/integer attribute semantics, and a format version before implementation. Preserve model/lighting/tint/normal/material semantics; add packing/unpacking tests and GL 4.2 validation. Do not change the stride or bit assignments casually.

- Material system (D-035): use compact uint16 material IDs indexing a Panda3D-owned GPU material table. Pack IDs into the existing 20-byte vertex words where needed; do not add a sixth word or silently increase stride. SSBO is the GL 4.3+ path only. GL 4.2 must use a validated fallback such as a texture buffer object; never issue SSBO operations on 4.2. Define table schema, ID allocation/reuse, bounds checks, update synchronization, and lifetime rules. Keep material identity separate from render-state compatibility/batching where appropriate.
