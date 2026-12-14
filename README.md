# Awesome FOSS Game Engines

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, cross-language catalog of open-source engines and engine-grade frameworks for building games.

> **Scope:** Entries are reusable development engines, frameworks, or foundational engine components—not finished games or proprietary products. "FOSS" means the project is source-available under a public, redistributable license. Licensing can contain asset, commercial, or platform exceptions, so confirm the exact terms before shipping.

## Contents

- [C](#c)
- [C++](#c-1)
- [Rust](#rust)
- [C# and .NET](#c-and-net)
- [Java and Kotlin](#java-and-kotlin)
- [JavaScript and TypeScript](#javascript-and-typescript)
- [Python](#python)
- [Go](#go)
- [Lua](#lua)
- [Haxe](#haxe)
- [Zig](#zig)
- [Ruby](#ruby)
- [Dart and Flutter](#dart-and-flutter)
- [Pascal](#pascal)
- [Nim](#nim)
- [Objective-C](#objective-c)
- [Graphics, Physics, Audio, and AI](#graphics-physics-audio-and-ai)
- [Contributing](#contributing)

## C

| Engine | License | Description |
| --- | --- | --- |
| [raylib](https://github.com/raysan5/raylib) | Zlib | A beginner-friendly, single-file-oriented C library for 2D/3D graphics, audio, input, timing, and windowing. |
| [orx](https://github.com/orx/orx) | Zlib | A mature, portable, data-driven 2D engine with a scene system, physics integration, animation, scripting hooks, and editor support. |
| [Flecs](https://github.com/SanderMertens/flecs) | MIT | A fast, portable entity-component-system library for C and C++ that can serve as the core of games and simulations. |
| [Corange](https://github.com/orangeduck/Corange) | See project | A compact, experimental C99 engine covering rendering, physics, audio, and asset loading. |
| [Allegro](https://github.com/liballeg/allegro5) | Zlib | A cross-platform C multimedia library for 2D games and applications, including graphics, audio, input, fonts, and primitives. |
| [SDL](https://github.com/libsdl-org/SDL) | Zlib | The foundational cross-platform C library for windows, rendering, input, audio, threads, and native platform integration. |
| [Box2D](https://github.com/erincatto/box2d) | MIT | A production-oriented 2D rigid-body physics engine for collisions, joints, vehicles, sensors, and character motion. |

## C++

| Engine | License | Description |
| --- | --- | --- |
| [Godot](https://github.com/godotengine/godot) | MIT | A complete, scene-based 2D and 3D engine with GDScript, C#, C++, visual scripting, editor tools, networking, and export targets. |
| [O3DE](https://github.com/o3de/o3de) | Apache-2.0 | A modular, cross-platform 3D engine and editor originally derived from Lumberyard, aimed at games and high-fidelity simulations. |
| [OGRE](https://github.com/OGRECave/ogre) | MIT | A scene-oriented 3D rendering engine for C++, Python, C#, and Java applications. |
| [Urho3D](https://github.com/urho3d/Urho3D) | MIT | A lightweight, cross-platform 2D/3D engine with an editor, AngelScript and Lua bindings, and modern C++ APIs. |
| [Cocos2d-x](https://github.com/cocos2d/cocos2d-x) | MIT | A mature C++ 2D engine with scene management, actions, sprites, animation, UI, particle systems, and mobile deployment. |
| [Cocos Engine](https://github.com/cocos/cocos-engine) | MIT | The TypeScript-based runtime for Cocos Creator, combining scene editing, WebGL/WebGPU rendering, animation, physics, and assets. |
| [nCine](https://github.com/nCine/nCine) | MIT | A modern C++ cross-platform 2D game engine and application framework built around Lua scripting and a concrete graphics API. |
| [Cinder](https://github.com/cinder/Cinder) | BSD | A C++ framework for interactive 3D/2D graphics, media, rendering, and real-time applications. |
| [openFrameworks](https://github.com/openframeworks/openFrameworks) | MIT | A cross-platform C++ creative-coding toolkit with graphics, audio, video, sensors, networking, and game-oriented utilities. |
| [Torque 3D](https://github.com/GarageGames/Torque3D) | MIT | A complete 3D game engine and editor for first-person, racing, and networked games, using TorqueScript and C++. |
| [Recoil Engine](https://github.com/beyond-all-reason/spring) | GPL-2.0 | A cross-platform real-time strategy engine descended from Spring RTS, with Lua scripting, networking, and content tooling. |
| [KlayGE](https://github.com/gongminmin/KlayGE) | GPL-2.0 | A plugin-based, cross-platform 3D engine focused on modern rendering and realistic graphics. |
| [SuperTuxKart](https://github.com/supertuxkart/stk-code) | GPL-3.0 | A complete 3D kart-racing engine and game implementation that can be extended for racing projects. |
| [Jolt Physics](https://github.com/jrouwe/JoltPhysics) | MIT | A multi-core-friendly C++ rigid-body physics and collision library used by modern 3D games and simulations. |
| [Bullet](https://github.com/bulletphysics/bullet3) | Zlib | A 3D collision detection and rigid-, soft-body, and multi-physics SDK for games and VR. |
| [RecastNavigation](https://github.com/recastnavigation/recastnavigation) | Zlib | An industry-standard navigation-mesh and pathfinding toolkit for 3D characters and crowds. |

## Rust

| Engine | License | Description |
| --- | --- | --- |
| [Bevy](https://github.com/bevyengine/bevy) | MIT/Apache-2.0 | A refreshingly simple data-oriented ECS engine for 2D/3D games, assets, rendering, UI, and tooling. |
| [Fyrox](https://github.com/FyroxEngine/Fyrox) | MIT | A complete 2D/3D Rust engine with a visual editor, scene graph, renderer, physics, animation, sound, and scripting. |
| [macroquad](https://github.com/not-fl3/macroquad) | Apache-2.0 | A compact cross-platform Rust engine inspired by simple 2D frameworks, with graphics, input, audio, and text. |
| [ggez](https://github.com/ggez/ggez) | MIT | A lightweight Rust 2D engine for quickly building games with graphics, image loading, input, audio, and a game loop. |
| [Piston](https://github.com/PistonDevelopers/piston) | MIT | A modular Rust game engine and ecosystem built around reusable graphics, windowing, event, and math components. |
| [Tetra](https://github.com/17cupsofcoffee/tetra) | MIT | A small, easy-to-use Rust 2D framework inspired by XNA and MonoGame. |
| [bracket-lib](https://github.com/amethyst/bracket-lib) | MIT | A roguelike toolkit with terminals, tiles, field-of-view, pathfinding, console rendering, and random map helpers. |
| [pixels](https://github.com/parasyte/pixels) | MIT | A tiny hardware-accelerated pixel framebuffer for building 2D games and direct-pixel rendering in Rust. |
| [Rapier](https://github.com/dimforge/rapier) | Apache-2.0 | A performance-oriented Rust 2D/3D rigid-body and collision physics engine with ecosystem bindings. |

## C# and .NET

| Engine | License | Description |
| --- | --- | --- |
| [MonoGame](https://github.com/MonoGame/MonoGame) | Ms-PL | A mature, cross-platform C# implementation of the XNA-style API for desktop, mobile, and console games. |
| [Stride](https://github.com/stride3d/stride) | MIT | A free C# 2D/3D engine and editor with a modern renderer, asset pipeline, physics, and visual scripting. |
| [FNA](https://github.com/FNA-XNA/FNA) | Microsoft Public-style / Zlib | An accuracy-focused, maintained XNA4 reimplementation for open platforms and modern C#. |
| [Duality](https://github.com/AdamsLair/duality) | MIT | A component-based 2D .NET engine with a visual editor, live reload, and modular plugins. |
| [Nez](https://github.com/prime31/Nez) | MIT | A 2D framework and collection of scene, entity, camera, UI, physics, and renderer helpers for MonoGame/FNA. |
| [FlatRedBall](https://github.com/vchelaru/FlatRedBall) | MIT | A productivity-focused 2D/3D C# engine and editor for rapid cross-platform game development. |

## Java and Kotlin

| Engine | License | Description |
| --- | --- | --- |
| [libGDX](https://github.com/libgdx/libgdx) | Apache-2.0 | A mature Java/Kotlin cross-platform 2D/3D framework for desktop, Android, iOS, and web builds. |
| [jMonkeyEngine](https://github.com/jMonkeyEngine/jmonkeyengine) | BSD-3-Clause | A complete Java 3D engine and editor for scene authoring, rendering, physics, animation, assets, and deployment. |
| [LWJGL](https://github.com/LWJGL/lwjgl3) | BSD-3-Clause | Java bindings for OpenGL, Vulkan, OpenAL, OpenCL, windowing, input, VR, and other native game APIs. |
| [FXGL](https://github.com/AlmasB/FXGL) | MIT | A Java/JavaFX/Kotlin game library for 2D scene, entity, input, UI, animation, physics, and rapid game creation. |
| [JBox2D](https://github.com/jbox2d/jbox2d) | Zlib | A native Java port of Box2D and LiquidFun for 2D rigid-body and fluid physics. |
| [Minestom](https://github.com/Minestom/Minestom) | Apache-2.0 | A lightweight Java voxel-server framework for custom Minecraft-compatible game servers and worlds. |
| [KorGE](https://github.com/korlibs/korge) | Custom free license | A Kotlin Multiplatform 2D engine for JVM, Android, iOS, desktop, and web, with an asset pipeline and UI toolkit. |

## JavaScript and TypeScript

| Engine | License | Description |
| --- | --- | --- |
| [Phaser](https://github.com/phaserjs/phaser) | MIT | A full HTML5 2D framework for desktop and mobile browsers, covering WebGL/Canvas rendering, physics, input, animation, and audio. |
| [PixiJS](https://github.com/pixijs/pixijs) | MIT | A fast 2D WebGL/WebGPU rendering engine for sprites, filters, text, graphics, and rich interactive content. |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | Apache-2.0 | A full browser 3D engine with WebGL/WebGPU rendering, scene tools, physics, animation, assets, XR, and editor integrations. |
| [Three.js](https://github.com/mrdoob/three.js) | MIT | A widely used WebGL/WebGPU 3D rendering library used as the foundation for browser games and interactive 3D worlds. |
| [Excalibur.js](https://github.com/excaliburjs/Excalibur) | BSD-2-Clause | A TypeScript-first browser 2D engine with actors, scenes, collision, animation, cameras, input, and level tooling. |
| [Kontra.js](https://github.com/straker/kontra) | MIT | A deliberately tiny JavaScript 2D micro-engine optimized for small games and js13k-style projects. |
| [MelonJS](https://github.com/melonjs/melonjs) | MIT | A modern 2D HTML5 engine with WebGL/WebGPU rendering, Tiled maps, glTF, physics, animation, and WebAudio. |
| [PlayCanvas](https://github.com/playcanvas/engine) | MIT | A collaborative WebGL/WebGPU engine for browser 3D games, entities, physics, assets, animation, XR, and cloud publishing. |
| [Kaboom.js](https://github.com/replit/kaboom) | MIT | A simple JavaScript/TypeScript 2D library for rapid browser game prototypes and small projects. |
| [p5.js](https://github.com/processing/p5.js) | LGPL-2.1 | A browser creative-coding platform for graphics, interaction, sound, and small game projects. |
| [A-Frame](https://github.com/aframevr/aframe) | MIT | A declarative WebXR and 3D browser framework built on Three.js for spatial games and experiences. |

## Python

| Engine | License | Description |
| --- | --- | --- |
| [Pygame](https://github.com/pygame/pygame) | LGPL-2.1 | A cross-platform Python multimedia library built on SDL for 2D graphics, sprites, input, audio, and event loops. |
| [Pygame Zero](https://github.com/lordmauve/pgzero) | LGPL-3.0 | A zero-boilerplate Pygame-based framework for teaching and quickly creating Python 2D games. |
| [Arcade](https://github.com/pythonarcade/arcade) | MIT | A modern Python 2D engine for sprites, physics, view management, GUI, OpenGL rendering, and sound. |
| [Pyxel](https://github.com/kitao/pyxel) | Custom free license | A retro 8/16-bit style Python game engine for pixel graphics, tiles, music, input, and tiny builds. |
| [Ren'Py](https://github.com/renpy/renpy) | MIT | A visual-novel engine with dialogue scripting, choices, assets, animations, saves, and desktop/mobile/web publishing. |
| [Panda3D](https://github.com/panda3d/panda3d) | BSD | A full Python/C++ 3D engine with scene graphs, rendering, physics integration, audio, GUI, and cross-platform builds. |
| [ursina](https://github.com/pokepetter/ursina) | MIT | A lightweight Python 3D engine built on Panda3D, with entities, components, UI, models, and a simple scene API. |
| [pyglet](https://github.com/pyglet/pyglet) | BSD-3-Clause | A pure-Python windowing and multimedia framework for 2D/3D games and visually rich applications. |
| [Harfang 3D](https://github.com/harfang3d/harfang3d) | LGPL-3.0 | A cross-platform C++/Python 3D framework for rendering, scene management, assets, physics, and visual applications. |

## Go

| Engine | License | Description |
| --- | --- | --- |
| [Ebitengine](https://github.com/hajimehoshi/ebiten) | Apache-2.0 | A simple, dead-simple 2D Go engine with graphics, input, audio, shaders, and desktop/mobile/web exports. |
| [Oak](https://github.com/oakmound/oak) | Apache-2.0 | A pure-Go 2D engine with scenes, entities, events, rendering, collision, audio, and a modular game loop. |
| [Engi](https://github.com/EngoEngine/engo) | MIT | A Go ECS-based 2D/3D framework for scenes, entities, rendering, input, audio, physics, and cross-platform builds. |

## Lua

| Engine | License | Description |
| --- | --- | --- |
| [LÖVE](https://github.com/love2d/love) | Zlib | A popular Lua 2D framework with graphics, audio, physics, input, filesystem, and desktop/mobile support. |
| [Solar2D](https://github.com/coronalabs/corona) | MIT | A cross-platform Lua 2D engine for rapid mobile, desktop, and embedded game development. |
| [Defold](https://github.com/defold/defold) | Custom free license | A component-based 2D/3D engine for desktop, console, mobile, and web, with Lua scripting and a visual editor. |

## Haxe

| Engine | License | Description |
| --- | --- | --- |
| [HaxeFlixel](https://github.com/HaxeFlixel/flixel) | MIT | A cross-platform Haxe 2D engine with states, sprites, tilemaps, cameras, collision, UI, and publishing targets. |
| [Kha](https://github.com/Kode/Kha) | Zlib | An ultra-portable Haxe multimedia framework with low-level graphics, audio, input, networking, and shaders. |
| [Heaps](https://github.com/HeapsIO/heaps) | MIT | A high-performance Haxe 2D/3D framework for rendering, scenes, particles, animation, UI, and native/HTML5 targets. |
| [OpenFL](https://github.com/openfl/openfl) | MIT | A cross-platform Haxe toolkit inspired by Flash/AIR APIs for 2D graphics, assets, input, sound, and publishing. |

## Zig

| Engine | License | Description |
| --- | --- | --- |
| [Mach](https://github.com/hexops/mach) | MIT/Apache-2.0 | A Zig ECS and graphics toolkit for 2D/3D games, GPU rendering, assets, networking, and desktop/web builds. |
| [zig-gamedev](https://github.com/michal-z/zig-gamedev) | MIT | A modular collection of Zig libraries for graphics, shaders, direct integration, physics, audio, and game samples. |

## Ruby

| Engine | License | Description |
| --- | --- | --- |
| [Gosu](https://github.com/gosu/gosu) | MIT-style | A compact Ruby/C++ 2D library for windows, graphics, input, audio, fonts, and a direct game loop. |

## Dart and Flutter

| Engine | License | Description |
| --- | --- | --- |
| [Flame](https://github.com/flame-engine/flame) | MIT | A modular, ECS-friendly 2D game engine for Flutter and Dart with sprites, collisions, cameras, input, and animation. |
| [Bonfire](https://github.com/RafaelBarbosatec/bonfire) | MIT | A 2D Flame-based engine for top-down and platform games, NPCs, tiles, dialogue, collisions, lighting, and maps. |

## Pascal

| Engine | License | Description |
| --- | --- | --- |
| [Castle Game Engine](https://github.com/castle-engine/castle-engine) | LGPL-2.0+ | A cross-platform Pascal 2D/3D engine with a visual editor, glTF/X3D support, UI, physics, animation, and mobile/console/web targets. |

## Nim

| Engine | License | Description |
| --- | --- | --- |
| [Nico](https://github.com/ftsf/nico) | MIT | A PICO-8-inspired Nim game framework for small retro 2D games, with graphics, input, maps, and audio. |

## Objective-C

| Engine | License | Description |
| --- | --- | --- |
| [Cocos2d-ObjC](https://github.com/cocos2d/cocos2d-objc) | MIT | A mature Objective-C 2D engine for Apple platforms, with scenes, sprites, actions, effects, and particle systems. |

## Graphics, Physics, Audio, and AI

| Project | Category | License | Description |
| --- | --- | --- | --- |
| [Chipmunk2D](https://github.com/slembcke/Chipmunk2D) | Physics | MIT | A fast and lightweight 2D rigid-body physics library. |
| [LiquidFun](https://github.com/google/liquidfun) | Physics | Zlib | A 2D Box2D extension for particles, fluids, soft bodies, and destroyable environments. |
| [Soloud](https://github.com/jarikomppa/soloud) | Audio | Zlib | A portable game audio engine for WAV, streaming, effects, filters, voices, and 3D positioning. |
| [FastNoiseLite](https://github.com/Auburn/FastNoiseLite) | Procedural | MIT | Portable noise generation for terrain, textures, procedural maps, shaders, and simulations. |

## Validation

The repository links were checked against GitHub, and each entry was matched to project metadata or its canonical public repository. This catalog was last checked on 2026-12-14.

- MIT/Apache/BSD/Zlib and similarly clear licenses are shown by SPDX identifier where identifiable.
- "Custom free license" indicates that the project publishes its own public license and does not expose a standard SPDX license through GitHub metadata.
- "See project" indicates that the project distributes multiple or repository-specific licensing details.
- "MIT-style" or "BSD" is shorthand for a project-specific license closely matching that family; read the canonical repository before redistribution.

## Contributing

Contributions are welcome. Additions should:

1. Be reusable engines or engine-grade frameworks, not only individual games.
2. Link to the canonical public repository or official project site.
3. Use a redistributable open-source or explicitly public free license.
4. Include the primary language, platforms, license, and a factual two-sentence description when needed.
5. Avoid duplicate entries and abandoned bindings unless the project is historically significant.

Sort entries alphabetically within each table, keep descriptions factual, and verify every link and license from the canonical source.
