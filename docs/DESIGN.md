# Panda3D — Design and Architecture

**Status:** Phase 0 working design  
**Target:** Minecraft Java 1.21.1, Fabric  
**Renderer:** Custom implementation from scratch  
**Graphics API:** OpenGL  
**Windowing:** GLFW

This document records the intended end state and the architecture constraints discovered during Phase 0. It is not a claim that any subsystem has already been implemented.

## 1. Project boundary

Panda3D replaces the Minecraft client's rendering and presentation implementation. Its end state covers the path from the GLFW-backed game window to the final pixels presented to the user.

### Panda3D owns

- Window and OpenGL context integration through GLFW, including the renderer-facing lifecycle, framebuffer-size handling, presentation, and swap behavior.
- OpenGL capability discovery, resource lifetime, GPU uploads, state tracking, and draw submission.
- Render targets, framebuffers, shaders, buffers, textures, geometry submission, and pass ordering.
- World rendering: terrain/chunks, opaque and cutout geometry, translucency, entities, block entities, particles, weather, sky, clouds, outlines, and other visual layers.
- The renderer-side post-processing and final compositing path.
- The 2D drawing pipeline used for menus, screens, HUD, text, inventory visuals, chat, debug overlays, and other GUI output.
- Runtime diagnostics and rendering performance measurements.

### Minecraft remains responsible for

- World state and simulation, ticks, block and entity behavior, physics, networking, inventory contents, game rules, and gameplay.
- Registries, identifiers, resource packs, model definitions, texture/image content, and other game data.
- Camera/game state and the values needed to describe what should be rendered.
- Logical screen behavior, widgets, input semantics, focus/navigation, and game-side UI state unless a later decision explicitly expands the project into those systems.
- Existing game object and model definitions. Panda3D consumes their renderable information; it does not recreate Minecraft's gameplay model.

**Important distinction:** drawing a screen is renderer work; deciding what the screen does is game/UI logic. Panda3D replaces the former, not automatically the latter.

The full replacement is the long-term target. It does not require deleting every Minecraft renderer class at once. Minecraft-side classes can initially remain as data producers or compatibility entry points while Panda3D takes over GPU execution and presentation.

## 2. Version-specific integration boundary

Minecraft 1.21.1 is an older OpenGL-oriented rendering implementation. Its mapped package layout is not the same as later releases.

In 1.21.1:

- **RenderSystem** in **com.mojang.blaze3d.systems** contains render-thread helpers, a queued render-call mechanism, matrix/shader state, and related global rendering state.
- **GlStateManager** in **com.mojang.blaze3d.platform** wraps and tracks low-level OpenGL state.
- The GLFW-backed **Window** is **net.minecraft.client.util.Window**, not a class in the 1.21.1 **com.mojang.blaze3d.platform** package.
- Framebuffers, shader programs, and vertex buffers are represented by classes in **net.minecraft.client.gl**.
- Geometry building, render layers, chunk/world orchestration, and much of the entity rendering live in **net.minecraft.client.render**.
- **DrawContext**, screens, and the HUD live in **net.minecraft.client.gui** and related packages.

Therefore, the integration must cover both the Blaze3D package and Minecraft's surrounding client rendering/presentation classes. Replacing only RenderSystem or GlStateManager would not constitute the intended replacement.

The exact 1.21.1 class and method boundaries must be rechecked against the project's pinned Yarn mappings whenever implementation begins. Later Minecraft versions have materially different graphics abstractions; do not use their GpuDevice, CommandEncoder, RenderPass, or newer package layouts as if they existed in 1.21.1.

## 3. High-level subsystem layout

This is a proposed logical layout. Exact Java packages and classes should remain small until implementation demonstrates a need for more structure.

| Subsystem | Responsibility |
|---|---|
| Platform | GLFW window integration, context lifecycle, event bridge, monitor/fullscreen behavior |
| Device | OpenGL context capabilities, function availability, debug output, device information |
| State | Renderer-owned state cache and external-state invalidation |
| Resources | Buffers, textures, samplers, shaders/programs, framebuffers, lifetime management |
| Memory | Upload arenas, ring allocation, fences, staging and fallback upload strategies |
| Submission | Render queues, material/pipeline grouping, batches and draw commands |
| Scheduler | Deterministic ordered pass execution and bounded third-party extension points |
| World | Scene inputs, chunks, entities, block entities, particles, visibility and render passes |
| Lighting | Existing Minecraft lightmap integration plus optional Forward+ light-list construction |
| GUI | Dedicated 2D draw path, textured/solid quads, glyphs, clipping, layers and composition |
| Integration | Fabric entry points, Mixins, Minecraft data adapters, and compatibility event dispatch |
| Diagnostics | CPU/GPU timing, frame statistics, counters, debug labels and capability reports |

Avoid creating abstractions merely to mirror the table. Add a type or layer only when it gives a concrete ownership, testability, compatibility, or performance benefit.

## 4. GLFW and window/context ownership

GLFW is the selected windowing backend.

Minecraft 1.21.1 already uses LWJGL's GLFW integration through its **net.minecraft.client.util.Window** facade. GLFW couples a window object with its OpenGL context. A context can be current on only one thread at a time, and a thread can have only one current context.

### Initial integration principle

Keep Minecraft's existing `net.minecraft.client.util.Window` lifecycle and its single GLFW window. Mixin the existing window-creation path at the `glfwCreateWindow` call site so Panda3D can set OpenGL context hints before creation. Do not create a second window or replace the broader Minecraft window lifecycle.

Request context versions in descending preference: OpenGL 4.5 Core first, then 4.3 Core, then 4.2 Core. The 4.2 context is the hard minimum. If a requested version cannot be created, retry the next tier; fail clearly if 4.2 is unavailable. Keep the Mixin narrowly scoped to context hints and creation, and preserve Minecraft's callbacks, input, fullscreen, resize, focus, close, and swap lifecycle.

A second visible window or a casually introduced second context would complicate input routing, resource sharing, synchronization, focus, resizing, fullscreen transitions, and mod compatibility. There should be one clearly owned presentation window and one clearly defined OpenGL context owner.

The window adapter must account for:

- Window size versus framebuffer pixel size. OpenGL viewport dimensions must use framebuffer pixels, not assume window coordinates map 1:1 to pixels.
- Resize and content-scale changes.
- Fullscreen, borderless/windowed modes, monitor changes, focus, iconification, close requests, and title/icon updates.
- Callback ownership and the need to preserve Minecraft/Fabric event handling.
- VSync, frame pacing, and the point at which buffer swapping occurs.
- Correct shutdown order for GL resources, callbacks, context, and GLFW.

All GL calls must be issued while Panda3D's context is current on its owner thread. Work performed on background threads should prepare CPU-side data and enqueue GPU work for the render thread.

## 5. Rendering pipeline — hybrid Forward+

The selected direction is a **hybrid Clustered Forward+ pipeline**. Clustered light assignment is the chosen architecture; implementation details such as cluster dimensions, depth slicing, and overflow handling remain subject to profiling.

The broad intent is to retain forward shading where it is useful while adding spatial light assignment and specialized passes. This is not a commitment to render every Minecraft object through one monolithic pass.

The initial logical frame structure is:

1. Collect frame and camera inputs from Minecraft.
2. Prepare visibility and renderable geometry.
3. Render required shadow maps.
4. Build the depth information needed by the clustered-light assignment strategy. Prefer reusing depth already produced by a required pass; introduce a dedicated depth prepass only when the chosen cluster construction or measured performance requires it.
5. Build clustered light lists, preferably with GPU compute + SSBOs on OpenGL 4.3+.
6. Forward shading for opaque and cutout world geometry.
7. Render translucent materials, entities, block entities, particles, weather, sky, and special effects in the appropriate order for their material/depth requirements.
8. Post-processing and composition.
9. Dedicated 2D GUI/HUD rendering.
10. Present through the existing GLFW-backed Window adapter.

Panda3D will execute the frame through an **Ordered Pass Executor (OPE)**. The core pass sequence is explicit and deterministic. Optional passes may be skipped when their outputs are not needed, but extensions cannot reorder or replace core passes. The sequence may evolve through an explicit design decision backed by correctness and profiling evidence; it is not dynamically compiled or reordered as a render graph.

### Clustered Forward+ (selected)

Clustered Forward+ partitions the view in screen space and depth, allowing lights to be assigned to more precise 3D regions than screen-space tiles alone. Panda3D will use this as its primary Forward+ strategy.

The performance goal is to minimize CPU-side per-light/per-object work by moving cluster construction and light-list generation to GPU compute where available (core OpenGL 4.3+), using SSBOs and GPU-friendly submission. This reduces avoidable CPU/driver overhead; it does **not** eliminate all CPU work. CPU scene extraction, command preparation, synchronization, and compatibility paths still need to be measured and optimized.

A depth prepass is not automatically eliminated by clustered shading. Depth-aware cluster construction needs depth bounds, which may come from a dedicated prepass or from depth already generated by another required pass. Panda3D should avoid a redundant prepass when possible, but correctness and measured GPU cost decide the final pass arrangement.

Tune cluster dimensions, depth slicing, list memory, overflow handling, and GPU/CPU work split against representative vanilla and modded Minecraft scenes. Track CPU submission, GPU time, synchronization, and p95/p99 frame times.

### Minecraft lighting constraint

Minecraft 1.21.1's **LightmapTextureManager** maintains an RGBA lightmap for the 16×16 combinations of sky-light and block-light levels. This is not equivalent to a scene containing thousands of independent point lights.

Panda3D must preserve Minecraft's existing block/sky lightmap behavior. Forward+ light-list construction should support real dynamic or mod-provided light sources where present; it must not invent a large dynamic-light workload and then claim that the pipeline accelerates vanilla lighting.

Translucent terrain, glass, water, particles, and entity effects require explicit correctness testing. Forward shading helps retain transparency flexibility, but it does not remove sorting and blending constraints.

## 6. Dedicated 2D GUI pipeline

The GUI is a separate 2D rendering pipeline that shares Panda3D's GPU resource infrastructure and OpenGL context.

Expected responsibilities include:

- Solid-color and gradient rectangles.
- Textured quads and GUI sprites.
- Font glyph atlas sampling and text effects.
- Scissor/clip rectangles and nested clipping.
- Alpha blending, layer ordering, z ordering, and transforms.
- Item, entity, map, tooltip, and other specialized GUI renderables.
- Final composition over the world or menu background.

Minecraft's screen, widget, text, inventory, and HUD logic should remain usable. The rendering adapter should translate the existing draw intent into Panda3D 2D commands. For example, **DrawContext** operations such as fill, texture drawing, and text drawing are likely integration surfaces.

The 2D renderer must not create a second GL context or an unrelated GPU resource system. It should consume the same device, texture lifetime, shader, and synchronization services as the world renderer while maintaining its own pipeline and batching rules.

## 7. AZDO design principles

AZDO means reducing avoidable CPU and driver overhead. It is a design goal, not a promise that one extension or one draw call will make all workloads faster.

The renderer should be designed to:

- Minimize redundant GL state changes and expensive per-object submission.
- Batch compatible work by pipeline/material/geometry state.
- Use multi-draw indirect when available and when command/state layout makes batching worthwhile.
- Prefer resident GPU data and efficient upload paths where measurements justify them.
- Avoid implicit synchronization, blocking readbacks, and broad GPU waits.
- Keep CPU preparation, GPU execution, and presentation timing separately measurable.
- Maintain explicit resource lifetime and synchronization rules.
- Provide fallback implementations for optional capabilities.

A renderer state cache must have an invalidation strategy. Other mods may issue direct OpenGL calls or use legacy Blaze3D paths; Panda3D cannot safely assume its cached state still matches the real driver state after uncontrolled external calls.

### Upload and synchronization direction

A persistent mapped ring/arena is a candidate fast path when **ARB_buffer_storage** or OpenGL 4.4 is available. It requires explicit ownership of ranges, visibility rules, and fences before regions are reused.

The fallback path must remain correct without persistent mapping. Buffer orphaning, mapped-range invalidation, multiple buffering, and fence-managed updates should be benchmarked against the target drivers. Never overwrite a region that queued GPU work may still read.

## 8. OpenGL capability tiers

The hard minimum is **OpenGL 4.2 Core**. Request contexts in this order: **4.5 Core (preferred)**, **4.3 Core (recommended fallback)**, then **4.2 Core (minimum fallback)**. Windows and Linux are the supported platforms; macOS is out of scope for this OpenGL renderer. Code must still capability-gate optional features and provide correct 4.2 paths.

| Tier | Candidate features | Design implication |
|---|---|---|
| 4.2 minimum fallback | Core 4.2 features including immutable texture storage, image load/store, atomic counters and base-instance drawing | Required compatibility floor; no core compute shaders, SSBOs, or multi-draw indirect, so provide correct CPU/legacy alternatives |
| 4.3 recommended | Compute shaders, SSBOs, multi-draw indirect, debug output and texture views | Recommended foundation for GPU-built clustered light lists and indirect submission |
| 4.4 capability | Buffer storage and persistent mapping | Enable persistent upload arenas only with correct synchronization |
| 4.5 preferred | Direct State Access | Preferred resource-management path; benchmark rather than presume a speedup |
| 4.6 capability | Shader draw parameters and other 4.6 core additions | Enable only where useful and supported |
| Optional extensions | Bindless textures and other ARB/EXT/NV functionality | Treat as optional capability paths; bindless texture is not a universal OpenGL core feature |

At startup, build a capability record from the actual context version, advertised extension set, resolved entry points, and relevant implementation limits. A feature is available only when the required API/extension and callable entry points are present. Do not infer support from the GPU vendor name or from the requested context version.

For every optional feature, define:
- A correctness fallback.
- The required extension/core version and function availability.
- Resource and synchronization constraints.
- A benchmark showing whether the fast path is beneficial on supported hardware.

A 4.2 minimum would improve reach relative to a 4.3-only renderer, but makes GPU-driven Forward+ and MDI more involved. A 4.3 minimum is architecturally cleaner for compute + SSBO + MDI. The project must consciously choose which trade-off it wants.

## 9. Threading and resource lifetime

- Treat the OpenGL context as single-owner unless a separately justified shared-context design is adopted.
- Perform GL object creation, mutation, deletion, mapping, and draw submission on the context-owning thread.
- Allow worker threads to prepare meshes, decoded assets, and CPU-side command data.
- Transfer prepared data to the render thread through a bounded and observable queue.
- Track resource generation/reload boundaries so stale handles are not used after a resource-pack reload or world transition.
- Use fences and explicit ownership when reusing in-flight upload memory.
- Avoid glFinish as a normal synchronization tool.

The exact relationship between Minecraft's existing render-task queue and Panda3D's executor must be mapped before implementation. It should remain compatible with Minecraft's render-thread assertions and task scheduling expectations.

## 10. Compatibility strategy

Panda3D preserves supported Fabric and Minecraft rendering semantics while owning the GPU pipeline. Compatibility is tiered; it is not a promise that arbitrary renderer internals or unrestricted OpenGL calls will continue to work unchanged.

### 10.1 Fabric Renderer API v1 is mandatory

**Pinned development baseline: Fabric API `0.116.18+1.21.1`.** This is the latest stable Fabric API artifact published for Minecraft 1.21.1 as of 2026-12-04. Use this exact version for development, compilation, and compatibility testing.

Keep the dependency pinned. Do not use a dynamic version, version range, Gradle latest selector, or an automatic dependency-update bot for Fabric API. A newer 1.21.1 Fabric API release may be adopted only through an explicit project decision after reviewing its release notes, checking API/source changes, recompiling, and running the renderer compatibility suite. The exact version used for builds must be visible in `gradle.properties` once the initial build files are created.

The runtime minimum declared in `fabric.mod.json` is a separate compatibility-policy choice: do not automatically equate the exact development pin with an exact runtime requirement. Set the minimum after testing the actual API surfaces Panda3D uses, and document the tested runtime range.

Implement the Minecraft 1.21.1 Fabric Renderer API v1 as a core Panda3D requirement. Panda3D is the active Fabric renderer plugin and provides the API implementation; it must not delegate rendering to Indigo or require a separate renderer implementation.

- Implement the public Renderer API v1 contract for the pinned 1.21.1 Fabric API version, including the Renderer provider, material, mesh, model, and render-facing interfaces that are part of that version.
- Translate API materials, meshes, quads, model output, and their documented properties into Panda3D's internal material and geometry representation. Preserve the API's semantic features such as blend mode, emissive behavior, diffuse/AO flags, color/quad metadata, and supported culling/model behavior.
- Keep Panda3D's internal vertex formats and GPU storage private. The API is the compatibility boundary; model authors should not need to know Panda3D's vertex layout or submission implementation.
- Register exactly one Panda3D Renderer provider through Fabric Renderer API v1. RendererAccess permits only one active Renderer plugin in a game instance.
- Declare the Fabric renderer-provider marker in fabric.mod.json:
  custom.fabric-renderer-api-v1:contains_renderer = true
  This tells Fabric to disable the default Indigo renderer when Panda3D is present. Do not attempt to register alongside Indigo or silently swallow a duplicate-registration failure.
- Detect and report a conflict with another non-default Renderer provider clearly. Multiple renderer implementations cannot own RendererAccess simultaneously.

Fabric Renderer API v1 is not optional compatibility or a later enhancement. Panda3D must support the pinned version's core API before claiming general Fabric custom-model compatibility.

### 10.2 Fabric world-render events

Preserve Fabric 1.21.1 WorldRenderEvents by invoking the actual Fabric event invokers from Panda3D's replacement flow at equivalent semantic phases. Do not merely create similarly named Panda3D callbacks and assume that satisfies Fabric compatibility.

The documented event order is:

1. START
2. AFTER_SETUP
3. BEFORE_ENTITIES
4. AFTER_ENTITIES
5. BEFORE_BLOCK_OUTLINE
6. BLOCK_OUTLINE, unless cancelled by BEFORE_BLOCK_OUTLINE
7. BEFORE_DEBUG_RENDER
8. AFTER_TRANSLUCENT
9. LAST
10. END

The bridge must preserve each event's documented meaning and cancellation behavior. In particular, all BEFORE_BLOCK_OUTLINE listeners run, and cancellation suppresses the default outline and the corresponding BLOCK_OUTLINE event. The bridge must construct a valid WorldRenderContext and preserve availability rules for its properties: frustum is null during START; matrixStack is only available at AFTER_ENTITIES and later; consumers are unavailable before BEFORE_ENTITIES and after BEFORE_DEBUG_RENDER. VertexConsumer coordinates must retain Fabric's camera-relative convention.

WorldRenderEvents are semantic compatibility hooks, not a requirement to reproduce every vanilla framebuffer implementation detail. Some mods that write directly to a vanilla framebuffer may need an adapter or may remain unsupported if Panda3D's render targets differ. Prefer supported model, render-layer, consumer, and OPE extension interfaces when they can satisfy the mod's use case.

### 10.3 HUD and screen callbacks

Preserve Fabric's HUD and screen callback lifecycle while routing supported drawing operations through Panda3D's dedicated 2D renderer.

- HudRenderCallback must retain its documented timing after the in-world HUD has been rendered and continue to receive the expected DrawContext and tick information.
- ScreenEvents before/after initialization, render, and other supported lifecycle callbacks must remain ordered and receive the expected Screen and DrawContext objects.
- DrawContext operations issued by screens, widgets, HUD callbacks, and compatible mods are translated to Panda3D 2D commands without changing screen behavior, input, focus, or widget logic.
- Preserve clipping, draw order, blending, texture/sprite lookup, glyph/text semantics, and GUI scaling.

Audit callback signatures and lifecycle behavior against the exact pinned Fabric API 0.116.18+1.21.1 artifact before finalizing Mixin targets or claiming support for every callback.

### 10.4 Other Fabric rendering integrations

Audit and adapt the 1.21.1 APIs used for dimension-specific sky/cloud/weather rendering, fluid rendering, particles, entity renderers, block-entity renderers, and custom model loading. Preserve their game-facing registration and invocation semantics when their draw operations can be translated into Panda3D's geometry/material/GUI paths.

Do not claim that every specialized renderer API is supported until it has an identified adapter and a reproducible test. Record unsupported paths explicitly in the compatibility matrix.

### 10.5 Legacy Minecraft rendering adapters

Provide thin, targeted adapters for common legacy submission and state APIs:

- BufferBuilder and BuiltBuffer.
- VertexConsumer and VertexConsumerProvider.
- BufferRenderer and VertexBuffer.
- RenderLayer material/state descriptions.
- RenderSystem and GlStateManager operations that can be represented by Panda3D.

These adapters translate supported draw data and state intent into Panda3D commands. Preserve vertex format, draw mode, material, translucency sorting, lightmap, overlay, and relevant state semantics. They are not a full emulation of every Blaze3D implementation detail and must not become a second renderer architecture.

### 10.6 Controlled direct-OpenGL extension path

Direct LWJGL/OpenGL rendering is supported only when a mod uses a documented OPE extension point and follows its external-GL contract. The callback runs on the context-owning render thread while Panda3D's context is current.

At an approved boundary Panda3D must:

1. Finish/flush pending Panda3D commands that must precede the extension.
2. Establish and document the intended render target, viewport, matrices, and baseline depth/blend/cull/scissor state for that extension point.
3. Invoke the extension callback.
4. Invalidate Panda3D's cached GL state after external code returns.
5. Rebind Panda3D's required state before subsequent core work.

Do not query, snapshot, and restore every OpenGL state variable around every extension by default; that would add broad overhead and still would not make arbitrary assumptions about vanilla framebuffers or shader programs safe. The extension contract must identify which target and outputs are valid at each insertion point. Mods are responsible for their own GL object lifetime and must not issue GL calls from arbitrary worker threads.

Direct GL calls outside a documented boundary are unsupported. A mod that changes hidden state or writes to an incompatible vanilla target is not made compatible merely because it uses LWJGL.

### 10.7 Explicit compatibility limits

The initial support policy is:

| Integration type | Policy |
|---|---|
| Fabric Renderer API v1 core contract | Mandatory, first-class support |
| Fabric WorldRenderEvents and supported HUD/Screen callbacks | Preserve documented timing, context, and cancellation semantics |
| Other official Fabric rendering APIs | Audit and adapt with explicit tests |
| Common legacy Minecraft submission/state APIs | Thin compatibility adapters for tested operations |
| Direct OpenGL/LWJGL | Supported only through documented OPE extension points and external-state invalidation |
| Competing renderer implementations | Incompatible; only one Fabric Renderer provider may be active |
| Private renderer Mixins, vanilla framebuffer assumptions, arbitrary out-of-band GL | Unsupported or best-effort; may require mod-specific compatibility work |

Full renderer replacements such as Sodium or Canvas cannot run alongside Panda3D because they compete for renderer ownership and the rendering pipeline. Shader systems such as Iris should be treated as a separate compatibility project, not assumed compatible merely because they are installed as a mod.

Maintain a reproducible compatibility test pack. Candidate coverage includes Fabric Renderer API custom models (including connected-texture/model-loader cases such as Continuity), dynamic-light integration, custom entity models (such as Entity Model Features), HUD/screen callbacks, and a small test mod that exercises the approved direct-GL boundary. These are test candidates, not current compatibility claims.

### 10.8 Compatibility invariants

- One renderer owns world rendering and the active Fabric Renderer API v1 provider.
- Fabric callbacks are invoked at most once per expected frame phase and preserve their documented order, timing, context, and cancellation semantics.
- Third-party passes may run only at predefined OPE extension points; they cannot reorder or replace core passes.
- Legacy adapters are deliberately narrow and testable.
- External GL use invalidates Panda3D's state cache before Panda3D resumes.
- Every supported integration is listed in a tested compatibility matrix; do not claim universal mod compatibility.

## 11. Performance and correctness gates

Average FPS alone is insufficient. Record at least:

- CPU frame time and render-thread submission time.
- GPU frame time and important pass timings.
- p50, p95, p99, and maximum frame time.
- Draw count, indirect draw count, state changes, program/texture binds, and batch sizes.
- Buffer upload volume, allocations, waits, fence stalls, and readbacks.
- Chunk rebuild/upload times and memory use.
- GC activity and CPU allocation rate where it affects frame pacing.

Compare Panda3D with vanilla 1.21.1 under the same world, camera path, render distance, settings, resolution, Java runtime, driver, and mod set. Test cold start/resource reload as well as steady-state play.

Correctness gates include window lifecycle, resize/HiDPI, fullscreen, focus/input, resource reload, transparency, GUI clipping/text, chunk rebuilds, entity/block-entity rendering, and clean shutdown.


## 12. Ordered Pass Executor and extension contract

Panda3D uses a **simple Ordered Pass Executor (OPE)** rather than a render graph. This is a deliberate complexity choice for the current architecture: Panda3D has selected a forward-rendering pipeline with a known frame sequence and does not need a graph compiler or automatic dependency scheduler to address a demonstrated bottleneck.

A render graph is not limited to deferred renderers; forward renderers can use one too. The decision is not based on a claim that graphs only solve deferred-rendering problems. OPE is selected because a deterministic sequence, explicit resource ownership, and a small set of controlled extension points are sufficient for the current project.

### Scheduler ownership

OPE controls the ordered Panda3D frame from frame setup and scene preparation through world rendering, post-processing/composition, GUI rendering, and the final presentation stage. Minecraft's existing Window adapter continues to own the GLFW window lifecycle and performs the actual buffer swap when invoked by the presentation stage. OPE does not create or own a second window or context.

The scheduler should remain small:

- Execute the configured core passes in a fixed, documented order.
- Skip explicitly optional passes when their prerequisites or outputs are not needed.
- Provide a frame context containing the frame's camera/scene inputs and access to renderer services.
- Expose pass-level CPU/GPU diagnostics and useful failure context.
- Keep resource creation, allocation, lifetime, and disposal in the dedicated resource systems.

A pass may have documented resource inputs, outputs, and GL-state effects for review and debugging. OPE does not build a dependency graph, topologically sort passes, infer hazards, compile a graph, or automatically alias transient resources.

### Core pass order

The initial logical order is:

1. Frame setup and frame-state reset.
2. Scene preparation: visibility, render queues, and draw data.
3. Required shadow passes.
4. Clustered-light assignment/build.
5. Opaque and cutout world rendering.
6. Translucency and applicable effects.
7. Post-processing and composition.
8. Dedicated 2D GUI/HUD rendering.
9. Presentation through the existing Window adapter.

This order is a starting contract, not a claim that every stage must execute on every frame. The world-specific work inside a stage may be split into additional core passes as needed, but the relative order remains explicit. In particular, the first clustered implementation should not add a depth-only geometry submission by default; depth acquisition and cluster construction must follow the selected algorithm and measured workload.

### Third-party extension passes

Third-party mods may register rendering work only at documented OPE extension points. Core passes remain owned by Panda3D and cannot be replaced, moved, or arbitrarily reordered by extensions.

- Extension points are predefined by Panda3D at semantically useful frame stages.
- Extensions execute in a deterministic order within each extension point (initially, registration order).
- Extensions receive a constrained render context and documented resource/state access.
- Extensions must declare or document the resources and GL state they touch, and must restore or invalidate external GL state as required by the compatibility contract.
- Extensions cannot insert a pass at an arbitrary location or change the relative order of core passes.

The exact extension-point list and public Fabric-facing registration API remain part of the detailed compatibility contract. Do not expose unrestricted scheduler internals as the initial plugin API.

### Compatibility and synchronization boundaries

The legacy BufferBuilder / RenderSystem compatibility shim remains separate from OPE's third-party pass-registration API. The shim translates common legacy draw/state operations where feasible; it does not grant arbitrary control over the core pass sequence.

OpenGL synchronization remains explicit. The pass that produces data is responsible for ensuring the correct visibility before a later pass consumes it, using a small shared synchronization helper where appropriate. OPE executes passes in the defined order but does not infer memory hazards from resource declarations. Any required memory-barrier bits must match the actual producer/consumer access types.

Do not add a full render graph, automatic pass reordering, dependency compiler, or transient-resource aliasing as speculative infrastructure. Reconsider those features only if real renderer requirements or profiling evidence show that the fixed OPE contract is no longer sufficient.


## 13. Text rendering and glyph ownership

Panda3D keeps Minecraft's font semantics and layout system while replacing the GPU-facing glyph atlas and drawing path. This avoids introducing a second font engine and preserves the behavior expected by vanilla screens and resource packs.

### Minecraft-owned responsibilities

Keep Minecraft 1.21.1's existing font/resource and text-semantics path:

- FontManager resource loading, font definitions/providers, fallback selection, active font filters, and resource-reload lifecycle.
- TextRenderer and TextHandler behavior for width measurement, line wrapping, trimming, ordered/styled text, right-to-left handling, and the existing draw traversal.
- FontStorage glyph lookup, advance/metrics, missing-glyph behavior, and the existing font-provider/rasterizer semantics where practical.
- Minecraft's formatting and style semantics: colors, bold/italic, obfuscation, underline/strikethrough, shadows, outlines, background, see-through/polygon-offset text layers, and light values.
- Resource-pack and mod-provided font providers, including bitmap, TrueType, Unihex, and fallback fonts supported by the pinned 1.21.1 implementation.

Do not add a replacement font parser, shaping engine, or general-purpose font dependency merely to draw Minecraft text.

### Panda3D-owned responsibilities

Panda3D owns the GPU-side representation and execution:

- Glyph atlas GPU textures and their allocation/lifetime.
- Uploading rasterized glyph data into Panda3D-managed texture storage.
- Glyph-atlas binding/sampling and texture-state management.
- Conversion of Minecraft's final glyph geometry/UV/style data into Panda3D's GUI/text commands.
- Batching compatible glyph draws by atlas page and render state.
- GPU resource invalidation/recreation when fonts or resource packs reload.

The atlas integration must preserve both monochrome and color glyphs. Atlas page growth, capacity, eviction/repack strategy, and upload granularity should be selected from the 1.21.1 implementation audit and measurements, not guessed now.

### Integration boundary and caution

The 1.21.1 API gives a useful starting map: TextRenderer emits glyph geometry through VertexConsumerProvider; GlyphRenderer emits the glyph quad through a VertexConsumer; FontStorage owns glyph and glyph-renderer caches plus a list of GlyphAtlasTexture instances; GlyphAtlasTexture is itself a DynamicTexture/AbstractTexture; and RenderableGlyph exposes dimensions, oversampling/color information, and an upload operation.

Therefore, do not assume that keeping FontStorage untouched automatically replaces atlas GPU ownership. Audit the exact call path from FontStorage glyph lookup through GlyphAtlasTexture allocation/upload to GlyphRenderer and the text VertexConsumer before choosing Mixins or adapters. Preserve Minecraft's glyph source/rasterizer and font-provider behavior while redirecting GPU texture creation/uploads into Panda3D's resource system. Avoid committing to private field replacements until this path is traced against the pinned Yarn 1.21.1 jar.

Keep the text path integrated with the dedicated 2D GUI pipeline. Text must preserve the matrix, z/layer, clipping, alpha, light, and ordering semantics supplied by Minecraft. OPE should see text as ordinary GUI work at the GUI stage; text does not get a separate scheduler or bypass the GUI pipeline.

### Text correctness and performance gates

Test at minimum:

- Default ASCII and common in-game strings.
- Unicode and missing-glyph fallback, including non-Latin scripts.
- Resource-pack fonts and provider types supported by 1.21.1 (bitmap, TrueType, Unihex, and fallback paths).
- Right-to-left text and Arabic shaping/mirroring behavior.
- Formatting and effects: colors, bold, italic, obfuscation, underline, strikethrough, shadows, outline, background, see-through and polygon-offset layers.
- Color glyphs and monochrome glyphs.
- Font/language/resource-pack reload, ensuring stale atlas handles are invalidated and GPU uploads occur on the context-owning thread.
- GUI clipping, scaled GUI coordinates, ordering, and text over menus/HUD/tooltips.

Measure text CPU traversal/submission time, glyph uploads, atlas memory, atlas-page switches, texture binds, draw/batch counts, and p50/p95/p99 frame times. Batch glyph quads where compatible, but do not change layout or visual semantics to chase fewer draw calls.

## 14. Language, build system, and dependency policy

Panda3D's implementation language is **Java 21**. The renderer, integration layer, Ordered Pass Executor, resource management, diagnostics, and initial tests are Java code. GLSL is used for GPU shader programs.

Do not create a custom C, C++, or Rust renderer core and do not add a project-owned JNI bridge for the initial renderer. Keep renderer execution in Minecraft's existing Java runtime and use the LWJGL OpenGL/GLFW bindings supplied by the Minecraft/Fabric environment.

### 14.1 Pinned development toolchain

The initial toolchain is:

| Component | Pinned version / policy |
|---|---|
| JDK and Gradle runtime | Eclipse Temurin JDK 21 |
| Java compilation target | Java 21 bytecode; use the Java 21 toolchain and options.release = 21 |
| Fabric Loom | 1.17.21 |
| Loom plugin ID | net.fabricmc.fabric-loom-remap (Minecraft 1.21.1 uses the remapping plugin) |
| Gradle Wrapper | 9.9.3 |
| Gradle distribution | Binary-only distribution, gradle-9.9.3-bin.zip |
| Fabric Loader development baseline | 0.20.1 |
| Fabric API development baseline | 0.116.18+1.21.1 |
| Yarn mappings | 1.21.1+build.3 |
| Gradle DSL | Groovy |
| Project layout | One Gradle project initially |

Loom 1.17.21 is selected because its stable 1.17 line is built for Java 21. Later Loom 1.18/1.19 lines are built for Java 25, so they do not fit the project's Java-21-only build runtime. Loom 1.17's published development branch uses Gradle 9.5 as its baseline. Panda3D selects Gradle 9.9.3 to use a current stable Gradle release with current security fixes while retaining Java 21 runtime support.

**First-build validation requirement:** the first CI build must verify that Loom 1.17.21 works correctly on Gradle 9.9.3 with JDK 21 for Minecraft 1.21.1, including mapped compilation and remapJar. If that exact combination fails, stop and revisit the pair with build logs; do not silently change pinned versions or move to Java 25.

The Gradle Wrapper must be committed. Use the binary-only distribution to avoid downloading the large all-distribution docs and sources. Pin the official distribution SHA-256 in gradle-wrapper.properties:

- Gradle 9.9.3 binary distribution SHA-256: 4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
- Gradle 9.9.3 wrapper JAR SHA-256: 621008afc4f5d59357fcf06ffa644dd5aade5e091bdc363742710445f73cdaf8

Use Gradle Wrapper commands in local development and CI; do not require a system-wide Gradle installation.

### 14.2 Project and build-script structure

- Keep one Gradle project and one main source set initially. Add modules only for a concrete independent build/test boundary.
- Use the Groovy Gradle DSL.
- Keep the small set of version pins in gradle.properties and build.gradle. Do not introduce a version catalog, convention-plugin build, buildSrc project, or composite build for this single-module starting point.
- Use the official remapping Loom plugin ID for Minecraft 1.21.1 or older.
- Keep Java toolchain and JavaCompile release explicitly set to 21.
- Do not enable configuration cache or other experimental Gradle performance switches until Loom integration has been verified; add them only if CI demonstrates correctness.
- Do not create sources JARs, Javadocs, shaded JARs, or redundant artifacts by default. Publish the remapped distributable mod JAR as the primary CI artifact.

### 14.3 Runtime and development dependency allowlist

Direct game/mod dependencies:

- Minecraft 1.21.1 through Loom.
- Fabric Loader 0.20.1 as the pinned development/test baseline.
- Fabric API 0.116.18+1.21.1 as the pinned development/test baseline.
- Yarn 1.21.1+build.3 as development mappings, not a runtime library.

Reuse Minecraft/Fabric-provided LWJGL, GLFW, OpenGL bindings, JOML, logging, and Mixin infrastructure. Do not add duplicate copies of these libraries or override Minecraft's native library versions without a demonstrated compatibility requirement.

Do not add a general graphics abstraction, math library, native binding, font engine, DI framework, Kotlin runtime, or third-party renderer framework. GLSL shader resources are shipped with Panda3D and do not require a shader-language runtime dependency.

Testing policy:

- Start with no additional production runtime dependencies.
- Add JUnit Jupiter only in test scope when the first unit tests require it; never bundle test libraries in the distributable mod.
- Keep integration/real-OpenGL tests separate from ordinary unit tests because a headless generic CI runner cannot prove GPU correctness.
- Pin every dependency and plugin version. No dynamic versions, latest selectors, or unattended dependency updates.

The exact minimum Fabric Loader and Fabric API versions advertised to players in fabric.mod.json are separate compatibility decisions from the pinned development versions. Set those minima only after the supported API use and compatibility matrix have been tested.

### 14.4 CI policy

Use GitHub Actions with JDK 21 (Temurin) and the committed Gradle Wrapper. CI should:

1. Compile Java 21 sources and process resources.
2. Run unit tests when present.
3. Run Loom's remapJar and verify the distributable JAR.
4. Validate fabric.mod.json and Mixin configuration.
5. Upload only the remapped distributable JAR and useful test reports.

Build CI is not a substitute for Windows/Linux OpenGL runtime testing. GPU and frame-time validation requires suitable graphics runners or manual hardware testing.

## 15. Chunk geometry ownership and meshing

Panda3D takes over chunk mesh construction as well as GPU upload and draw submission. The intended integration is a custom replacement/adapter for Minecraft 1.21.1's SectionRenderDispatcher and its meshing-worker pipeline, feeding Panda3D-owned compact mesh output directly into compact GPU vertex arenas.

Ownership boundaries:
- Minecraft remains authoritative for chunk/world data, block states, model definitions, baked-model semantics, and resource-pack content.
- Panda3D owns scheduling and execution of section mesh builds, the CPU-side mesh representation, mesh upload, arena allocation/reclamation, and chunk draw submission.
- Worker threads perform CPU-only extraction/meshing and write isolated completed results. OpenGL calls and GPU resource mutation remain on the context-owning render thread.
- Completed mesh results carry enough section/version identity to reject stale work after chunk changes, unloads, world changes, or resource reloads.
- Compact mesh layouts must preserve required vertex attributes, render-layer/material distinctions, lightmap values, tint, normals, overlay data, translucency ordering, and Fabric Renderer API v1 mesh/material semantics.
- GPU arena ranges cannot be reused until queued GPU reads have completed; use explicit fences/ring-region ownership rather than broad blocking waits.
- Multi-draw indirect is a capability fast path (4.3+); the 4.2 baseline must retain a correct submission fallback.

Do not assume the vanilla SectionRenderDispatcher can be replaced safely by changing one method. Audit its constructor/lifecycle, task priority and cancellation, worker ownership, rebuild scheduling, upload handoff, section visibility state, resource reload behavior, and shutdown. Keep Minecraft's world/chunk state authoritative and preserve compatibility with Fabric Renderer API v1 and supported world-render events. Implement in small stages with a vanilla diagnostic fallback until parity is demonstrated.

The exact Mixin boundary and worker design remain implementation research items; the ownership decision itself is settled.


## 16. Dynamic-light API and compatibility

Panda3D owns a lightweight Dynamic Light API. This is the primary interface for registering, updating, and removing dynamic light sources. The API feeds Panda3D's own light collection, cluster assignment, GPU data upload, and forward shading path; it must not expose renderer-internal GPU layouts as a public contract.

Compatibility policy:
- Provide a dedicated adapter for LambDynamicLights.
- Provide a dedicated adapter for RyoamicLights.
- Do not attempt blanket compatibility with every historical dynamic-light mod.
- Additional integrations require explicit demand, an API audit, and a dedicated adapter rather than expanding the core API around legacy assumptions.
- Vanilla sky/block lighting and lightmap semantics remain intact. Dynamic lights add illumination; they do not replace vanilla light propagation or trigger chunk remeshing.
- Dynamic shadows remain a separate optional feature and are not implied by registering a dynamic light.

Keep the native API small and lifecycle-safe. Define registration/update/removal semantics, source identity, world/dimension lifetime, and invalidation on entity/source removal or world changes before implementation. Compatibility adapters translate external mod light descriptions into Panda3D-owned light data; they do not let external mods own cluster buffers or the renderer's GPU representation.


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


## Lifecycle and resource ownership audit — D-027

Panda3D uses four explicit resource scopes. The resource manager tracks ownership and cleanup, but does not become a monolithic owner of every subsystem.

| Scope | Owns | Lifetime and cleanup |
| --- | --- | --- |
| Context | Detected GL capabilities, context-bound state cache, debug callback, context-specific function availability | Created only after Minecraft has created its OpenGL context; released before that context is destroyed. |
| Renderer | Shared shader programs, renderer-wide buffers, pipeline objects, shared GPU arenas and other context-dependent renderer infrastructure | Created during Panda3D initialization; survives world changes; destroyed during renderer shutdown while the context is still valid. |
| World | Chunk mesh allocations, world-specific visibility/lighting data, world-scoped GPU and CPU structures | Created when a world is attached; invalidated and released on world/dimension transition or unload, with GPU completion respected. |
| Reload | Replacement textures, shader variants, font atlases, model/material resources and other reload-generated assets | Temporary staging scope. Build replacements without exposing partial state, atomically commit at a safe render-thread boundary, then retire old resources after their last GPU use completes. |

### Ownership invariants

1. Every resource has exactly one authoritative owner and one defined destruction path. Borrowers may reference resources but may not independently destroy them.
2. The manager records scope, dependencies, and cleanup ordering; subsystem-specific code remains responsible for resource creation and domain behavior.
3. All OpenGL resource creation, mutation, and destruction occurs on the thread owning the active context. Worker threads produce CPU-side data only.
4. Panda3D does not create, destroy, replace, or own Minecraft's GLFW window, and does not call glfwTerminate.
5. Context-scoped resources are destroyed before context teardown. Renderer shutdown must finish while Minecraft's context is current.
6. World transitions invalidate pending mesh jobs and stale world handles before releasing world resources. GPU allocations are not recycled until their last submitted use has completed.
7. Reload staging is isolated from live resources. On success, publish the new generation atomically; on failure, retain the old generation. Retire old GPU objects only after safe completion.
8. Shutdown is idempotent. Stop accepting work, cancel/invalidate pending tasks, join or otherwise safely quiesce workers, drain required render-thread cleanup, destroy renderer/context resources in dependency order, then allow Minecraft to tear down its context/window.
9. Cleanup must be safe when initialization fails partway through. Each successfully created resource must be registered immediately with its owner so partial initialization can unwind safely.

### Lifecycle sequence to audit and implement

Minecraft creates its window and GL context → Panda3D detects capabilities and initializes context/renderer scopes → world attach creates World scope → OPE renders → reload stages and commits replacement assets → world detach invalidates jobs and retires world resources → renderer shutdown drains workers and GPU work → Panda3D releases its context-dependent resources → Minecraft destroys its context/window.

The sequence must also handle repeated world changes, failed reloads, failed partial initialization, device/context loss where recoverable, and shutdown while a world is active. Do not assume context loss is recoverable unless the actual Minecraft/GLFW lifecycle supports recreating the renderer cleanly.


## Transactional resource reloads — D-028

A resource reload is an all-or-nothing transaction. The currently published generation remains live and usable while a candidate generation is constructed and validated in isolation.

1. Capture the reload inputs/resource-pack generation needed for a consistent candidate.
2. Build replacement CPU-side data and GPU resources under a candidate Reload scope. Do not mutate or destroy the published generation.
3. Validate required resources and dependencies. Optional resources may follow explicitly defined fallback rules, but a required-resource failure aborts the transaction.
4. If candidate construction or validation fails, destroy candidate-owned resources safely, retain the currently published generation unchanged, and report a useful error with the failing resource/stage and cause.
5. If validation succeeds, enqueue publication for a safe render-thread frame boundary. OPE observes one coherent generation for the entire frame; it must never mix resources from the old and new generations within a frame.
6. Atomically publish the candidate as the active generation. The former generation becomes retired, not immediately destroyed.
7. Keep the retired generation alive until all submitted GPU work that could reference it has completed. Use appropriate fences/reference tracking; do not block the render thread unnecessarily.
8. Destroy the retired generation through its owning resource scope after safe completion.

The transaction must preserve the old generation on failures at every stage, including shader compilation/linking, texture upload, font/glyph atlas creation, model/material preparation, and GPU allocation. A failed reload must not disable Panda3D or force a vanilla renderer fallback when the old generation remains valid. Report failures through logs/diagnostics without repeatedly spamming the same error each frame.

A candidate generation must own every resource it creates, including partial construction. Cleanup of an aborted candidate must be safe and context-correct. Publication and retirement are render-thread coordinated. Resource generation IDs should be available for diagnostics and stale-work rejection, but avoid exposing internal GPU handles as public API.


## Fence-guarded deferred GPU resource retirement — D-029

Panda3D uses a central deferred GPU resource retirement queue as the standard mechanism for GPU allocations whose final submitted use may still be in flight. Retirement is distinct from immediate destruction.

Lifecycle:
1. Mark a resource/allocation as retired and prevent new command submission from acquiring it.
2. Associate it with a fence placed after its final GPU use on the context-owning render thread.
3. Keep the resource allocated and unavailable for reuse while the fence is unsignaled.
4. Poll pending fences opportunistically during later frames using non-blocking checks. A timeout means not ready; it is not an error and must not stall the frame.
5. Once signaled, perform the resource's destruction or arena-range reclamation on the render thread through its owning resource scope.

Implementation constraints:
- Prefer batching multiple retirements behind a shared fence for a completed submission/frame boundary instead of creating one sync object per resource. Keep enough ordering metadata to prove that the fence follows every final use represented by that retirement batch.
- Use OpenGL sync objects available to the supported GL baseline; validate exact function availability through context capability detection.
- Never recycle chunk arena ranges, overwrite backing storage, or destroy generation-owned GPU objects merely because CPU-side references disappeared. GPU completion is required.
- Fence ownership and deletion must be explicit. Delete sync objects after completion and queue processing; handle failed fence creation/wait status as a reported synchronization failure, never as permission to free memory.
- Keep the queue bounded and observable. Track pending retirement count/bytes, oldest age, fence poll outcomes, and shutdown drain duration to diagnose leaks or excessive GPU lag.
- Avoid a blocking wait in the normal frame loop. Shutdown is a special lifecycle phase: stop new submissions, quiesce workers, ensure all prior GPU work is complete while the context is current, then drain the queue. Any blocking shutdown strategy must be isolated to teardown and justified; do not silently turn ordinary retirement into glFinish.
- If the GL context is lost or unavailable, do not issue GL deletion calls against an invalid context. Follow a documented context-loss teardown path and report resources that could not be explicitly released; do not pretend the queue drained normally.

Applies to chunk vertex arenas, retired reload generations, textures, buffers, shader/program objects, and other context-owned GPU allocations. CPU-only resources follow their ordinary owning-scope lifetime and do not need GPU fences.


## Generation-tagged meshing jobs — D-030

Every chunk meshing job and its result carries an immutable world-generation identifier, in addition to any section/rebuild revision needed to distinguish successive rebuilds of the same section. The active world generation is advanced or invalidated on world unload, world replacement, and other transitions that make prior world work obsolete.

Job lifecycle:
1. Capture the active world-generation ID and section/rebuild revision when scheduling the job.
2. Queued jobs from invalidated generations are cancelled before execution where possible.
3. Running workers perform CPU-only meshing and periodically check a cooperative cancellation/validity token at safe boundaries (for example between model/section batches and before publishing the completed result). Do not forcibly interrupt a worker in the middle of unsafe state mutation.
4. On completion, validate both the world-generation ID and section/rebuild revision before placing the result on the upload queue.
5. Validate again on the render thread immediately before upload/publication; reject and release CPU-side data for any stale result.
6. Only current, valid results may allocate/update GPU arena ranges. All GL calls and GPU uploads remain on the context-owning render thread.

Invariants:
- Workers never read mutable world state without the required snapshot/ownership guarantees. Capture immutable inputs or use the supported Minecraft world/model access path; do not assume arbitrary world access is thread-safe.
- Generation IDs must not be reused in a way that allows an old result to appear current (use a sufficiently wide monotonic counter or an equivalent non-repeating token for the process lifetime).
- A section rebuild revision prevents an older job for the same section from overwriting a newer result within the same world generation.
- Cancellation is an optimization; stale-result validation is the correctness boundary. Even if cancellation arrives too late or a worker finishes, its result must still be rejected.
- Rejected CPU results and their temporary allocations are released through ordinary CPU ownership. They must not create GPU allocations.
- Shutdown stops scheduling, invalidates outstanding generations, cancels queued work, cooperatively quiesces running workers, then drains render-thread cleanup before renderer/context teardown.
- Job scheduling, priority, and cancellation must not compromise deterministic publication rules or the OPE's render-thread ownership.

This model applies to chunk meshing and any future asynchronous world-derived CPU tasks. It complements D-027 lifecycle ownership and D-029 fence-guarded GPU retirement: generation validation prevents obsolete work from becoming live, while GPU fences protect resources already submitted to the GPU.


## Bounded priority meshing scheduler — D-031

Panda3D uses a bounded pool of long-lived meshing workers. The scheduler owns a bounded pending-job queue and dispatches work according to relevance and urgency. It never creates a thread per section or per job.

Priority policy:
- Highest priority: visible sections near the camera, including urgent rebuilds that affect currently visible geometry.
- High priority: nearby sections likely to enter the view soon, and visible sections requiring refresh.
- Normal priority: other nearby or loaded sections with useful near-term relevance.
- Low priority: distant or currently irrelevant sections.

Priority is based on current camera/world relevance and job urgency, not a permanent ordering. Re-evaluate queued priorities when useful camera/visibility information changes; avoid expensive full-queue recomputation every frame. Apply priority aging or an equivalent fairness policy so low-priority work eventually progresses when the system remains loaded. Cancellation and generation/revision validation from D-030 take precedence over priority: obsolete jobs must not consume worker time or be published.

Queue and worker constraints:
- Worker count is bounded and configurable, with a conservative default. Derive sensible defaults from available processors only after accounting for the render thread and other Minecraft workload; do not assume every logical CPU should become a meshing worker.
- Pending queue capacity is bounded. Define backpressure behavior rather than allowing unbounded memory growth under rapid movement or rebuild bursts.
- Coalesce superseded pending jobs for the same section so only the newest valid revision remains queued where possible. Cancel/remove obsolete queued jobs promptly.
- When capacity is reached, preserve higher-value work and reject, defer, or replace lower-priority work according to an explicit policy; never silently drop a required current visible rebuild without ensuring it can be rescheduled.
- Workers are long-lived and consume CPU-only tasks. They never issue GL calls or upload GPU resources.
- Keep scheduling overhead low: use an appropriate priority queue/bucketed queue and avoid per-frame sorting of all pending jobs.
- Expose metrics for active workers, queue depth/capacity, jobs by priority, cancellations, coalescing, queue wait time, execution time, and starvation/aging behavior.
- Keep the worker pool configurable for testing and constrained systems. Benchmark worker counts and priority policies against CPU contention, frame-time percentiles, chunk update latency, and memory pressure.

The scheduler integrates with D-030 generation/revision validation and D-029 deferred GPU retirement. It does not change the rule that all GPU uploads and GL operations occur on the context-owning render thread.


## Batched asynchronous chunk upload pipeline — D-032

Meshing and GPU upload are separate stages. Bounded CPU-only workers produce compact Panda3D mesh results and publish them into a bounded, priority-aware upload queue. They never call OpenGL, allocate GPU arena ranges, or mutate renderer-owned GPU resources.

The render thread is the sole upload executor because it owns the active OpenGL context. At a controlled point in the frame, it drains eligible work in batches, grouping compatible mesh uploads to reduce driver/API call overhead. Draining is constrained by configurable per-frame byte and/or time budgets so a burst of completed chunk builds cannot consume an unbounded portion of a frame. The budget and batch size are tunable and must be measured; do not assume one fixed value is optimal for every device.

Before queue insertion and again immediately before upload, validate each result's world-generation ID and per-section rebuild revision from D-030. Coalesce superseded pending uploads for the same section where possible. Bound both queued item count and retained CPU bytes. When saturated, preserve urgent visible work, defer or replace lower-priority work under an explicit policy, and use fairness/aging to avoid starving distant work indefinitely. Rejected/stale results release their CPU-side storage without creating GPU allocations.

Upload batching must preserve mesh/material/render-layer boundaries, vertex formats, offsets, and ordering requirements. Compatible data may share staging/submission operations, but unrelated sections must remain independently addressable for rebuild and retirement. The upload path writes into Panda3D-owned compact GPU vertex arenas; it does not publish a section as drawable until its upload metadata and allocations are valid.

Keep a correct OpenGL 4.2 path. Newer mechanisms such as persistent mapped staging/ring buffers are capability-gated and require explicit range ownership and synchronization. Do not assume persistent mapping or a particular extension is universally available. Avoid glFinish and normal-frame blocking waits. Upload submission is not proof that the GPU has finished reading the destination: D-029 fences still govern later arena-range reuse and resource retirement after final draw use.

Instrument queue depth and retained bytes, batch count/size, upload bytes and CPU submission time, per-frame budget usage/overruns, queue wait time, stale/coalesced/rejected work, and visible-section upload latency. Benchmark p50/p95/p99/max frame times and GPU/CPU behavior under chunk rebuild bursts, rapid movement, resource reload, and constrained memory. This is a planned architecture, not an implemented subsystem.


## Suballocated GPU vertex arenas — D-033

Panda3D stores chunk vertex data in large GPU backing buffers (arenas) and suballocates independently managed ranges to chunk sections and their relevant mesh/material partitions. A section owns allocation handles and metadata, not a dedicated OpenGL buffer object. This reduces per-section object management and enables batched upload and draw submission while retaining independent rebuild and retirement.

Allocation and publication:
1. Calculate required byte capacity and alignment for each mesh partition using its actual vertex format and draw requirements.
2. Reserve a suitable free range in the appropriate arena. Allocation metadata records arena identity, offset, size/capacity, alignment, and section/world generation/revision ownership.
3. Upload new geometry into the reserved range through D-032. Do not overwrite the section's currently published range while it may still be read by queued/in-flight GPU work.
4. Publish the new allocation set atomically on the render thread only after all required uploads and metadata are valid. A partial upload failure must leave the prior drawable allocation intact and safely retire/discard candidate ranges.
5. Mark replaced ranges retired and return them to the free allocator only after D-029 fences covering their final GPU use signal.

Allocator policy must handle variable mesh sizes, alignment, fragmentation, coalescing adjacent free ranges, and allocation failure. Begin with the simplest measurable free-range allocator that meets requirements; do not introduce a complex buddy/slab/hybrid allocator without benchmark evidence. Keep allocator metadata CPU-side and explicit. Avoid moving live GPU allocations merely to compact an arena unless a separately designed, fence-safe relocation path proves worthwhile.

Arena growth must not invalidate existing allocations or draw references. Prefer adding a new backing arena (or a new capacity generation) and route new allocations there while old allocations remain valid; retire old backing storage only when all ranges and GPU uses are gone. Define a bounded memory policy and explicit behavior when growth reaches its budget: defer/reject lower-priority uploads, reclaim signaled retired ranges, or safely fall back/defer work rather than overwrite live ranges. Do not assume buffer reallocation preserves contents or handles.

Keep GL allocation, upload, and destruction on the context-owning render thread. Meshing workers only produce CPU data. Use the correct OpenGL 4.2 storage/update path; persistent mapping and newer storage flags are optional capability-gated optimizations with explicit range ownership and synchronization. Arena suballocation is independent of the draw submission tier: MDI is used where supported, with a correct 4.2 fallback.

Instrument live/retired/free bytes, allocation count and size distribution, high-water marks, fragmentation, failed allocations, arena growth, bytes uploaded, and fence-delayed reclamation. Stress variable-sized rebuilds, rapid camera movement, repeated reloads, world switches, and memory pressure. This is an accepted architecture, not an implemented allocator.


## Packed chunk vertex format — D-034

Panda3D owns the chunk vertex representation. The canonical vertex stride is exactly **20 bytes (5 × 32-bit unsigned words)**. This compact fixed-width representation is used consistently by CPU-side mesh output, D-032 upload batching, D-033 arena allocations, GL vertex input declarations, and shader-side decoding. Do not inherit a larger vanilla/intermediate vertex structure as the GPU storage format merely for convenience.

The five words are an explicit packed schema, not five unspecified generic attributes. Before implementation, define and version the bit allocation for every field, including signedness, quantization, valid range, precision/error bounds, and any reserved bits. The schema must encode the semantics required by supported Minecraft/Fabric rendering: position, texture coordinates, block/sky light, color/tint, normal, and material/render distinctions as required by the selected pipeline. If all semantics cannot fit within 160 bits at acceptable precision, surface that as a design/measurement issue rather than silently dropping or corrupting data; any format revision requires an explicit decision and compatibility tests.

Specify the GL input contract for every word/field: integer versus floating-point attribute path, component width, normalization behavior, offsets, stride, and shader unpack operations. Integer bitfields should use integer attribute semantics where appropriate; do not rely on implicit conversion or platform-dependent struct packing. Define byte order and CPU packing explicitly. Keep one authoritative schema/definition to prevent CPU writer, upload code, VAO setup, and GLSL decoders from drifting apart. Shader decode must be deterministic on the OpenGL 4.2 baseline.

Add CPU unit tests for pack/unpack round trips, boundary values, negative positions/normals where applicable, UV extremes, light/tint values, reserved bits, and quantization error. Add GPU validation for actual GL attribute interpretation and rendered parity across GL 4.2 and newer paths. Benchmark the 20-byte stride against the bandwidth, decode cost, and frame-time behavior; the accepted stride is fixed, while the precise bit allocation is a required pre-implementation specification. This is an accepted format decision, not an implemented format.


## GPU-side material table — D-035

Panda3D owns a GPU-side material table addressed by compact **16-bit unsigned material IDs**. Store material properties once in the table instead of duplicating full material data in every vertex. Where a mesh/vertex needs an explicit material reference, pack the uint16 ID into the existing D-034 five-word/20-byte vertex schema. Do not add a sixth word or increase the accepted vertex stride to carry material identity; define the exact bit allocation with D-034's still-pending schema specification. If material identity is uniform for a whole mesh partition, a draw/partition-level ID may be used where it preserves batching and rendering semantics.

On OpenGL 4.3 and newer, the primary table storage/access path is an SSBO with a documented, explicitly laid-out record schema (for example, std430 where appropriate). OpenGL 4.2 does **not** provide core SSBO support: the mandatory baseline must use a separately implemented and tested compatible representation, with a texture buffer object as the preferred initial fallback. Do not attempt to use SSBO bindings or shader storage blocks on 4.2. Keep the logical material schema and ID semantics identical across both paths so shader variants produce equivalent output. UBO or other alternatives should only replace the texture-buffer fallback if measured limits/performance justify it and capacity constraints are explicit.

Define the material record fields only after auditing required render semantics: texture/sprite references, sampler or atlas selection, render-layer/blend/depth/cull behavior, emissive and lighting flags, tint/opacity, and any shader parameters. Keep per-draw pipeline state that cannot safely vary inside a batch distinct from table-driven material parameters. Material identity is not automatically equivalent to a unique draw call; batch only materials compatible with the active pipeline and ordering constraints, especially for translucency.

The uint16 ID space is finite. Specify reserved/sentinel IDs, allocation and exhaustion behavior, bounds validation, and safe ID reuse. IDs must not be reassigned while queued CPU mesh results, published section geometry, in-flight draws, or deferred GPU work can still reference the old meaning. Tie material-table generations/updates to D-028 transactional reloads and D-029 fence-guarded retirement. Publish table changes coherently at a frame boundary; do not expose partially written records to draws. Define how stale mesh results are rejected if their material-table/resource generation no longer matches.

Instrument table capacity/occupancy, ID allocation/reuse, update bytes/time, lookup/decode cost, material changes per batch, and fallback behavior. Test table updates during reload, ID exhaustion/reuse, stale meshes, GL 4.2 texture-buffer parity, GL 4.3+ SSBO parity, custom Fabric materials, emissive/cutout/translucent cases, and large material counts. This is an accepted architecture, not an implemented material system.
