# Panda3D — Project Memory

**Read this before planning, researching, or coding on Panda3D.** This file is the portable source of project context for future chats and coding agents.

## One-sentence identity

Panda3D is a custom OpenGL renderer being written from scratch as a Fabric mod for Minecraft Java 1.21.1. It aims to replace the entire client rendering and presentation path—from GLFW window/context integration through world rendering, HUD, menus, and GUI drawing—without replacing Minecraft gameplay.

## Do not misunderstand the project

- Panda3D is the name of this renderer project.
- Panda3D is **not** the upstream Panda3D engine and must not be added as a dependency.
- This is not a gameplay rewrite, Minecraft fork, or replacement for world simulation.
- Minecraft continues to own gameplay state and semantics. Panda3D owns drawing and presentation.
- "Full replacement" describes the end state. Work must happen in small increments.
- The repository began as a clean slate with an MIT LICENSE and an initial commit. The first project work is documentation and Phase 0 research.

## Confirmed design choices

- Minecraft Java 1.21.1.
- Entire initial Panda3D implementation is Java 21, including renderer core, OPE, integration, resources, diagnostics, and tests; shaders are GLSL.
- No project-owned JNI bridge or C/C++/Rust renderer core initially. Use the Minecraft/Fabric JVM and bundled LWJGL bindings; reconsider native code only if profiling demonstrates a specific need.
- Build toolchain: Temurin JDK 21, Fabric Loom 1.17.21 with plugin ID net.fabricmc.fabric-loom-remap, Gradle Wrapper 9.9.3 binary distribution, Fabric Loader 0.20.1 development baseline, Yarn 1.21.1+build.3. First CI must verify the Loom 1.17.21 + Gradle 9.9.3 pair before the build foundation is considered operational.
- Build layout: one Gradle project, Groovy DSL, pins in gradle.properties/build.gradle; no version catalog/buildSrc/composite build initially.
- Dependency policy: reuse Minecraft/Fabric LWJGL, GLFW, OpenGL, JOML, logging and Mixin; no duplicate native/runtime frameworks. Add JUnit Jupiter only in test scope when concrete tests need it. Use binary-only Gradle distribution with SHA-256 validation; CI publishes only remapped mod JAR.
- Fabric mod platform.
- Pin Fabric API `0.116.18+1.21.1` as the development and compatibility-test baseline (latest stable for Minecraft 1.21.1 as of 2026-12-04).
- Do not auto-update Fabric API. Adopt later releases only through an explicit review, rebuild, and compatibility test pass. The runtime minimum in fabric.mod.json is a separate decision from the exact development pin.
- GLFW windowing backend.
- OpenGL renderer written from scratch.
- Hybrid **Clustered Forward+** rendering architecture.
- Use a lightweight **Ordered Pass Executor (OPE)** for the complete Panda3D frame; do not start with a render graph.
- Fabric Renderer API v1 is mandatory. Panda3D must implement and register the active Fabric Renderer provider; it is not an optional addon.
- Keep Minecraft's FontManager, TextRenderer, TextHandler, font-provider selection, text layout/measurement/wrapping, glyph metrics, formatting, and rasterizer semantics.
- Panda3D owns glyph atlas GPU textures/storage/uploads and the final glyph draw path through its dedicated 2D GUI pipeline. Audit FontStorage/GlyphAtlasTexture/RenderableGlyph.upload before selecting Mixins; FontStorage retains glyph and glyph-renderer caches plus atlas references.
- Set fabric.mod.json custom.fabric-renderer-api-v1:contains_renderer to true so Fabric disables default Indigo. Only one Renderer provider can be active; report conflicts with another non-default provider.
- Preserve Fabric WorldRenderEvents timing/order/context/cancellation semantics, plus supported HudRenderCallback and ScreenEvents lifecycle callbacks.
- Provide thin tested adapters for common BufferBuilder/BuiltBuffer/VertexConsumer/VertexConsumerProvider/BufferRenderer/VertexBuffer/RenderLayer/RenderSystem/GlStateManager operations.
- Direct OpenGL is supported only inside documented OPE extension points: flush required Panda commands, establish a documented target/state contract, execute on the GL owner thread, then invalidate Panda3D's cached GL state.
- Competing full renderer replacements, private renderer Mixins, vanilla-framebuffer assumptions, and arbitrary out-of-band GL calls are unsupported or best-effort.
- OPE executes core passes in a fixed, deterministic order. Optional passes may be skipped, but extensions cannot replace or reorder core passes.
- Third-party mods may register passes only at predefined extension points; extensions execute deterministically within each point and receive a constrained render context.
- OPE coordinates frame setup through world rendering, GUI, and presentation; the existing Window adapter still owns GLFW lifecycle and performs the actual swap.
- GPU resource lifetime belongs to dedicated resource systems; pass synchronization/barriers are explicit rather than inferred by a graph.
- OpenGL 4.2 Core is the hard minimum; request 4.5 Core first, then 4.3 Core, then 4.2 Core.
- OpenGL 4.5 is preferred; 4.3 is the recommended tier for compute shaders, SSBOs, and multi-draw indirect.
- Windows and Linux are supported; macOS is explicitly out of scope.
- The renderer should detect optional 4.4–4.6 core features and supported extensions at runtime.
- Keep Minecraft's existing Window lifecycle; Mixin the existing glfwCreateWindow call site to negotiate the requested core context, without creating a second window.
- Use LevelRenderer and Yarn 1.21.1 DrawContext as high-level world/GUI interception points; keep thin BufferBuilder/RenderSystem compatibility shims for third-party mods where feasible.
- AZDO is a central design goal: minimize CPU/driver overhead, reduce redundant state changes, batch work, and avoid hidden synchronization.
- GUI uses a dedicated 2D rendering pipeline while sharing the renderer's GPU resource infrastructure.
- Implementation proceeds one subsystem at a time, with measurable checkpoints.

## Scope: renderer versus gameplay

Panda3D should own:
- GLFW/window/context integration and frame presentation.
- OpenGL capabilities and resource management.
- Buffers, vertex formats, textures, shaders, framebuffers and state tracking.
- World draw submission and render passes.
- Terrain/chunks, entities, block entities, particles, weather, sky and special visual effects.
- Post-processing and compositing.
- GUI/HUD/menu drawing and text/glyph GPU rendering.

Minecraft should retain:
- World simulation, block/entity behavior, physics and game rules.
- Networking, inventory contents, registries and data.
- Resource-pack data and logical assets.
- Screen/widget behavior, focus, input semantics and UI state unless an explicit future decision changes scope.

The 1.21.1 mapping layout means the replacement boundary crosses several package families. RenderSystem and GlStateManager are Blaze3D, while Window, framebuffers, vertex buffers, world rendering, and GUI drawing live in Minecraft client packages. Do not restrict the audit to com.mojang.blaze3d.

## Phase 0 findings

- Minecraft 1.21.1 RenderSystem owns render-thread helpers, queued render calls, and global render/shader/matrix state.
- GlStateManager tracks GL state; Panda3D needs a clear state owner and external-state invalidation path.
- net.minecraft.client.util.Window wraps a GLFW handle, callbacks, fullscreen and framebuffer size and buffer swapping.
- net.minecraft.client.gl.Framebuffer and VertexBuffer are GPU-facing wrappers that must be replaced or adapted.
- BufferBuilder/BufferRenderer build and submit geometry; RenderLayer encodes material and GL state semantics.
- WorldRenderer orchestrates substantial world rendering; the exact handoff point is not yet selected.
- DrawContext and InGameHud are useful starting points for replacing GUI drawing while retaining Minecraft's screen/HUD logic.
- Fabric WorldRenderEvents are compatibility hooks, not a graphics backend.
- Vanilla 1.21.1 lightmap encodes the 16×16 sky/block light combinations. Forward+ dynamic light assignment should be justified against real dynamic/modded lights.

## Critical OpenGL trade-offs

- OpenGL 4.3 makes compute shaders, SSBOs, and multi-draw indirect core features. This is the recommended tier for GPU-built clustered light lists and indirect submission.
- OpenGL 4.5 adds core DSA and is the preferred context tier.
- OpenGL 4.2 is the hard compatibility floor and requires correct alternatives for compute/SSBO/MDI functionality.
- Clustered Forward+ is intended to reduce CPU-side light assignment and submission overhead, not eliminate CPU work. A depth prepass is not automatically eliminated; reuse existing depth when possible and benchmark whether a dedicated pass is needed.
- Persistent mapped storage is core in 4.4 or available through ARB_buffer_storage; it still needs careful range management and fences.
- DSA is core in 4.5.
- Shader draw parameters are core in 4.6.
- Bindless textures remain optional extension functionality and must never be assumed.
- macOS's documented OpenGL maximum is 4.1, below Panda3D's 4.2 hard minimum. macOS is therefore explicitly out of scope.
- Detect capabilities using actual context version, extension advertisement, callable function pointers, and required limits.

## Current phase and next decisions

**Current phase: Phase 0 — Brainstorming and research.**

Confirmed: OpenGL tiers, supported operating systems, clustered Forward+, Window lifecycle/context hook, high-level world/GUI interception strategy, OPE with bounded third-party extension points, mandatory Fabric Renderer API v1, and the tiered Fabric/legacy/direct-GL compatibility policy.

Remaining questions:
1. Which dynamic-light workloads justify the first clustered-light implementation?
2. Which representative mod versions form the initial compatibility test pack against the pinned Fabric API, and what exact font integration path passes the compatibility fixtures? See O-011.

Chunk geometry ownership is no longer open: D-025 selects a custom SectionRenderDispatcher/meshing-worker replacement.

The first coding milestone should not start until the remaining Phase 0 decisions and test hardware are clear.

## Rules for future work

1. Read README.md, this file, DESIGN.md, DECISIONS.md, and ROADMAP.md before coding.
2. Read RESEARCH.md before selecting Minecraft 1.21.1 Mixin targets or OpenGL capabilities.
3. Always verify class names and method descriptors against the exact 1.21.1 mappings. Never copy a modern Minecraft API into 1.21.1 by assumption.
4. Preserve gameplay and data ownership in Minecraft.
5. Implement one small, testable rendering surface at a time.
6. Keep vanilla rendering available as a diagnostic fallback during early stages.
7. Every optional GL feature must have runtime detection and a correctness fallback, unless the minimum-version decision explicitly excludes it.
8. Never claim an optimization is faster without repeatable measurements. Track p50/p95/p99/max frame time, CPU submission, GPU time, allocations, uploads, and synchronization stalls.
9. Update this memory, the decision log, and roadmap when a confirmed design decision or phase status changes.
10. Avoid dependency and abstraction bloat. Use Minecraft's existing LWJGL/GLFW environment where practical and justify any added native/runtime dependency.


## Confirmed chunk geometry decision (D-025)

Panda3D takes over chunk meshing as well as upload/draw. Build a custom Minecraft 1.21.1 SectionRenderDispatcher/meshing-worker path that emits compact Panda3D mesh data directly into compact GPU vertex arenas. Use MDI where available, with a correct 4.2 fallback. Minecraft retains world/chunk and model semantics; Panda3D owns meshing scheduling/output, upload, arena lifetime, and submission. Worker threads are CPU-only; GL operations stay on the render thread. Reject stale task results and fence-protect arena reuse. Audit the complete dispatcher/task/upload/lifecycle path before choosing Mixins.


## Confirmed lighting decision (D-026)

Preserve vanilla sky/block lightmap semantics. Panda3D owns a lightweight Dynamic Light API as the primary dynamic illumination interface, feeding Clustered Forward+. Provide dedicated compatibility adapters for LambDynamicLights and RyoamicLights. Do not support every legacy dynamic-light mod by default; extra adapters need explicit evaluation. Adapters translate source data into Panda3D-owned light data and must not control internal GPU buffers/layouts. Dynamic lights do not trigger chunk remeshing or vanilla light propagation. Dynamic shadows are separate and optional.


## O-011 compatibility matrix

Initial validation covers: (1) Continuity + Camouflage or FramedBlocks (Better Grassify alternative) for Fabric Renderer API v1/custom models; (2) MiniHUD, with WorldEdit CUI as an extra, for world render events and overlays; (3) EMF + ETF and Storage Drawers or Tom's Simple Storage for entity/block-entity rendering; (4) REI plus a separately evaluated ModernUI or custom TTF/Smooth Font profile for GUI and glyph atlas; (5) LambDynamicLights and RyoamicLights in separate adapter profiles; (6) Xaero's Minimap or VoxelMap plus Litematica for best-effort legacy GL. Pin exact tested versions, record pass/fail/partial/unsupported, and test GL 4.2 and 4.3+ paths independently. Adapters feed common CPU-side light data; SSBOs are not part of the adapter contract. Reverse-Z is not assumed.


## Confirmed lifecycle decision (D-027)

Panda3D uses four resource scopes: Context, Renderer, World, and Reload. Each resource has one authoritative owner and one cleanup path. The resource manager tracks scope/dependencies/cleanup order without becoming a monolithic owner. GL creation and destruction stay on the context-owning render thread; workers are CPU-only. Panda3D never destroys Minecraft's GLFW window or calls glfwTerminate. Reload uses isolated staging and atomic publication; failed reload retains old resources. World transitions invalidate pending work and retire world resources only after safe GPU completion. Shutdown is idempotent, quiesces workers, and releases GL resources before Minecraft tears down the context. Full invariants and audit checklist are in DESIGN.md and ROADMAP.md.


## Confirmed transactional reload decision (D-028)

Reloads are all-or-nothing. Build and validate a complete candidate generation in isolation; do not mutate live resources. Publish atomically at a safe render-thread frame boundary so OPE sees one coherent generation per frame. Keep the previous generation alive until its final GPU use completes, then retire it. If candidate construction or validation fails, discard the candidate, retain the old working generation, and report an actionable error. Failed reloads do not disable Panda3D or force vanilla fallback while the old generation is valid. Required-resource failure aborts; optional fallback behavior must be explicit.


## Confirmed GPU retirement decision (D-029)

Use a fence-guarded deferred GPU resource retirement queue. Retired allocations cannot receive new submissions and cannot be destroyed/reused until a fence after their final GPU use signals. Poll non-blockingly during normal frames; timeouts mean pending. Batch retirements behind shared submission/frame fences where practical rather than one fence per resource. Destroy/recycle on the render thread through the owning scope. Fence failures are errors, never permission to free. Shutdown quiesces workers/submissions and drains while the context is valid; context loss has a separate path with no GL calls against an invalid context.


## Confirmed meshing worker decision (D-030)

Use generation-tagged chunk meshing jobs with cooperative cancellation and stale-result rejection. Each job/result carries a world-generation ID and per-section rebuild revision. Invalidate generations on world unload/replacement; cancel queued obsolete jobs and cooperatively check running jobs at safe boundaries. Validate results before upload-queue insertion and again on the render thread before upload/publication. Stale results release CPU data and never allocate GPU resources. Workers are CPU-only; GPU uploads stay on the context-owning render thread. Cancellation is best-effort; validation is the correctness guarantee. Shutdown invalidates work, cancels queued jobs, quiesces workers, and drains render-thread cleanup before context teardown.


## Confirmed meshing scheduler decision (D-031)

Use a bounded pool of long-lived CPU-only meshing workers with a bounded priority queue. Never create threads per section/job. Prioritize visible near-camera sections and urgent visible rebuilds, then nearby likely-visible work, then distant work. Add priority aging/fairness so low-priority jobs eventually progress. Apply queue backpressure and coalesce superseded pending jobs per section where possible. Remove stale world generations/section revisions using D-030. Queue saturation must not permanently lose required visible rebuilds. Worker count is configurable and bounded with a conservative default accounting for render-thread/game CPU load. Workers never upload or issue GL calls; GPU uploads remain on the render thread.


## Confirmed batched asynchronous upload decision (D-032)

Separate CPU meshing from GPU upload. Completed meshes enter a bounded, priority-aware upload queue; CPU workers never issue GL calls or allocate GPU ranges. The render thread revalidates world-generation and section-revision tags, then drains compatible uploads in batches under configurable per-frame byte/time budgets. Bound queue items and retained CPU bytes, apply backpressure and per-section coalescing, prioritize urgent visible work, and preserve fairness. Keep a correct GL 4.2 upload path; persistent mapping is optional and capability-gated. Upload submission is not GPU completion: D-029 fences protect arena reuse until final GPU use completes. Instrument queue/batch/upload latency and frame-time percentiles. This is an accepted design, not an implemented feature.


## Confirmed GPU vertex arena decision (D-033)

Store chunk geometry in large Panda3D-owned GPU backing buffers with independently managed suballocated ranges. Sections own range handles/metadata rather than one GL buffer each. Rebuilds upload into replacement ranges and publish atomically only after successful upload; old ranges return to the free allocator only after D-029 fences signal. Start with a simple free-range allocator with splitting/coalescing; avoid allocator complexity or live-range compaction without benchmark evidence. Arena growth must preserve existing live allocations, preferably by adding backing arenas/capacity generations. Enforce a memory budget and never overwrite live/in-flight ranges. Keep GL work on the render thread and a correct GL 4.2 fallback; persistent mapping and MDI are optional capability tiers. Track fragmentation, allocation distribution, live/retired/free bytes, growth, and memory high-water marks. Accepted design, not implemented yet.


## Confirmed packed chunk vertex decision (D-034)

Use an explicitly packed Panda3D-owned chunk vertex format of exactly 20 bytes per vertex: five 32-bit unsigned words. This is the shared CPU mesh, upload, GPU arena, GL attribute, and shader decode contract. Before implementation, define a versioned 160-bit field schema with bit offsets/widths, signedness, quantization/precision bounds, reserved bits, byte order, GL integer/float attribute semantics, and matching GLSL unpacking. Preserve position, UV, block/sky light, color/tint, normals, and required material/render semantics. Do not silently drop fields or alter stride/bit assignments. Add pack/unpack boundary tests and GL 4.2 GPU validation. The 20-byte stride is accepted; exact bit allocation remains to be specified. Design decision, not implemented yet.


## Confirmed GPU material table decision (D-035)

Panda3D owns a GPU-side material table addressed by compact uint16 material IDs. Store material properties once in the table; pack IDs into the existing D-034 20-byte/five-uint32 vertex format where per-vertex selection is needed. Do not add a sixth word or increase stride; coordinate exact bits with D-034's pending schema. GL 4.3+ uses an SSBO. Core GL 4.2 has no SSBO, so the baseline requires a validated fallback, with texture buffer object preferred. Keep the logical schema equivalent across paths. Define reserved IDs, capacity/exhaustion, bounds checks, update publication, generation/lifetime and fence-safe reuse; never reuse an ID while old geometry or draws can reference it. Separate table data from pipeline state and preserve translucent ordering. Accepted architecture, not implemented yet.
