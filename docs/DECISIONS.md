# Panda3D — Decision Log

This file is the authoritative summary of confirmed project choices and decisions still awaiting evidence or owner approval. Update it when a decision changes; do not silently rewrite history.

## Confirmed decisions

| ID | Decision | Status | Notes |
|---|---|---|---|
| D-001 | Target Minecraft Java 1.21.1 on Fabric | Accepted | Keep mappings and mixin targets version-specific |
| D-002 | Panda3D is a custom renderer built from scratch | Accepted | The upstream Panda3D engine is not the renderer dependency |
| D-003 | Replace the client rendering and presentation path, not gameplay | Accepted | Long-term scope includes window/context integration, world rendering, HUD, screens and GUI drawing |
| D-004 | Use GLFW for windowing | Accepted | Integrate with Minecraft's existing GLFW/LWJGL environment; avoid a duplicate visible window/context |
| D-005 | Use a hybrid Forward+ rendering pipeline | Accepted | Tiled versus clustered is still open |
| D-006 | Use a dedicated 2D GUI pipeline | Accepted | Shares GPU resource infrastructure with the 3D renderer |
| D-007 | AZDO-style low-overhead OpenGL is a core design goal | Accepted | Techniques must be capability-gated and benchmarked |
| D-008 | Implement in small, incremental stages | Accepted | Establish working checkpoints and validate each replacement surface |

## Open decisions

These are intentionally not settled yet.

| ID | Question | Options / evidence needed | Current guidance |
|---|---|---|---|
| O-001 | Minimum OpenGL version | 4.2 vs 4.3; define target OS and GPU matrix | 4.3 makes compute + SSBO + MDI core. 4.2 needs fallback paths. A 4.2/4.3 target also excludes macOS's documented maximum of OpenGL 4.1. |
| O-002 | Forward+ light assignment | Tiled vs clustered | Prototype both only if the measured dynamic-light workload justifies it; clustered has stronger depth discrimination but more complexity. |
| O-003 | GLFW window ownership | Reuse/adopt Minecraft's existing GLFW window handle vs create a new GLFW window as Panda3D owner | Prefer adopting the existing handle first. Never create a second window/context merely to prove Panda3D can render. |
| O-004 | Exact Minecraft render interception boundary | Preserve high-level Minecraft render-data producers vs progressively replace more of their orchestration | Audit the 1.21.1 call graph before selecting Mixin targets. |
| O-005 | Fabric renderer compatibility | Implement relevant Fabric Renderer API contracts, event re-dispatch, adapters, or a deliberately limited compatibility policy | Do not treat WorldRenderEvents as a complete backend interface. |
| O-006 | GUI text path | Keep Minecraft text layout/glyph data and replace GPU drawing, or replace more of the glyph raster/upload path | Start by separating text layout/content from glyph GPU storage and drawing. |
| O-007 | Language and build/dependency policy | Confirm the implementation language and permitted dependencies | Use Minecraft's bundled LWJGL/GLFW/OpenGL bindings where practical; do not add native dependencies without a concrete need. |
| O-008 | Render graph and pass scheduler | Explicit render graph vs simpler ordered pass executor | Keep the initial implementation small; introduce a graph when resource lifetime/dependencies justify it. |
| O-009 | Chunk geometry ownership | Keep Minecraft's CPU mesh generation and replace upload/draw first, or replace more of chunk build submission | Preserve vanilla mesh semantics initially; measure rebuild and upload costs before redesigning them. |
| O-010 | Vanilla lighting and modded dynamic lights | Preserve lightmap-only path, optional dynamic lights, or a broader lighting extension interface | Preserve 1.21.1's sky/block lightmap exactly; add Forward+ light lists for actual dynamic lights, not as a substitute for the lightmap. |

## Decision rules

1. Confirmed choices should not be changed by an implementation agent without explicit project-owner approval.
2. An open question may be resolved by research or a measured prototype, but the evidence and trade-off must be written here.
3. A feature being available in OpenGL does not make it a requirement. Optional features need fallbacks unless a minimum-version decision explicitly excludes them.
4. Do not use performance claims from vendor presentations as a substitute for Panda3D benchmarks.
5. Any version-specific API claim must be checked against Minecraft 1.21.1 mappings and the actual runtime libraries.
6. Keep the renderer/gameplay boundary intact. A proposed change that replaces simulation or game rules is out of scope.
