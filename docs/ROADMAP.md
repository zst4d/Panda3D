# Panda3D — Roadmap

**Current phase: Phase 0 — Brainstorming and research.**  
This is a staged plan, not a promise that every item will be implemented exactly in this order. Dependencies and findings from each phase may adjust the sequence.

## Phase 0 — Brainstorming, research and scope freeze

**Goal:** Understand the Minecraft 1.21.1 rendering/presentation surface and agree on the architecture before writing renderer code.

- [x] Confirm Minecraft 1.21.1 + Fabric target.
- [x] Confirm the project is a from-scratch renderer, not a dependency on the upstream Panda3D engine.
- [x] Confirm this is a rendering/presentation replacement, not a gameplay replacement.
- [x] Choose GLFW.
- [x] Choose a hybrid Forward+ direction.
- [x] Choose a dedicated 2D GUI pipeline sharing GPU resource infrastructure.
- [x] Establish AZDO as a design goal.
- [x] Audit key 1.21.1 mapping/Javadoc surfaces.
- [x] Research OpenGL 4.2–4.6 capability boundaries and extension behavior.
- [x] Set OpenGL 4.2 Core as the hard minimum; prefer 4.5, then 4.3.
- [x] Select clustered Forward+.
- [x] Set Windows/Linux support; explicitly exclude macOS.
- [x] Keep Minecraft's Window lifecycle and Mixin the existing glfwCreateWindow call site for context negotiation.
- [x] Select LevelRenderer and Yarn 1.21.1 DrawContext as high-level interception surfaces, with BufferBuilder/RenderSystem compatibility shims.
- [x] Select an Ordered Pass Executor (OPE) instead of a render graph.
- [x] Define fixed core pass ordering and predefined third-party extension points; prohibit arbitrary core-pass reordering.
- [x] Make Fabric Renderer API v1 mandatory and designate Panda3D as the active renderer provider.
- [x] Pin Fabric API `0.116.18+1.21.1` as the development/test baseline; require explicit review and tests for upgrades.
- [x] Choose Java 21 for the entire initial implementation; prohibit a project-owned JNI/native renderer core without measured justification.
- [x] Pin JDK 21, Fabric Loom 1.17.21, Gradle Wrapper 9.9.3, and Fabric Loader 0.20.1 for development/testing.
- [x] Choose one Gradle project, Groovy DSL, and a small pinned dependency set that reuses Minecraft/Fabric libraries.
- [x] Choose binary-only Wrapper downloads with checksum verification and minimal CI artifacts.
- [ ] Validate the exact Loom 1.17.21 + Gradle 9.9.3 pair in the first clean CI build.
- [x] Define Fabric event, legacy API, and controlled direct-GL compatibility tiers.
- [x] Keep Minecraft's text/font semantics and replace Panda3D's glyph-atlas GPU storage and draw path.
- [ ] Audit the exact pinned Renderer API v1 surface, Indigo exclusion/initialization, event contexts, representative mod compatibility, and the 1.21.1 glyph upload seam.
- [ ] Sign off on the first implementation milestone.

**Exit criteria:** scope, baseline, initial integration strategy, and test hardware are clear enough to implement the bootstrap without guessing.

## Phase 1 — Fabric bootstrap and diagnostics

**Goal:** Establish a minimal, reliable mod shell without replacing visible rendering yet.

- Pin Minecraft 1.21.1, Fabric Loader 0.20.1, Fabric API `0.116.18+1.21.1`, Yarn `1.21.1+build.3`, JDK 21, Fabric Loom 1.17.21, and Gradle Wrapper 9.9.3.
- Create the minimal Java 21 mod entry point and client-only initialization.
- Validate Gradle 9.9.3 + Loom 1.17.21 on Temurin JDK 21 before adding renderer implementation.
- Add startup diagnostics for GL vendor, renderer, version, extensions, relevant limits, and current framebuffer size.
- Add safe failure handling when required capabilities are absent.
- Add CI for compile, remap, and basic tests.
- Add a clear opt-in/fallback switch for early development.
- Declare the fabric-renderer-api-v1:contains_renderer custom metadata marker and register Panda3D's Renderer provider at the correct initialization phase; verify Indigo is disabled and report competing renderer conflicts clearly.

**Exit criteria:** the mod loads on a clean Fabric 1.21.1 client and produces a useful capability report without changing vanilla output.

## Phase 2 — GLFW window and context integration

**Goal:** Make Panda3D the owner of the renderer-facing window/context lifecycle while preserving Minecraft's expected client behavior.

- Preserve Minecraft's existing Window lifecycle and GLFW callbacks.
- Mixin the existing glfwCreateWindow call site to request 4.5 Core, then 4.3 Core, then 4.2 Core.
- Establish a single GLFW window/context owner; do not create a second visible window.
- Bridge window events, resize, framebuffer-size, focus, close, monitor, fullscreen, and swap behavior.
- Verify HiDPI: screen coordinates and framebuffer pixel dimensions are handled separately.
- Verify VSync and frame pacing.
- Preserve Minecraft/Fabric input routing and lifecycle expectations.

**Exit criteria:** windowed/fullscreen transitions, focus, resize, close, and input remain correct with no duplicate window/context and no GL calls on the wrong thread.

## Phase 3 — OpenGL device and resource foundation

**Goal:** Build the smallest usable low-level renderer core.

- Runtime OpenGL version/extension/entry-point capability model.
- Debug callback and labelled diagnostics where available.
- GPU resource wrappers and deterministic close/disposal behavior.
- Shader compilation/linking and error reporting.
- Buffers, textures, samplers, vertex formats, framebuffers and render targets.
- Renderer-owned state cache with external-state invalidation.
- Render-thread command queue integration.
- Implement the small Ordered Pass Executor with a deterministic core pass list and conditional optional passes.
- Add pass-level CPU/GPU timing and explicit synchronization hooks; do not introduce graph compilation or inferred dependencies.
- Upload strategy with correct fallback for non-persistent mapping.

**Exit criteria:** create, use, resize, reload, and destroy basic GPU resources without leaks, stale handles, hidden synchronization, or state corruption.

## Phase 4 — First Panda3D frame

**Goal:** Draw a known test frame into Minecraft's existing game window through Panda3D.

- Replace the relevant clear/present path.
- Run the first test frame through OPE, including the presentation stage's call into the existing Window adapter.
- Draw a minimal triangle or test scene.
- Verify viewport, framebuffer dimensions, depth, blending, shader compilation, and swap.
- Keep a vanilla fallback for diagnosis.
- Capture CPU and GPU timing baselines.

**Exit criteria:** the test frame renders reliably on the chosen minimum and preferred capability paths.

## Phase 5 — 2D GUI foundation

**Goal:** Establish the dedicated GUI renderer before attempting the full in-game interface.

- Orthographic 2D transforms and coordinate scaling.
- Solid quads, gradients, textured quads, texture atlas handling.
- Alpha blending, scissor/clip stack, and draw ordering.
- Preserve Minecraft TextRenderer/TextHandler layout, font-provider selection, glyph metrics, and supported rasterizer semantics.
- Replace GPU glyph-atlas storage and upload through Panda3D-owned textures; verify FontStorage/GlyphAtlasTexture/RenderableGlyph call paths first.
- Route TextRenderer's final glyph geometry into the Panda3D 2D command path and batch compatible glyphs.
- Route a small, selected set of Minecraft DrawContext operations through Panda3D.
- Test text formatting, Unicode, resource-pack fonts, right-to-left scripts, colored glyphs, GUI clipping, and font/resource reloads without changing screen or input behavior.

**Exit criteria:** a selected menu and HUD subset renders correctly through Panda3D, including text, clipping, scaling, and resource reload.

## Phase 6 — World geometry and chunk path

**Goal:** Replace the GPU-side world geometry path in controlled slices.

- Map BufferBuilder/BuiltBuffer/VertexBuffer/BufferRenderer and chunk upload lifetimes.
- Implement the Fabric Renderer API v1 core provider, mapping its material, mesh, quad, and model semantics into Panda3D's internal representation.
- Translate Minecraft vertex formats, draw modes, render layers, and material state into Panda3D batches.
- Render a simple opaque chunk mesh.
- Add cutout geometry and texture/lightmap support.
- Add camera transforms, frustum visibility, chunk distance, and rebuild/update behavior.
- Validate chunk rebuilds while moving, loading, unloading, and changing resource packs.

**Exit criteria:** representative terrain renders correctly without relying on vanilla GPU buffer submission.

## Phase 7 — Complete world and special rendering

**Goal:** Cover the rest of the visible Minecraft world.

- Entities and entity features.
- Block entities and block-entity renderers.
- Translucent terrain, water, glass, and entity materials.
- Particles, weather, sky, clouds, outlines, debug geometry, and special effects.
- Post-processing, framebuffer chains, and final world composition.
- Resource reload, world transition, dimension transition, and shutdown correctness.

**Exit criteria:** the normal vanilla 1.21.1 world-rendering path can run with Panda3D as the actual renderer.

## Phase 8 — Full GUI/HUD and compatibility

**Goal:** Complete the 2D presentation path and establish a realistic mod compatibility policy.

- Menus, options, pause screen, inventory, chat, tooltips, maps, item/entity icons, debug overlays, and remaining GUI drawing operations.
- Preserve Fabric WorldRenderEvents order, context availability, and cancellation semantics in Panda3D's replacement flow.
- Preserve HudRenderCallback and ScreenEvents timing while routing supported DrawContext operations through the GUI renderer.
- Test common rendering/model mods, legacy submission paths, and the documented direct-GL OPE extension boundary.
- Maintain a reproducible compatibility matrix and document unsupported private-Mixin/framebuffer assumptions.
- Document unsupported direct-GL and private-internals integrations.
- Maintain a reproducible compatibility matrix.

**Exit criteria:** all targeted vanilla GUI/HUD output is Panda3D-rendered and the documented compatibility set passes.

## Phase 9 — Forward+ and AZDO optimization

**Goal:** Enable high-throughput paths after correctness and profiling infrastructure exist.

- Implement clustered light assignment against a real Minecraft dynamic-light workload.
- Add GPU-generated cluster/light lists where compute + SSBO are available; retain a correct 4.2 fallback.
- Avoid a dedicated depth prepass when existing depth data is sufficient; add one only when correctness or measured performance requires it.
- Add multi-draw indirect where core/extension capabilities and batch structure allow it.
- Add persistent mapped upload arenas when buffer storage is available; retain a correct fallback.
- Evaluate DSA, multi-bind, shader draw parameters, and optional bindless textures independently.
- Tune batch sizes, chunk submission, visibility, resource lifetime, and synchronization.
- Compare p50/p95/p99/max frame time, CPU submission time, and GPU time against vanilla.

**Exit criteria:** each fast path has correctness tests, a capability gate, a fallback policy, and benchmark evidence.

## Phase 10 — Stabilization and release readiness

- Test on the minimum supported OpenGL baseline and at least one newer driver path.
- Test multiple vendors where available.
- Stress resource reloads, long sessions, world changes, alt-tab, resolution changes, and shutdown.
- Fix resource leaks, GL errors, synchronization stalls, and frame pacing regressions.
- Publish supported hardware/software matrix, known incompatibilities, profiling methodology, and user-facing configuration.


## O-009 resolution — Chunk geometry ownership

**Resolved by D-025:** Panda3D owns the section meshing pipeline through a custom SectionRenderDispatcher/meshing-worker replacement. Mesh workers produce compact Panda3D mesh data that is uploaded into compact GPU vertex arenas and submitted through MDI where supported, with a correct OpenGL 4.2 fallback.

Implementation milestones:
1. Audit the exact 1.21.1 SectionRenderDispatcher, rebuild tasks, task cancellation/priorities, upload handoff, section lifecycle, reload, and shutdown.
2. Define the compact CPU mesh format while preserving all required vanilla/Fabric model attributes and render-layer semantics.
3. Implement worker-side mesh generation with stale-result rejection and no GL calls from workers.
4. Implement render-thread arena upload, fence-safe allocation/reclamation, and fallback submission.
5. Integrate custom section scheduling and validate parity against vanilla across chunk rebuilds, unloads, resource reloads, translucent geometry, and modded models.

**Exit criteria:** no missing/stale geometry under stress; correct resource lifetime and synchronization; Fabric Renderer API v1 model compatibility; correct 4.2 fallback and MDI fast path; measurable CPU submission/build/upload results; vanilla fallback remains available during development.


## O-010 resolution — Lighting ownership and dynamic-light integrations

**Resolved by D-026:** preserve vanilla sky/block lightmap semantics and use Clustered Forward+ for additional dynamic illumination. Panda3D owns a lightweight Dynamic Light API as the primary interface. Implement dedicated compatibility adapters for LambDynamicLights and RyoamicLights; do not promise blanket compatibility with every legacy dynamic-light mod.

Implementation milestones:
1. Define the minimal public light lifecycle/API and world/dimension/source invalidation rules.
2. Implement native light collection and common CPU-side light data consumed by both GL 4.2 and 4.3+ paths.
3. Implement clustered assignment and forward shading without a mandatory depth prepass.
4. Implement LambDynamicLights adapter against a pinned/tested version.
5. Implement RyoamicLights adapter against a pinned/tested version.
6. Verify source removal, dimension changes, world unload, radius/intensity updates, and adapter absence/failure behavior.

Dynamic shadows remain a separate optional roadmap item. Dynamic lights must not trigger chunk remeshing or vanilla light propagation.


## O-011 — Compatibility test pack

Use the following six test categories as Panda3D's initial mod-compatibility validation matrix. Record exact Minecraft, loader, Fabric API, mod, and configuration versions for every run. A passing result applies to the tested versions/configuration only; it is not a blanket compatibility guarantee.

| Category | Primary test mods / profiles | What it validates |
| --- | --- | --- |
| Fabric Renderer API v1 and custom models | Continuity + Camouflage or FramedBlocks; Better Grassify is an alternative model/geometry case | QuadEmitter output, RenderMaterial flags (emissive overlays, cutouts, AO toggles), dynamic UVs and sprite lookups in Panda3D's chunk mesher. |
| World rendering events | MiniHUD (light-level and chunk-border overlays); WorldEdit CUI as an additional profile | WorldRenderEvents ordering and timing, especially AFTER_TRANSLUCENT and LAST, OPE extension anchors, depth-buffer interaction, and line/quad overlays. Test against the active depth convention; reverse-Z is not assumed to be implemented. |
| Entity and block-entity rendering | Entity Model Features (EMF) + Entity Texture Features (ETF), plus Storage Drawers or Tom's Simple Storage | Custom entity model/bone and UV overrides, VertexConsumer compatibility path, and dense block-entity rendering including text and item labels. |
| GUI and custom fonts | Roughly Enough Items (REI) + ModernUI where supported; alternatively a custom TTF resource pack / Smooth Font test | Dedicated 2D pipeline under dense item-icon and tooltip workloads, scissor clipping, and non-bitmap glyph atlas uploads. Treat ModernUI/Smooth Font as separately versioned compatibility probes, not mandatory dependencies. |
| Dynamic-light adapters | LambDynamicLights profile; RyoamicLights in a separate profile | Native light collection and adapter source harvesting for item/entity luminance; source removal and updates; no chunk-rebuild dirtying. Adapters feed Panda3D's common CPU-side light representation. SSBO upload is an internal GL 4.3+ implementation detail; GL 4.2 fallback must also work. |
| Legacy OpenGL integrations | Xaero's Minimap or VoxelMap + Litematica | Best-effort Layer C behavior: external FBO/texture binds, BufferBuilder quad/line batches, render-thread constraints, and prevention/recovery of GL state leaks across OPE passes. |

### Test execution policy

- Keep dynamic-light adapters in separate profiles so failures can be attributed to one integration.
- Run baseline vanilla/Panda3D tests before adding each compatibility mod; add mods incrementally.
- Capture logs, screenshots where visual parity matters, CPU/GPU timings, and p95/p99 frame times for performance-sensitive cases.
- Test the OpenGL 4.2 fallback separately from the 4.3+ feature path. Do not infer 4.2 support from a 4.3+ run.
- Mark each case as pass, fail, partial, or unsupported, with exact versions and known limitations.
- Legacy direct-GL integrations remain best-effort. Validate that state is re-established after external rendering; do not require expensive full GL-state snapshots around every callback.


## Lifecycle audit — resource ownership (D-027 accepted)

Use four scopes: Context, Renderer, World, and Reload. The detailed ownership table and invariants are in DESIGN.md.

Implementation/audit checklist:
- [ ] Verify Minecraft window/context creation hook and actual render-thread/context ownership.
- [ ] Register each created GL object with its owning scope immediately, including partial initialization paths.
- [ ] Define dependency-ordered cleanup for Context and Renderer scopes.
- [ ] Invalidate chunk jobs and world handles on world/dimension changes; reject stale results.
- [ ] Fence-protect arena/resource retirement and reuse.
- [ ] Stage reload resources separately; commit atomically and retain old generation on failure.
- [ ] Make shutdown idempotent; stop/cancel and quiesce workers before GPU/resource teardown.
- [ ] Ensure Panda3D never destroys Minecraft's window or terminates GLFW.
- [ ] Test repeated world transitions, failed reload, partial initialization failure, and shutdown with a world active.
- [ ] Verify renderer cleanup completes while the Minecraft GL context is still current.


## Transactional reload requirements — D-028 accepted

- [ ] Build complete replacement resources in an isolated candidate Reload scope.
- [ ] Validate candidate resources and dependencies before publication.
- [ ] Define required-resource failure vs explicit optional-resource fallback behavior.
- [ ] Publish atomically at a safe render-thread frame boundary; one coherent generation per OPE frame.
- [ ] On failure, discard candidate resources, retain old generation, and report actionable diagnostics.
- [ ] Retain retired generations until all referencing GPU work has completed; then destroy via owning scope.
- [ ] Test shader compile/link failure, texture upload failure, font atlas failure, model/material failure, allocation failure, and repeated reloads.
- [ ] Confirm a failed reload does not disable Panda3D or force vanilla fallback while the previous generation remains valid.


## Deferred GPU resource retirement — D-029 accepted

- [ ] Implement a render-thread-owned retirement queue for GPU allocations.
- [ ] Associate retirement batches with fences ordered after all represented final GPU uses.
- [ ] Poll fences non-blockingly during normal frames; never stall rendering for ordinary retirement.
- [ ] Reclaim chunk arena ranges and destroy old reload-generation resources only after completion.
- [ ] Batch retirements behind shared fences where practical; measure queue overhead and pending bytes/count.
- [ ] Treat timeout as pending; treat fence creation/wait failure as an error, never as safe-to-free.
- [ ] Drain during shutdown after workers/submissions are quiesced and while the context remains current.
- [ ] Define behavior for context loss/unavailable context without issuing invalid GL calls.
- [ ] Test rapid chunk rebuilds, world transitions, repeated resource reloads, and shutdown with pending retirements.


## Generation-tagged meshing jobs — D-030 accepted

- [ ] Add a non-repeating world-generation token and per-section rebuild revision.
- [ ] Tag every scheduled meshing job and completed CPU result with both identifiers.
- [ ] Cancel queued jobs when their world generation is invalidated.
- [ ] Add cooperative cancellation checks at safe meshing boundaries for running jobs.
- [ ] Reject stale results before upload-queue insertion and revalidate on the render thread immediately before upload/publication.
- [ ] Ensure stale results release CPU data without creating GPU allocations.
- [ ] Ensure workers never issue GL calls or perform GPU uploads.
- [ ] Test world unload/switch during active meshing, rapid rebuilds of one section, late worker completion, and shutdown with queued/running jobs.


## Bounded priority meshing scheduler — D-031 accepted

- [ ] Implement a bounded pool of long-lived CPU-only meshing workers.
- [ ] Add a bounded pending queue with explicit backpressure behavior.
- [ ] Implement visible/near-camera and urgent visible-rebuild priority ordering.
- [ ] Add priority aging or equivalent starvation protection.
- [ ] Coalesce superseded queued jobs per section and remove stale generation/revision jobs.
- [ ] Ensure queue saturation cannot permanently lose a required current visible rebuild.
- [ ] Make worker count configurable with a conservative default; account for render-thread/game CPU load.
- [ ] Instrument queue depth, active workers, priority distribution, queue wait/execution time, cancellations, coalescing, and starvation.
- [ ] Benchmark worker counts and scheduler policies using frame-time percentiles, chunk update latency, CPU contention, and memory pressure.


## Batched asynchronous chunk uploads — D-032 accepted

- [ ] Add a bounded, priority-aware completed-mesh upload queue with limits for both item count and retained CPU bytes.
- [ ] Revalidate world-generation IDs and per-section revisions before enqueue and immediately before render-thread upload.
- [ ] Keep all GL calls and GPU arena allocation on the context-owning render thread; workers remain CPU-only.
- [ ] Batch compatible uploads and preserve render-layer/material, vertex-format, and per-section allocation boundaries.
- [ ] Enforce configurable per-frame upload byte/time budgets; measure frame impact and tune rather than hard-code assumptions.
- [ ] Coalesce superseded queued uploads per section; define saturation/backpressure behavior that preserves urgent visible work and fairness.
- [ ] Ensure stale/rejected results release CPU memory without allocating GPU resources; publish sections only after valid upload setup.
- [ ] Implement and test a correct GL 4.2 upload fallback; capability-gate persistent mapping or other newer paths with explicit synchronization.
- [ ] Keep upload submission distinct from GPU completion; use D-029 fences for arena reuse and retirement after final GPU use.
- [ ] Instrument queue depth/bytes, wait time, batch sizes, upload volume/time, budget overruns, stale/coalesced work, and visible upload latency.
- [ ] Stress-test chunk rebuild bursts, rapid movement, reloads, constrained memory, and both GL 4.2 and newer capability paths; measure p50/p95/p99/max frame times.


## Suballocated GPU vertex arenas — D-033 accepted

- [ ] Define arena allocation handles and metadata: backing arena, offset, size/capacity, alignment, section/world generation and rebuild revision.
- [ ] Implement a simple free-range allocator with splitting and adjacent-range coalescing; benchmark before considering buddy/slab/hybrid alternatives.
- [ ] Allocate replacement ranges for section rebuilds; never overwrite currently published or in-flight geometry.
- [ ] Publish a replacement section allocation set atomically only after all required uploads succeed; retain old drawable geometry on partial failure.
- [ ] Retire replaced ranges through D-029 and reuse only after the covering fence signals.
- [ ] Add arena growth that preserves all existing live allocation handles and data; define routing for new allocations across arena generations.
- [ ] Define a hard memory budget and safe exhaustion/backpressure behavior; never overwrite live ranges.
- [ ] Track fragmentation, free/live/retired bytes, allocation distribution, high-water marks, growth, failures, and delayed reclamation.
- [ ] Test variable-size rebuild churn, fragmentation/coalescing, world switches, reloads, pending fences, memory pressure, and shutdown.
- [ ] Verify GL 4.2 storage/update and non-MDI fallback independently from optional persistent mapping/MDI paths.


## Packed 20-byte chunk vertex format — D-034 accepted

- [ ] Specify a versioned five-word uint32 schema totaling exactly 160 bits; document field offsets/widths, signedness, quantization, ranges, precision/error bounds, and reserved bits.
- [ ] Verify the schema preserves required position, UV, block/sky light, color/tint, normal, and material/render semantics for supported Minecraft/Fabric paths.
- [ ] Define explicit byte order and CPU pack/unpack routines; avoid implicit Java struct/object layout assumptions.
- [ ] Define matching GL 4.2 vertex input declarations (integer/float path, normalization, offsets, stride) and GLSL decode helpers.
- [ ] Add CPU round-trip and boundary tests for every field, including negative/signed values and quantization limits where applicable.
- [ ] Add GPU attribute/decode validation and rendered parity tests on GL 4.2 and a newer capability path.
- [ ] Measure shader decode cost, vertex bandwidth, arena footprint, and frame-time impact; do not silently change the 20-byte stride or bit assignments.


## GPU-side material table — D-035 accepted

- [ ] Audit material properties required by vanilla and supported Fabric Renderer API v1 custom materials; separate table-driven values from pipeline/draw state.
- [ ] Define a stable material record schema shared by GL 4.2 and GL 4.3+ implementations.
- [ ] Coordinate uint16 ID bit placement with the D-034 20-byte vertex schema; do not change its stride.
- [ ] Define reserved IDs, capacity, allocation/exhaustion policy, bounds validation, generation tagging, and fence-safe ID reuse.
- [ ] Implement and validate the GL 4.2 texture-buffer fallback.
- [ ] Implement the GL 4.3+ SSBO path and verify parity with the 4.2 fallback.
- [ ] Publish material-table updates coherently at frame boundaries and integrate reload generations with D-028/D-029.
- [ ] Test custom materials, cutout/emissive/translucent rendering, table updates during reload, stale meshes, large material counts, and ID exhaustion/reuse.
- [ ] Instrument occupancy, updates, lookup/decode cost, material changes per batch, and fallback performance.
