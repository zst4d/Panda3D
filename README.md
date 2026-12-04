# Panda3D

**Panda3D is a from-scratch Minecraft client renderer and presentation-stack replacement.** The name refers to this project; it does not mean that the upstream Panda3D game engine is used as a dependency.

The target is **Minecraft Java 1.21.1 on Fabric**. Panda3D is intended to replace the client-side rendering and presentation path incrementally, from GLFW window/context integration through 3D world rendering and the 2D GUI/HUD.

Panda3D is **not** a replacement for Minecraft's gameplay engine. Minecraft continues to own world simulation, blocks, entities, inventories, networking, game rules, resource definitions, and other gameplay systems. Panda3D owns how client content is drawn and presented.

## Initial design direction

| Area | Direction |
|---|---|
| Minecraft target | 1.21.1 |
| Mod platform | Fabric |
| Windowing | GLFW |
| Graphics API | OpenGL |
| Rendering model | Hybrid Forward+ |
| Forward+ variant | Tiled vs. clustered: not decided yet |
| OpenGL baseline | 4.2 or 4.3: decision still open |
| Advanced OpenGL | Detect core functionality and supported extensions; never assume availability |
| GUI | Dedicated 2D pipeline sharing the renderer's GPU resource infrastructure |
| Performance goal | AZDO-inspired low CPU/driver overhead, measured rather than assumed |

The 4.2/4.3 baseline decision matters: OpenGL 4.3 adds compute shaders, shader-storage buffers, and multi-draw indirect to the core API. OpenGL 4.2 can remain a compatibility target, but needs alternate paths for those features. Persistent buffer storage is core in 4.4; Direct State Access is core in 4.5; bindless textures remain an optional extension rather than a universal core feature.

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
