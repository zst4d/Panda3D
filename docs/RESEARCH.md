# Panda3D — Research Notes

**Research snapshot:** 2026-12-04  
**Target under investigation:** Minecraft Java 1.21.1 + Fabric  
**Purpose:** keep version-specific facts, architectural implications, and primary references together.

This is an initial research pass, not a substitute for decompiling the exact target client and tracing runtime call paths before implementation. All Minecraft API references below are for Yarn 1.21.1+build.3 unless otherwise noted.

## 1. Important 1.21.1 rendering boundaries

### 1.1 Blaze3D packages

The Yarn 1.21.1 API overview lists **com.mojang.blaze3d.platform** and **com.mojang.blaze3d.systems** as the Blaze3D packages in this target's mapped API index.

Relevant mapped classes include:

- **RenderSystem** in **com.mojang.blaze3d.systems**.
- **GlStateManager**, **GlConst**, **GlDebugInfo**, **GLX**, and **TextureUtil** in **com.mojang.blaze3d.platform**.

RenderSystem is not merely a bag of GL wrappers. Its mapped API includes global matrices and shader state, a render-call recording queue, render-thread initialization/assertions, state setup, and render-call submission. Panda3D must account for these scheduling and state expectations rather than replacing only individual GL functions.

GlStateManager wraps and tracks OpenGL state such as blend, cull, depth, scissor, stencil, polygon offset, texture and viewport state. A new renderer needs one coherent state owner and an explicit external-state invalidation strategy.

References:
- [Yarn 1.21.1 package overview](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/index.html)
- [RenderSystem Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/com/mojang/blaze3d/systems/RenderSystem.html)
- [GlStateManager Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/com/mojang/blaze3d/platform/GlStateManager.html)

### 1.2 Window and context path

Keep Minecraft 1.21.1's existing `Window` lifecycle. Mixin the existing call site that invokes `glfwCreateWindow` to set context hints and negotiate 4.5 Core → 4.3 Core → 4.2 Core. Do not create a second window or replace Minecraft's callbacks and lifecycle.

The target's window class is **net.minecraft.client.util.Window**, outside the Blaze3D packages. Its mapped fields include a GLFW window handle, GLFW error callback, a Minecraft WindowEventHandler, fullscreen state/video mode, and separate framebuffer width/height. It exposes swapBuffers().

This establishes that "replace Blaze3D" needs a broader client presentation integration: the GLFW-backed Window and its callbacks/presentation path are Minecraft client code that Panda3D must also take over or adapt.

GLFW documents that its window object encapsulates both the top-level window and its OpenGL context. The same context can be current on only one thread at a time. Window size is expressed in screen coordinates, while framebuffer size is in pixels; the latter is the value for glViewport and other pixel-based rendering.

References:
- [Minecraft 1.21.1 Window Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/util/Window.html)
- [GLFW 3.4 Window guide](https://www.glfw.org/docs/3.4/window_guide.html)
- [GLFW context guide](https://www.glfw.org/docs/latest/context_guide.html)
- [GLFW introduction and coordinate systems](https://www.glfw.org/docs/3.4/intro_guide.html)

### 1.3 GPU-facing Minecraft client wrappers

The 1.21.1 **net.minecraft.client.gl** package contains the game-side wrappers used around OpenGL objects:

- **Framebuffer** has framebuffer, color/depth attachment, texture-size, and viewport fields, plus resize and bind/read/write operations.
- **VertexBuffer** is documented as a wrapper around VBO, EBO, and VAO storage. Its upload method transfers a BuiltBuffer to the GPU.
- The package also includes **ShaderProgram**, **GlProgramManager**, **GlUniform**, **GlTimer**, and related shader/framebuffer helpers.

These are not in the 1.21.1 Blaze3D platform package, but they are part of the client GPU path and must be considered in a full replacement.

References:
- [net.minecraft.client.gl package summary](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/gl/package-summary.html)
- [Framebuffer Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/gl/Framebuffer.html)
- [VertexBuffer Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/gl/VertexBuffer.html)

### 1.4 Geometry, render layers, and world orchestration

Use `LevelRenderer` as the high-level world-render interception surface. Keep a thin compatibility shim around `BufferBuilder` and `RenderSystem` so common third-party mod submission paths can be translated into Panda3D commands where feasible.

The Minecraft 1.21.1 client render package contains several important seams:

- **BufferBuilder** produces vertex data and can sort quad primitives by camera distance for translucent rendering.
- **BufferRenderer** draws the resulting **BuiltBuffer**; its global-program path uses the shader selected by RenderSystem.
- **RenderLayer** describes the vertex format, draw mode, shader, texture, uniforms, and GL state required for a draw, then resets state after drawing.
- **WorldRenderer** owns substantial world-render orchestration, including terrain setup, built chunk state, a block-entity render dispatcher, frustum state, and a render method.
- **LightmapTextureManager** maintains the 16×16 RGBA lightmap for sky/block light combinations.

The practical implication is that Minecraft already has game-aware render semantics. Panda3D should translate those semantics into its own pipeline/material/batch model, rather than throwing away the meaning of render layers, vertex formats, translucency sorting, or Minecraft's lightmap.

Candidate early adapter surfaces are BuiltBuffer/BufferRenderer/VertexBuffer for GPU submission, and RenderLayer for translating material and state requirements. These are candidates, not committed Mixin targets; the exact call graph and third-party injection patterns still need an audit.

References:
- [BufferBuilder Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/render/BufferBuilder.html)
- [BufferRenderer Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/render/BufferRenderer.html)
- [RenderLayer Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/render/RenderLayer.html)
- [WorldRenderer Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/render/WorldRenderer.html)
- [LightmapTextureManager Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/render/LightmapTextureManager.html)

### 1.5 GUI and HUD boundary

Use Yarn 1.21.1's `DrawContext` entry points for GUI fast paths. `GuiGraphics` is the Mojang-mapped name from other mapping contexts and must not be copied into Yarn-targeted Mixins.

**DrawContext** is Minecraft's high-level drawing interface. Its mapped methods include fills, gradients, textured GUI sprites, and text drawing. **InGameHud** renders HUD elements using a DrawContext and the frame's tick counter.

This supports a useful separation: leave screen/widget/HUD behavior and text layout in Minecraft initially, but route the drawing operations through Panda3D's dedicated 2D renderer. The renderer must preserve clipping, z/layer order, blending, atlas sampling, glyphs, item rendering, and specialized GUI drawables.

References:
- [DrawContext Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/gui/DrawContext.html)
- [InGameHud Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/gui/hud/InGameHud.html)

### 1.6 Fabric rendering events

Fabric documents **WorldRenderEvents** as events invoked during **WorldRenderer.render**, with ordered phases such as START, AFTER_SETUP, BEFORE_ENTITIES, AFTER_ENTITIES, BEFORE_DEBUG_RENDER, AFTER_TRANSLUCENT, LAST, and END.

These events are integration hooks, not a low-level rendering backend. If Panda3D replaces or bypasses parts of vanilla WorldRenderer, it should preserve equivalent event semantics or re-dispatch relevant callbacks deliberately. The 1.21.1 API documentation explicitly notes that large-scale renderers may preserve compatibility by calling event invokers that their replacement flow would otherwise break. The events are also documented as independent of the Fabric Rendering API and Indigo. Simply relying on WorldRenderEvents will not replace Blaze3D or the Minecraft GPU path.

References:
- [Fabric 1.21.1 rendering HUD guide](https://github.com/FabricMC/fabric-docs/blob/main/versions/1.21.1/develop/rendering/hud.md)
- [Fabric WorldRenderEvents API](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/client/rendering/v1/WorldRenderEvents.html)

### 1.7 Avoid cross-version API contamination

The later Yarn 1.21.11 API index includes additional Blaze3D packages such as buffers, OpenGL, pipeline, shaders, textures, and newer GPU-device/command abstractions. Those later APIs should not be assumed to exist in 1.21.1. Keep implementation research pinned to 1.21.1 and inspect the actual target jar when needed.

Reference for comparison only:
- [Yarn 1.21.11 API overview](https://maven.fabricmc.net/docs/yarn-1.21.11%2Bbuild.3/index.html)

## 2. OpenGL capability findings

The Khronos OpenGL Registry is the primary source for core specifications and extension specifications. Runtime code should detect the actual current context, advertised extensions, function entry points, and limits.

References:
- [Khronos OpenGL Registry](https://registry.khronos.org/OpenGL/index_gl.php)
- [Khronos OpenGL 4.6 specification and older specifications](https://registry.khronos.org/OpenGL/specs/)
- [Khronos extension registry](https://registry.khronos.org/OpenGL/extensions/)

### 2.1 OpenGL 4.2 versus 4.3

Panda3D's hard minimum is OpenGL 4.2 Core. At context creation, request 4.5 Core first, then 4.3 Core, then 4.2 Core. The preferred tier is 4.5; 4.3 is the recommended fallback because compute shaders, SSBOs, and multi-draw indirect are core there. The 4.2 tier must remain correct without those core features and therefore needs alternate light-list and submission paths.

OpenGL 4.5 adds core Direct State Access (DSA), the preferred resource-management path when available. Do not claim DSA alone guarantees higher frame rates; its value is reduced binding/state-management friction and a cleaner implementation surface. Runtime capability detection must still verify the actual context, extensions, entry points, and limits.

References:
- [Khronos: OpenGL 4.3 specification announcement](https://www.khronos.org/news/press/khronos-releases-opengl-4.3-specification-with-major-enhancements)
- [OpenGL compute shader guide](https://wikis.khronos.org/opengl/Compute_Shader)
- [OpenGL SSBO guide](https://wikis.khronos.org/opengl/Shader_Storage_Buffer_Object)
- [Multi-draw indirect reference](https://wikis.khronos.org/opengl/GLAPI/glMultiDrawElementsIndirect)

### 2.2 Advanced capability map

| Functionality | Core promotion / extension | Notes for Panda3D |
|---|---|---|
| Multi-draw indirect | OpenGL 4.3 / ARB_multi_draw_indirect | Useful for batches of compatible commands; not a magic replacement for material/state grouping |
| Compute shaders | OpenGL 4.3 / ARB_compute_shader | Candidate GPU path for tile/cluster light assignment |
| SSBOs | OpenGL 4.3 / ARB_shader_storage_buffer_object | Candidate storage for lights, indices, and draw metadata |
| Persistent buffer storage | OpenGL 4.4 / ARB_buffer_storage | Requires explicit range ownership, visibility handling, and fences |
| Direct State Access | OpenGL 4.5 / ARB_direct_state_access | Reduces bind-to-edit state coupling; benchmark real impact |
| Shader draw parameters | OpenGL 4.6 / ARB_shader_draw_parameters | Can expose draw ID/base parameters to shaders |
| Bindless textures | ARB_bindless_texture | Optional extension; not an OpenGL 4.6 core feature and not uniformly available |

References:
- [OpenGL indirect drawing](https://wikis.khronos.org/opengl/Vertex_Rendering)
- [OpenGL buffer streaming and persistent mapping](https://wikis.khronos.org/opengl/Buffer_Object_Streaming)
- [OpenGL buffer object / persistent mapping](https://wikis.khronos.org/opengl/Buffer_Object)
- [Direct State Access](https://wikis.khronos.org/opengl/Direct_State_Access)
- [Bindless textures](https://wikis.khronos.org/opengl/Bindless_Texture)
- [Shader draw built-in variables](https://wikis.khronos.org/opengl/Built-in_Variable_%28GLSL%29)

### 2.3 Persistent mapping is not synchronization-free

The OpenGL wiki's buffer-streaming guidance explains that persistent mapping avoids repeated map/unmap operations, but makes the application responsible for synchronizing CPU writes and GPU reads/writes. A ring with multiple regions and per-region fences is a common pattern. Non-coherent mappings need explicit flushes; coherent visibility does not make overlapping CPU/GPU access safe.

Panda3D should:
- Keep a persistent mapped path optional behind buffer-storage support.
- Track each subrange's in-flight use.
- Fence submitted work before a range can be overwritten.
- Preserve a fallback upload path such as orphaning/range mapping plus synchronization.
- Measure wait time and driver behavior on each supported class of GPU.

Reference:
- [OpenGL Wiki: Buffer Object Streaming](https://wikis.khronos.org/opengl/Buffer_Object_Streaming)

### 2.4 Bindless textures need special caution

The OpenGL wiki describes bindless texture handles as a way to reference textures in shaders without repeatedly binding them through context state. However, bindless texture is an optional extension, not core OpenGL functionality. The wiki also notes that texture/sampler state becomes immutable after handles are created and that incorrect handle use can have severe consequences.

Use texture atlases/arrays and ordinary sampler binding as the portable path. Treat bindless as an opt-in capability to benchmark, not a required baseline.

Reference:
- [OpenGL Wiki: Bindless Texture](https://wikis.khronos.org/opengl/Bindless_Texture)

## 3. Forward+ research

### 3.1 Tiled Forward+

The paper "Tiled Shading" by Olsson and Assarsson describes tiled forward shading as a way to bring tiled light management into a forward renderer. The authors note the simplicity of the approach and its ability to retain forward-rendering benefits such as straightforward transparency and full-screen antialiasing.

This supports tiled Forward+ as a sensible first prototype, but the paper's results are not a guarantee for Minecraft's geometry, lightmap, driver, or modded-light workloads.

Reference:
- [Tiled Shading — Journal of Graphics, GPU, and Game Tools](https://www.tandfonline.com/doi/abs/10.1080/2151237X.2011.621761)

### 3.2 Clustered Forward+

"Clustered Deferred and Forward Shading" by Olsson, Billeter, and Assarsson groups view samples by 3D properties including position/depth, rather than only 2D screen position. The research reports more precise mapping of lights to view samples and better worst-case behavior in scenes with high-frequency geometry and large depth discontinuities.

That is relevant to voxel scenes, and Panda3D has selected clustered Forward+. Cluster construction and light-list generation should move to GPU compute + SSBOs on OpenGL 4.3+ where possible, with a correct 4.2 fallback. The aim is to reduce CPU-side light assignment and submission overhead, not to claim CPU work disappears. Scene extraction, compatibility adapters, synchronization, and command submission still have costs.

Depth-aware cluster construction needs usable depth bounds, but those can come from a dedicated prepass or an already-required depth-producing pass. Clustered shading does not categorically eliminate the need for a depth prepass. Avoid a redundant pass where possible and decide using correctness tests and GPU timings. Benchmark cluster dimensions, depth slicing, list memory, overflow handling, and GPU cost on real Minecraft worlds.

References:
- [Chalmers research record](https://research.chalmers.se/en/publication/161725)
- [Eurographics Digital Library record](https://diglib.eg.org/items/6342d4d6-5220-4376-a5c6-a153058f4a3c)

### 3.3 Vanilla Minecraft lighting is not a many-point-light scene

The 1.21.1 LightmapTextureManager documentation explicitly describes a 16×16 RGBA texture for sky-light and block-light combinations. The Forward+ light list therefore serves dynamic lights or renderer-supported extensions; it does not replace the base Minecraft lightmap.

This should influence the scope of the first Forward+ prototype. If the vanilla workload has few/no point lights, building a costly light-culling pass may not improve frame time. Preserve vanilla lighting first, then measure optional/modded dynamic-light use cases.

Reference:
- [Minecraft 1.21.1 LightmapTextureManager Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/render/LightmapTextureManager.html)


### 3.4 Pass scheduling: Ordered Pass Executor

Panda3D selected a fixed **Ordered Pass Executor (OPE)** rather than a render graph. Render graphs are not exclusive to deferred rendering, and forward renderers can benefit from explicit resource-dependency graphs. However, Panda3D's current architecture has a known frame sequence and does not have a demonstrated need for graph compilation, topological scheduling, inferred resource hazards, or automatic transient-resource aliasing.

OPE executes core passes in a deterministic order from frame setup through world rendering, post-processing, GUI, and presentation. Optional passes may be skipped when unnecessary. Third-party mods may register passes only at documented insertion points; they cannot replace, move, or reorder core passes. The initial ordering within an extension point is deterministic registration order.

Resource lifetime remains owned by Panda3D's resource systems. Each pass documents its resource use and GL-state effects, while synchronization is explicit at producer/consumer boundaries through shared helpers as needed. OPE executes the fixed sequence but does not infer memory hazards or issue barriers based on a dependency graph.

This is a complexity decision, not a claim that render graphs are unsuitable for Forward+. Reconsider a graph only if concrete requirements or profiling evidence show that OPE's explicit ordering and resource ownership have become insufficient.

## 4. AZDO research

The GDC session "Approaching Zero Driver Overhead in OpenGL" (2014) is a useful foundational overview featuring speakers from AMD, Intel, and NVIDIA. It discusses techniques intended to reduce CPU and driver submission overhead.

AZDO is a collection of design patterns:
- Reduce per-object API calls and redundant state changes.
- Batch compatible draw work.
- Use indirect command buffers where the data layout permits it.
- Keep GPU resources resident and manage updates predictably.
- Avoid hidden synchronization and blocking operations.
- Measure CPU submission cost separately from GPU execution cost.

The GDC session description's high performance claims are not Panda3D performance predictions. Benchmark the actual Minecraft 1.21.1 workload on supported drivers.

Reference:
- [GDC Vault: Approaching Zero Driver Overhead in OpenGL](https://www.gdcvault.com/play/1020791/)

## 5. Platform compatibility warning

GLFW's FAQ states that macOS supports OpenGL core contexts only up to 4.1. Apple documents the 4.1 core profile as its highest OpenGL profile constant. A 4.2 or 4.3 minimum therefore excludes standard macOS OpenGL contexts. Current GLFW platform documentation also notes that OpenGL remains available but is deprecated by Apple, poorly maintained, implemented on top of Metal on modern systems, and not fully thread-safe.

This is now a confirmed product decision: Panda3D supports Windows and Linux only; macOS is explicitly out of scope because its documented OpenGL ceiling is 4.1, below the 4.2 hard minimum. Define and test the Windows/Linux GPU support matrix before release.

Mojang's 2021 technical note announced the move to an OpenGL 3.2 core profile. That is a useful historical reminder that Panda3D's proposed 4.2/4.3 requirement is stricter than the original rendering API floor, rather than something guaranteed by the game itself.

References:
- [GLFW FAQ — macOS OpenGL versions](https://www.glfw.org/faq)
- [Apple OpenGL profiles](https://developer.apple.com/documentation/appkit/opengl-profiles)
- [Mojang technical note: OpenGL 3.2 core profile](https://feedback.minecraft.net/hc/en-us/articles/360057761252-Minecraft-Java-Edition-Snapshot-21w10a)

## 6. Research conclusions and next experiments

1. Map the exact 1.21.1 render loop and all GL call sites that must be owned or adapted.
2. Implement context negotiation in the existing Window creation path: request 4.5 Core, then 4.3 Core, then 4.2 Core.
3. Build the clustered light-list path, beginning with GPU compute + SSBOs on 4.3+ and a correct 4.2 fallback.
4. Profile whether depth bounds can reuse an existing depth pass or require a dedicated prepass in each target workload.
5. Test a persistent upload ring against a correct fallback on more than one driver.
6. Treat RenderSystem, GlStateManager, Window, Framebuffer, VertexBuffer, BufferRenderer, RenderLayer, WorldRenderer, DrawContext, and InGameHud as the initial 1.21.1 audit list—not as a final Mixin list.
7. Preserve Fabric event and mod-facing semantics wherever the new renderer bypasses vanilla rendering paths.
8. Define OPE's documented third-party extension points alongside the Fabric renderer/event compatibility contract; keep the core pass order fixed.


## 7. Fabric compatibility findings

### 7.1 Fabric Renderer API v1 is a required renderer contract

The latest separately published 1.21.1 Fabric API Javadocs available in the Maven docs index are for 0.116.17+1.21.1; they expose the Renderer API v1 packages for materials, meshes, models, and render integration. Panda3D's actual pinned build dependency is 0.116.18+1.21.1. That release's published changes are not a Renderer API redesign, but the build and compatibility tests must compile against 0.116.18 itself rather than treating the 0.116.17 Javadocs as proof of binary compatibility. Renderer is the plugin interface for enhanced model lighting, buffering, and rendering. Its 1.21.1 surface includes material lookup/registration, material finders, and mesh builders. Panda3D must implement the complete core contract for the pinned API version rather than only making RendererAccess non-null.

RendererAccess documentation states that only one Renderer plugin can be active in a game instance; a second registration throws UnsupportedOperationException. The Fabric rendering guide documents the renderer-provider marker in fabric.mod.json:
custom.fabric-renderer-api-v1:contains_renderer = true
This marker disables Fabric's default Indigo renderer when a non-default renderer is supplied. Panda3D must declare the marker, register its own provider during the correct initialization phase, and detect/report conflicts with another non-default renderer. Do not race Indigo registration or suppress duplicate-registration errors.

The API is intentionally an abstraction over renderer-specific vertex formats and storage. Panda3D should consume API model/material/mesh data into its own geometry and material representation without exposing its private GPU layout.

References:
- [Fabric API 0.116.17+1.21.1 Renderer package Javadocs (latest separately published docs for 1.21.1)](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/renderer/v1/package-summary.html)
- [RendererAccess Javadoc](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/renderer/v1/RendererAccess.html)
- [Renderer Javadoc](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/renderer/v1/Renderer.html)
- [Fabric Wiki: Rendering in Fabric — renderer ownership and contains_renderer marker](https://wiki.fabricmc.net/drafts:rendering)

### 7.2 WorldRenderEvents must be re-dispatched at semantic phases

The Fabric 1.21.1 WorldRenderEvents documentation explicitly anticipates large-scale renderer replacements and says they can preserve compatibility by calling event invokers that their new render flow would otherwise break. Its documented order is START, AFTER_SETUP, BEFORE_ENTITIES, AFTER_ENTITIES, BEFORE_BLOCK_OUTLINE, BLOCK_OUTLINE (unless cancelled), BEFORE_DEBUG_RENDER, AFTER_TRANSLUCENT, LAST, END.

WorldRenderContext has phase-dependent nullable properties: frustum is null during START; matrixStack is only available at AFTER_ENTITIES or later; consumers are unavailable before BEFORE_ENTITIES and after BEFORE_DEBUG_RENDER. The context also documents camera-relative coordinates for emitted VertexConsumer geometry. Panda3D's event bridge must preserve these constraints and cancellation semantics, not merely reproduce the event names.

References:
- [WorldRenderEvents Javadoc — Fabric API 0.116.17+1.21.1](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/client/rendering/v1/WorldRenderEvents.html)
- [WorldRenderContext Javadoc](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/client/rendering/v1/WorldRenderContext.html)

### 7.3 HUD and screen callbacks

The Fabric API 0.116.17+1.21.1 Javadocs document HudRenderCallback with DrawContext and RenderTickCounter; the callback is invoked after the in-world HUD has rendered. ScreenEvents provides screen lifecycle hooks, including before/after initialization and rendering. Preserve their expected callback timing and pass supported DrawContext operations into Panda3D's 2D renderer.

References:
- [HudRenderCallback Javadoc](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/client/rendering/v1/HudRenderCallback.html)
- [ScreenEvents Javadoc](https://maven.fabricmc.net/docs/fabric-api-0.116.17%2B1.21.1/net/fabricmc/fabric/api/client/screen/v1/ScreenEvents.html)

### 7.4 Compatibility tiers and testing

The adopted policy is first-class support for Fabric Renderer API v1 and documented Fabric event semantics; targeted adapters for common legacy BufferBuilder/VertexConsumer/RenderSystem/GlStateManager paths; and direct OpenGL only at documented OPE extension points with explicit target/state contracts and post-callback state-cache invalidation. Private renderer Mixins, competing renderer implementations, and arbitrary out-of-band GL remain unsupported or best-effort.

A compatibility test pack is still to be assembled. Candidate coverage: custom Fabric model/mesh/material output, a connected-texture/model-loader workload, dynamic lights, custom entity models, HUD/Screen callbacks, and a minimal direct-GL extension test mod. Do not label a candidate mod compatible until the exact version is run and verified.

### 7.5 Fabric API version selection and pin

As of the 2026-12-04 research snapshot, **Fabric API `0.116.18+1.21.1`** is the latest stable Fabric API release published specifically for Minecraft 1.21.1. The Fabric Maven catalog lists that artifact with a publication timestamp of 2026-11-09. Newer Fabric API versions in the same catalog target later Minecraft releases (for example, 26.3 and 26.4), not Minecraft 1.21.1. The official FabricMC release entry is tagged `0.116.18+1.21.1` and lists the release changes.

This is the project's fixed development baseline. Pin it exactly for Gradle compilation and reproducible compatibility testing; do not use dynamic versions, floating selectors, or automatic dependency updates. Upgrading the pin requires explicit review of release notes and API changes, compilation against the candidate, and rerunning the compatibility suite. The minimum Fabric API version declared to end users in `fabric.mod.json` is a separate policy choice and must be set only after runtime compatibility has been tested.

The release notes for 0.116.18+1.21.1 list a ContainerComponentStorage capacity fix and the addition of the `fabric:false` resource condition. The release is a stable 1.21.1 build, not a pre-release.

References:
- [Fabric Maven catalog — Fabric API artifacts and publication dates](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api-catalog/)
- [Fabric API 0.116.18+1.21.1 artifact directory](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/0.116.18+1.21.1/)
- [Official Fabric API release entry](https://github.com/FabricMC/fabric-api/releases/tag/0.116.18%2B1.21.1)
- [Fabric API 0.116.18+1.21.1 on Modrinth](https://modrinth.com/mod/fabric-api/version/5SwzqWUu)


### 7.6 Minecraft text and glyph pipeline (Yarn 1.21.1+build.3)

The mapped 1.21.1 client API has a useful division between font semantics and GPU-facing glyph objects:

- FontManager is a ResourceReloader; it loads font providers, stores per-font FontStorage instances, and exposes text-renderer creation.
- TextRenderer manages text drawing and exposes width, trim, wrap, mirror, and right-to-left behavior. Its draw methods consume VertexConsumerProvider; its internal glyph path uses GlyphRenderer/VertexConsumer.
- TextHandler provides width retrieval, style lookup, trimming, cursor/word helpers, and line wrapping.
- FontStorage owns available font providers, glyph and glyph-renderer caches, and a list of GlyphAtlasTexture instances. It exposes cached glyph and glyph-renderer lookup.
- Glyph exposes advance and baking into a GlyphRenderer.
- RenderableGlyph exposes width, height, oversampling, color information, bounds/ascent, and upload(x, y).
- GlyphAtlasTexture extends AbstractTexture, implements DynamicTexture, and provides getGlyphRenderer(RenderableGlyph). It owns atlas allocation state and is therefore a key point to audit when redirecting GPU storage.
- GlyphRenderer stores UV/geometry bounds and emits glyph geometry to a VertexConsumer. TextRenderLayerSet describes normal, see-through, and polygon-offset render layers.

This supports the selected design split: keep font definitions/provider loading, glyph lookup/metrics, text measurement/wrapping/ordered-text semantics, and Minecraft's rasterizer behavior; replace glyph-atlas GPU ownership/uploads and route final glyph geometry into Panda3D's 2D pipeline.

Important implementation caution: FontStorage currently retains GlyphAtlasTexture objects and glyph-renderer caches. Replacing GPU atlas ownership may require a focused adapter around FontStorage/GlyphAtlasTexture and the RenderableGlyph.upload call path. Do not claim that a simple TextRenderer draw hook alone replaces glyph texture storage. Trace the implementation in the pinned Minecraft jar before finalizing Mixin targets. Keep all GL resource creation and upload on the context-owning render thread, including resource-reload transitions.

References:
- [TextRenderer Javadoc — Yarn 1.21.1+build.3](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/TextRenderer.html)
- [TextHandler Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/TextHandler.html)
- [FontManager Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/FontManager.html)
- [FontStorage Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/FontStorage.html)
- [Glyph Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/Glyph.html)
- [RenderableGlyph Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/RenderableGlyph.html)
- [GlyphAtlasTexture Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/GlyphAtlasTexture.html)
- [GlyphRenderer Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/GlyphRenderer.html)
- [TextRenderLayerSet Javadoc](https://maven.fabricmc.net/docs/yarn-1.21.1%2Bbuild.3/net/minecraft/client/font/TextRenderLayerSet.html)

### 7.7 Java-only implementation constraint

Panda3D uses Java 21 for renderer and integration code. LWJGL still crosses into native OpenGL/GLFW libraries, but Panda3D will not add a separate project-owned JNI ABI or native renderer distribution. A custom native core should be reconsidered only if profiling demonstrates a specific workload that justifies its build, deployment, and debugging costs.


## 8. Build toolchain selection (2026-12-04)

The selected development toolchain is JDK 21 (Temurin), Fabric Loom 1.17.21, Gradle Wrapper 9.9.3, Fabric Loader 0.20.1, Fabric API 0.116.18+1.21.1, and Yarn 1.21.1+build.3.

Why Loom 1.17.21: the stable 1.17 line's development source sets Java source/target and JavaCompile release to 21. Its development wrapper is Gradle 9.5.0. Loom 1.18 and 1.19 development source sets Java 25, so these lines require a Java 25 JVM to load/run the plugin and are intentionally not selected for the Java-21-only toolchain.

Why Gradle 9.9.3: this is the current stable release in the 2026-12-04 snapshot. Gradle's compatibility matrix supports running Gradle on Java 21 from Gradle 8.5 onward. Gradle 9.9.3 also includes security fixes that are absent from older 9.5.x releases. Panda3D chooses the binary-only distribution and pins its published SHA-256 to keep downloads smaller and verify the wrapper download.

**Compatibility caveat:** Loom 1.17.21's development branch uses Gradle 9.5.0. Gradle 9.9.3 is selected as a newer stable runtime, but the exact pair must be proven by the first clean CI build. CI must run mapped compilation, resources, tests (when present), and remapJar. If any Loom/Gradle incompatibility appears, stop and make an explicit version decision rather than silently changing JDK or build versions.

Fabric Loader 0.20.1 is the latest stable release in the current Loader release listing and is available for Minecraft 1.21.1. Pin it as the development/test baseline. As with Fabric API, the minimum versions advertised to players are a separate compatibility policy and must be based on tested requirements.

Build structure and dependency policy:
- Groovy Gradle DSL, one Gradle project, no version catalog/buildSrc/composite build initially.
- Store the small set of versions in gradle.properties and build.gradle.
- Commit the Wrapper, use gradle-9.9.3-bin.zip, and pin its distribution SHA-256: 4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b.
- Use the official remapping plugin ID net.fabricmc.fabric-loom-remap for Minecraft 1.21.1.
- JDK runtime and Java compile target are both 21 (Temurin in CI); JavaCompile release is 21.
- Reuse Minecraft/Fabric LWJGL, GLFW, OpenGL, JOML, logging and Mixin dependencies. Add no duplicate native libraries or extra runtime frameworks.
- Initially add no extra production libraries. JUnit Jupiter may be added in test scope when concrete unit tests are introduced.
- Do not emit sources/Javadoc/shaded artifacts by default; CI publishes the remapped distributable JAR.

References:
- [Fabric Loom official release history](https://github.com/FabricMC/fabric-loom/releases)
- [Fabric Loom Maven versions and publication dates](https://maven.fabricmc.net/net/fabricmc/fabric-loom/)
- [Fabric Loom 1.17 development build configuration (Java 21 and Gradle 9.5 wrapper)](https://github.com/FabricMC/fabric-loom/tree/dev/1.17)
- [Fabric Loom current plugin IDs and remapping guide](https://docs.fabricmc.net/develop/loom/)
- [Gradle 9.9.3 release notes and security fixes](https://docs.gradle.org/9.9.3/release-notes.html)
- [Gradle Java runtime compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html)
- [Gradle Wrapper documentation](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
- [Fabric Loader releases](https://github.com/FabricMC/fabric-loader/releases)
- [Fabric Meta API documentation](https://github.com/FabricMC/fabric-meta/blob/master/README.md)


## 9. Chunk meshing pipeline ownership — decision D-025

The project decision is to replace Minecraft 1.21.1's chunk-building pipeline, centered on SectionRenderDispatcher and its section meshing workers, rather than retaining vanilla CPU mesh generation and replacing only GPU upload/draw. The replacement produces compact Panda3D-owned mesh data intended to flow into compact GPU vertex arenas and batched submission (MDI on capable contexts).

This is an ownership decision, not yet a verified Mixin recipe. Before implementation, inspect the exact 1.21.1 mapped and bytecode call graph for SectionRenderDispatcher, its task classes, section rebuild scheduling, task cancellation/priority, upload queue/handoff, chunk section lifecycle, resource reload, and shutdown. Preserve Fabric Renderer API v1 model/material/mesh semantics and the vanilla render-layer distinctions. Treat chunk build results as versioned: discard stale results after subsequent rebuilds, unloads, world switches, or resource reloads.

Keep all GL calls on the context-owning render thread. Meshing workers may read immutable/safely captured world/model inputs and produce CPU-side data, but must not mutate GL resources. Arena allocation/reuse must be synchronized with GPU completion; use fences and explicit region ownership. MDI is available in the 4.3 tier; the 4.2 minimum requires a correct non-MDI fallback. Do not assume the depth/visibility or draw order can be simplified without parity testing.

The migration should retain a vanilla diagnostic fallback until tests cover chunk rebuild storms, rapid movement, unload/reload, resource reload, translucent blocks, block entities, custom baked models, Fabric Renderer API v1 meshes, and shutdown. Benchmark mesh build CPU time, queue latency, upload bytes/time, draw submission CPU time, GPU time, memory footprint, and p95/p99 frame times.


## 10. Dynamic-light API and selected compatibility targets — decision D-026

Panda3D's selected policy is a renderer-owned lightweight Dynamic Light API, with dedicated adapters for LambDynamicLights and RyoamicLights. This is intentionally a narrow compatibility target, not a promise to support every legacy dynamic-light mod. Before adapter implementation, pin and inspect the exact supported mod versions and their public integration surfaces. Keep those integrations isolated from the renderer core.

The native API should expose source lifecycle and lighting parameters, not internal GPU buffers or cluster layout. Adapters translate external light sources into Panda3D-owned CPU-side light data. Vanilla lightmap and world-light propagation remain intact; dynamic illumination is additive and does not cause chunk remeshing. Dynamic shadows are separate and optional. Define correct cleanup for removed sources, entity despawns, world unloads, and dimension changes.


## O-011 — Compatibility test pack

The initial validation matrix is maintained in the O-011 section of ROADMAP.md. It is organized by renderer boundary rather than by popularity: Fabric Renderer API v1/custom models; world-render events; entity and block-entity rendering; GUI/custom fonts; dynamic-light adapters; and best-effort legacy OpenGL integrations. Test exact pinned versions and configurations, isolate LambDynamicLights and RyoamicLights in separate profiles, and run GL 4.2 and 4.3+ paths independently. Keep ModernUI/Smooth Font and WorldEdit CUI as optional probes where version compatibility requires it. Do not treat reverse-Z as a decided renderer feature. Dynamic-light adapters must target Panda3D's CPU-side light API, never SSBO internals.


## D-027 — Resource lifetime model

The selected ownership model has four scopes: Context, Renderer, World, and Reload. See DESIGN.md for the full ownership table and invariants. The important research/implementation questions are exact Fabric/Minecraft 1.21.1 lifecycle hook timing, the thread on which the GL context is current, resource reload commit boundaries, and the synchronization guarantees available for retiring GPU allocations. Do not assume that a callback named for shutdown or reload runs with the GL context current; verify its actual call path and thread before placing GL cleanup there. Panda3D must leave GLFW window and global GLFW lifecycle ownership with Minecraft.


## D-028 — Transactional resource reloads

The selected model is generation-based and transactional. Research/implementation must verify exact Minecraft 1.21.1 resource reload listener phases and threading, then place Panda3D candidate construction and render-thread publication at valid lifecycle boundaries. Do not assume all reload preparation callbacks run with a current GL context. GPU resources are published only after complete candidate validation, and retired generations remain alive until their final GPU use completes. Failed candidates are discarded while the previous generation remains active.


## D-029 — Deferred GPU retirement and synchronization

The selected design is a fence-guarded deferred GPU resource retirement queue. Validate sync-object behavior against the actual OpenGL 4.2 minimum context and supported LWJGL bindings. Determine safe fence placement relative to Panda3D's OPE submissions and arena reuse. Prefer shared fences for retirement batches to avoid sync-object proliferation. Normal-frame polling must be non-blocking. Research and test shutdown drain behavior while Minecraft's context is current, plus the separate behavior when context loss prevents GL cleanup.


## D-030 — Meshing worker generation and cancellation model

Implement world-generation IDs plus per-section rebuild revisions. Audit Minecraft 1.21.1 world/chunk/model data access for thread safety before deciding which inputs must be snapshotted or marshalled to workers. Identify safe cooperative cancellation boundaries in the custom SectionRenderDispatcher/meshing pipeline. Validate results both when workers publish and immediately before render-thread upload. Test world replacement during meshing, stale completion after newer rebuild, queue cancellation, and orderly shutdown. Cancellation must remain best-effort; stale-result validation is mandatory.


## D-031 — Worker-pool sizing and priority scheduler

Research safe worker-count defaults for Minecraft 1.21.1 across low-core and high-core systems, accounting for the render thread and vanilla/game background work. Compare priority queue and bucketed-priority implementations without per-frame full-queue sorting. Define camera/visibility urgency signals available to the scheduler, priority refresh cadence, aging/fairness, queue capacity, and saturation policy. Benchmark chunk update latency, queue wait, CPU contention, p95/p99 frame time, and memory use under rapid camera movement and rebuild bursts.


## D-032 — Batched asynchronous chunk upload pipeline

Before implementation, inspect the exact Minecraft 1.21.1 SectionRenderDispatcher upload handoff and determine where Panda3D can take ownership without violating game-thread or render-thread contracts. Verify which mesh data is safe to transfer from worker to render thread, what CPU buffers can be pooled/reused, and how cancellation/revision checks interact with queue insertion and dequeue.

Compare upload strategies against the OpenGL 4.2 floor: conventional buffer updates/orphaning versus optional persistent mapped staging where the required core version/extension is present. Verify the exact LWJGL entry points and synchronization behavior. Persistent mapping is not a baseline assumption. Define arena allocation, alignment, batching compatibility, and safe handling of partial batches/failures. Preserve independent section rebuild/retirement and use D-029 fences after final draw use; a completed upload does not mean the GPU has finished consuming the destination later.

Benchmark queue capacity in bytes and jobs, batch grouping, per-frame byte/time budgets, and backpressure policies. Record queue wait, visible-section latency, upload CPU time/bytes, memory pressure, p95/p99 frame time, and GPU stalls under rebuild bursts and rapid movement. Do not introduce a dedicated upload thread that issues GL calls; all upload execution remains on the context-owning render thread.


## D-033 — Suballocated GPU vertex arenas

Research and prototype allocator policies for variable-sized chunk mesh partitions. Compare a simple free-range allocator with splitting/coalescing against buddy or size-class approaches using representative section mesh-size distributions; do not choose a complex allocator by intuition. Define alignment requirements from vertex formats, upload methods, and draw offsets. Verify OpenGL buffer storage/update behavior on the 4.2 baseline and optional persistent-mapped paths, including exact LWJGL bindings and synchronization requirements.

Determine how arena handles and offsets flow into Panda3D's draw submission, including MDI base offsets/first indices where available and the non-MDI fallback. Establish atomic section publication for multi-partition meshes and failure handling when only some uploads succeed. Verify that arena growth via additional backing buffers preserves live allocations and that all draw references are switched before old backing storage is retired. Avoid implicit buffer reallocation assumptions and avoid compaction/moving live ranges until a fence-safe relocation design is justified.

Measure fragmentation, allocation/free cost, live/retired/free bytes, memory high-water marks, growth frequency, upload throughput, draw submission cost, and frame-time percentiles under rebuild churn and constrained memory. Confirm D-029 fences cover the last draw use before any range is reused. Memory-budget exhaustion must defer/reject work safely rather than overwrite allocations still referenced by the CPU or GPU.


## D-034 — Packed chunk vertex schema research

The accepted stride is 20 bytes (five uint32 words), but the bit allocation must be derived from the actual 1.21.1/Fabric Renderer API v1 data requirements. Inventory every value needed by supported block models and render layers: position precision/range, UV representation and sprite/model behavior, block and sky light, packed color/tint, normal precision, and any material/render flags. Determine which values can be reconstructed or supplied per draw/material rather than stored per vertex, but only where semantics remain correct for mixed meshes and batching.

For each proposed field, document bit width, signedness, quantization, range, worst-case error, and reserved bits. Test negative coordinates/normals and extreme UV/light/color values. Define explicit CPU byte packing and GLSL unpacking; verify GL 4.2 integer attribute support and the exact LWJGL binding behavior for integer-word attributes, using floating attributes only where intentionally decoded/normalized. Avoid relying on Java object layout or native endianness without an explicit contract. Keep schema version and generated/centralized constants synchronized across Java and GLSL, or add tests that detect drift.

Prototype pack/unpack tests before integrating with the mesher. Validate actual GPU interpretation with a diagnostic shader and visual parity cases for cutout, translucent, emissive, tinted, animated/dynamic UV, and custom Fabric Renderer API meshes. Measure precision error, shader decode cost, bandwidth, arena footprint, and p95/p99 frame times. If the 160-bit budget cannot preserve required semantics at acceptable quality, return with evidence for a revised decision; do not silently change the accepted stride.


## D-035 — Material table implementation research

Inventory the complete material contract required by vanilla block rendering and supported Fabric Renderer API v1 behavior. Distinguish values that can live in a table (texture/sprite and atlas references, tint/emissive/light parameters, material flags) from state that must remain part of pipeline or draw compatibility (blend/depth/cull configuration, ordering-sensitive translucency, shader variants). Verify that custom material flags and per-quad behavior survive table indirection.

Design the 16-bit ID space, including reserved values, maximum usable entries, allocation policy, exhaustion handling, validation of invalid/out-of-range IDs, and safe reuse. IDs are handles to a particular material-table generation, not globally permanent identifiers. Prevent reassignment while any queued mesh or published/in-flight geometry can still reference the old meaning. Investigate generation tagging or equivalent lifetime guarantees alongside D-028 transactional reload and D-029 fence retirement. Table updates must not expose partially written records to draws.

Implement the logical table contract once, then compare storage backends: GL 4.3+ SSBO (explicit std430-compatible record layout if used) and GL 4.2 texture buffer object fallback. Core GL 4.2 has no SSBO; validate texture-buffer format/size limits, indexing, record packing, and update behavior on the baseline. Avoid assuming 16-bit shader storage/vertex attribute support: IDs can be packed into 32-bit vertex words and unpacked in shader code, consistent with D-034. Test identical rendered output and record interpretation across both paths. Measure lookup cost, update bandwidth, cache behavior, table occupancy, material switches, batch sizes, and p95/p99 frame times.
