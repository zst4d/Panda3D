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
- Fabric mod platform.
- GLFW windowing backend.
- OpenGL renderer written from scratch.
- Hybrid Forward+ rendering architecture.
- Tiled versus clustered light assignment remains undecided.
- OpenGL baseline is still undecided between 4.2 and 4.3.
- The renderer should detect optional 4.4–4.6 core features and supported extensions at runtime.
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

- OpenGL 4.3 makes compute shaders, SSBOs, and multi-draw indirect core features. This is the cleanest baseline for GPU-built Forward+ light lists and indirect submission.
- OpenGL 4.2 can be a wider compatibility floor, but it requires correct fallback paths for compute/SSBO/MDI functionality.
- Persistent mapped storage is core in 4.4 or available through ARB_buffer_storage; it still needs careful range management and fences.
- DSA is core in 4.5.
- Shader draw parameters are core in 4.6.
- Bindless textures remain optional extension functionality and must never be assumed.
- macOS's documented OpenGL maximum is 4.1, so a 4.2/4.3 minimum excludes macOS OpenGL support. Apple has deprecated OpenGL; GLFW's current platform notes also warn that its macOS implementation is poorly maintained and not fully thread-safe. Explicitly decide whether macOS is out of scope.
- Detect capabilities using actual context version, extension advertisement, callable function pointers, and required limits.

## Current phase and next decisions

**Current phase: Phase 0 — Brainstorming and research.**

Open questions:
1. OpenGL 4.2 minimum with fallback paths, or 4.3 minimum?
2. Tiled or clustered Forward+?
3. Should Panda3D adopt Minecraft's existing GLFW window handle first?
4. Which Minecraft render call paths should be intercepted initially?
5. What compatibility promises should be made for Fabric renderer APIs and mods issuing direct GL calls?
6. Which text layout/glyph infrastructure should remain Minecraft-owned initially?
7. What language/build/dependency policy should be locked before implementation?

The first coding milestone should not start until the required Phase 0 decisions and test hardware are clear.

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
