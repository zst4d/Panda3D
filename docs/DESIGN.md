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

The goal is to preserve Minecraft/Fabric-facing semantics where practical, not to promise perfect compatibility with every mod.

The primary fast paths should intercept high-level Minecraft entry points: **LevelRenderer** for world-render orchestration and **DrawContext** for GUI drawing (the Yarn 1.21.1 name; do not substitute the Mojang-mapped `GuiGraphics` name when writing Yarn Mixins).

Keep a thin compatibility shim over **BufferBuilder** and **RenderSystem** so third-party mods using familiar legacy submission/state entry points have a translation path into Panda3D where feasible. Also adapt RenderLayer material/state descriptions, buffer upload/draw entry points, framebuffer/shader wrappers, and relevant Fabric callbacks. The shim is a compatibility boundary, not a promise that arbitrary direct OpenGL calls or every private renderer modification will work.

WorldRenderEvents are useful semantic extension points, but they are not a renderer replacement API. If Panda3D bypasses parts of the vanilla WorldRenderer flow, it should deliberately preserve or re-dispatch relevant Fabric events at equivalent phases where possible.

Mods that directly mutate GL state, replace private render methods, assume a vanilla vertex-buffer implementation, or depend on a specific shader pipeline may require compatibility work. Maintain a tested compatibility matrix; do not silently claim that all rendering mods are supported.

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
