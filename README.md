# Awesome FOSS Game Engines with Editors

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated catalog of open-source game engines that include an integrated editor or a practical, first-party visual authoring tool.

Catalog coverage includes complete 2D/3D engines, visual no-code tools, retro consoles, open-world RPG tooling, and engine-specific level editors.

Discovery is informed by community references such as [GameFromScratch's open-source engine coverage](https://gamefromscratch.com/open-source-game-engines/), followed by canonical repository and license verification.

> **Editor rule:** Library-only APIs, graphics/physics components, and engines without a bundled or officially supported editor are not included. Editor quality and licensing change between releases, so verify the exact license and platform support before shipping.

## Contents

- [Cross-Platform 3D Engines](#cross-platform-3d-engines)
- [Cross-Platform 2D Engines](#cross-platform-2d-engines)
- [Visual and Beginner-Friendly Engines](#visual-and-beginner-friendly-engines)
- [Retro and Fantasy Consoles](#retro-and-fantasy-consoles)
- [Programming-Language Ecosystems](#programming-language-ecosystems)
- [Engine Editors and Authoring Tools](#engine-editors-and-authoring-tools)
- [Validation](#validation)
- [Contributing](#contributing)

## Cross-Platform 3D Engines

| Engine | Language | License | Editor |
| --- | --- | --- | --- |
| [Godot](https://github.com/godotengine/godot) | C++, GDScript, C# | MIT | Full scene, node, animation, tilemap, shader, and resource editor; includes visual scripting. |
| [O3DE](https://github.com/o3de/o3de) | C++, Lua | Apache-2.0 | Large-scale Editor with scene authoring, terrain, materials, animation, entities, and asset workflows. |
| [Flax Engine](https://github.com/FlaxEngine/FlaxEngine) | C#, C++ | Custom | Complete 3D editor with scene, terrain, material, animation, UI, particles, and visual scripting. |
| [NeoAxis](https://github.com/NeoAxis/NeoAxisEngine) | C#, C++ | Custom | Visual Studio-style 3D editor with scene, UI, map, character, material, and scripting tools. |
| [Torque 3D](https://github.com/GarageGames/Torque3D) | C++, TorqueScript | MIT | World editor with terrain, scene objects, materials, GUI authoring, and mission editing. |
| [jMonkeyEngine](https://github.com/jMonkeyEngine/jmonkeyengine) | Java | BSD-3-Clause | SDK built on NetBeans with scene editing, asset conversion, Nifty GUI, debugging, and project management. |
| [UPBGE](https://github.com/UPBGE/upbge) | C++, Python | GPL | Blender-integrated editor and logic system for real-time 3D scenes, animation, materials, and game logic. |
| [Cocos Creator](https://github.com/cocos/cocos-engine) | C++, TypeScript | MIT | Scene, node, animation, physics, particle, UI, shader, and cross-platform asset editor for 2D/3D instant games. |
| [Lumix Engine](https://github.com/nem0/LumixEngine) | C++ | MIT | Studio editor with scene, terrain, material, animation, C++ scripting, and an asset-inspection workflow. |
| [Red Eclipse](https://github.com/redeclipse/base) | C++, CubeScript | GPL-style | In-game 3D map editor, entity placement, lighting, and level workflow for an FPS engine. |
| [OpenRA](https://github.com/OpenRA/OpenRA) | C# | GPL-3.0 | Mod SDK and map editor for creating RTS rules, maps, actors, terrain, missions, and asset packages. |
| [ezEngine](https://github.com/ezEngine/ezEngine) | C++ | MIT | Feature-rich editor with scene authoring, visual scripting, C++ project generation, assets, and modular engine plugins. |
| [rbfx](https://github.com/rbfx/rbfx) | C++17 | MIT | Urho3D-derived WYSIWYG editor for scenes, resources, animation, components, scripting, and cross-platform projects. |
| [Overload](https://github.com/Overload-Technologies/Overload) | C++, Lua | MIT | OvEditor provides scene editing, components, materials, assets, debugging, and Lua-scripted project workflows. |
| [Crown](https://github.com/crownengine/crown) | C++ | Custom | Level editor, resource compiler, scene and unit authoring tools, and Lua/C++-based runtime workflows. |
| [Prowl](https://github.com/ProwlEngine/Prowl) | C# | MIT | Unity-inspired editor with scene hierarchy, inspector, project browser, game view, assets, and C# scripting. |
| [Wisko Engine](https://github.com/MrWisko/Wisko-Engine) | C# | Apache-2.0 | Visual scene editor, Lua scripting, animation, physics, asset tools, and cross-platform C# project support. |
| [Esoterica](https://github.com/BobbyAnguelov/Esoterica) | C++ | MIT | Prototype engine with basic resource and level editors, animation graph tooling, ragdoll editing, and a Dear ImGui-based tool framework. |
| [Doriax](https://github.com/doriaxengine/doriax) | C++ | MIT | Desktop visual editor for 2D/3D/UI scenes, ECS resources, Lua/C++ scripting, animation, play mode, and standalone project export. |

## Cross-Platform 2D Engines

| Engine | Language | License | Editor |
| --- | --- | --- | --- |
| [Defold](https://github.com/defold/defold) | Lua | Custom | Desktop editor for collections, scenes, components, sprites, tiles, UI, assets, debugging, and builds. |
| [GDevelop](https://github.com/4ian/GDevelop) | JavaScript, events | Custom | Drag-and-drop event editor, scene editor, tilemap editor, UI, behavior, and project/extension management tools. |
| [Ren'Py](https://github.com/renpy/renpy) | Python | MIT | Project launcher and script editor workflow with character, dialogue, image, choice, save, and build tools. |
| [Pyxel](https://github.com/kitao/pyxel) | Python | Custom | Built-in Pyxel Editor for sprite, tilemap, sound, music, and Python project workflows. |
| [Castle Game Engine](https://github.com/castle-engine/castle-engine) | Pascal | LGPL-2.0+ | Visual editor for scenes, physics, navigation, UI, animations, glTF/X3D assets, and project publishing. |
| [GB Studio](https://github.com/chrismaltby/gb-studio) | JavaScript, C | MIT | Drag-and-drop editor for Game Boy scenes, actors, music, dialogue, menus, scripts, and cartridge export. |
| [Solar2D](https://github.com/coronalabs/corona) | Lua | MIT | Corona Simulator with live preview, device testing, project debugging, and an asset/content workflow. |
| [Cocos Creator](https://github.com/cocos/cocos-engine) | C++, TypeScript | MIT | 2D/3D scene, component, animation, UI, particle, physics, and prefab editors for cross-platform publishing. |
| [EasyRPG](https://github.com/EasyRPG/Editor) | C++, Qt | GPL-3.0 | RPG editor for maps, events, database records, battles, assets, and RPG Maker 2000/2003 project compatibility. |
| [Simutrans](https://github.com/simutrans/simutrans) | C++ | Artistic/GPL-style | In-game world, transport-network, map, and scenario editing tools for a reusable transportation engine. |
| [Adventure Game Studio](https://github.com/adventuregamestudio/ags) | C++, AGS Script | Custom | Integrated point-and-click adventure editor for rooms, characters, inventory, dialogue, sprite, audio, and script assets. |
| [Detonator](https://github.com/ensisoft/detonator) | C++ | GPL-3.0 | 2D scene editor and runtime with entities, components, animation, resources, scripting, and project workspaces. |
| [o2](https://github.com/o2-engine/o2) | C++, JavaScript | MIT | Visual WYSIWYG 2D scene editor with actors, components, UI, resources, animation, and JavaScript scripting. |
| [Pyrite64](https://github.com/HailToDodongo/pyrite64) | C++ | MIT | N64 engine and editor with scene, entity, resource, and project workflows built around libdragon and tiny3d. |

## Visual and Beginner-Friendly Engines

| Engine | Language | License | Editor |
| --- | --- | --- | --- |
| [Ct.js](https://github.com/ct-js/ct-js) | JavaScript | MIT | Desktop visual editors for rooms, assets, templates, typography, UI, particles, tiles, and code-backed behavior. |
| [microStudio](https://github.com/pmgl/microstudio) | JavaScript, Python, Lua | MIT | Browser IDE with code, sprite, map, sound, and music editors plus immediate project execution. |
| [Wick Editor](https://github.com/Wicklets/wick-editor) | JavaScript | GPL-3.0 | Browser-based timeline, canvas, scripting, asset, clip, and animation editor for games and interactive content. |
| [ENIGMA](https://github.com/enigma-dev/enigma-dev) | C++, EDL | GPL-style | LateralGM IDE plus room, object, sprite, background, sound, font, and global game-setting editors. |
| [TIC-80](https://github.com/nesbox/TIC-80) | Lua, JS, C, Python, others | MIT | Integrated code, sprite, map, sound, music, and cartridge editors inside the fantasy-console environment. |
| [EasyRPG](https://github.com/EasyRPG/Editor) | C++, Qt | GPL-3.0 | Map, event, database, battle, tileset, and resource editors for RPG Maker-style projects. |
| [Nunu Studio](https://github.com/tentone/nunuStudio) | JavaScript | MIT | Browser-based WebXR/3D scene, hierarchy, inspector, material, animation, and code editor. |
| [FUDGE](https://github.com/JirkaDellOro/FUDGE) | TypeScript | MIT | Didactic visual game editor and runtime for scenes, nodes, components, assets, controls, and educational projects. |
| [Dora SSR](https://github.com/IppClub/Dora-SSR) | Lua, C++ | Custom | Rapid-development engine with a built-in web IDE, visual workflow, assets, console, debugging, and device export tools. |
| [Intersect](https://github.com/AscensionGameDev/Intersect-Engine) | C# | Custom | Multiplayer RPG suite with map, item, class, quest, NPC, spell, and player-management editors. |
| [FlatRedBall](https://github.com/vchelaru/FlatRedBall) | C# | MIT | Visual game editor with screens, entities, scenes, collision, UI, glue, and code project generation. |
| [Stride](https://github.com/stride3d/stride) | C# | MIT | Game Studio editor for scenes, assets, materials, physics, animation, scripts, UI, and building. |
| [Fyrox](https://github.com/FyroxEngine/Fyrox) | Rust | MIT | Integrated editor for scene nodes, assets, materials, animations, physics, UI, and visual debugging. |

## Retro and Fantasy Consoles

| Engine | Language | License | Editor |
| --- | --- | --- | --- |
| [TIC-80](https://github.com/nesbox/TIC-80) | Lua and others | MIT | Code, sprite, map, sound, and music tools in one cartridge-oriented environment. |
| [GB Studio](https://github.com/chrismaltby/gb-studio) | JavaScript, C | MIT | Visual scene, actor, trigger, menu, music, dialogue, and export editors for Game Boy games. |
| [Pyxel](https://github.com/kitao/pyxel) | Python | Custom | Pixel, tilemap, sound, and music editor for a retro Python game environment. |
| [microStudio](https://github.com/pmgl/microstudio) | JavaScript, Python, Lua | MIT | Browser sprite, map, code, sound, and music tools with instant preview. |

## Programming-Language Ecosystems

| Engine | Language | License | Editor |
| --- | --- | --- | --- |
| [Defold](https://github.com/defold/defold) | Lua | Custom | Visual scene/component editor plus Lua scripts and asset pipeline. |
| [GDevelop](https://github.com/4ian/GDevelop) | JavaScript/events | Custom | Event and scene editors with no-code behavior and visual project tools. |
| [Godot](https://github.com/godotengine/godot) | C++, GDScript, C# | MIT | Complete scene and resource editor for GDScript, C++, C#, UI, animation, and assets. |
| [Pyxel](https://github.com/kitao/pyxel) | Python | Custom | Pixel, map, music, and sound asset editors bundled with the runtime. |
| [Ren'Py](https://github.com/renpy/renpy) | Python | MIT | Visual-novel project launcher and script authoring environment. |
| [Ct.js](https://github.com/ct-js/ct-js) | JavaScript | MIT | Desktop visual editor for rooms, assets, UI, particles, and templates. |
| [Castle Game Engine](https://github.com/castle-engine/castle-engine) | Pascal | LGPL-2.0+ | Full 2D/3D visual scene editor and asset workflow. |
| [EasyRPG](https://github.com/EasyRPG/Editor) | C++, Qt | GPL-3.0 | A full RPG authoring suite with maps, events, database, battles, and engine-compatible exports. |

## Engine Editors and Authoring Tools

These are editor-first additions that deserve separate discovery:

| Tool | Base Engine | License | Role |
| --- | --- | --- | --- |
| [Tiled](https://github.com/mapeditor/tiled) | Engine-independent | GPL/BSD | Tilemap, object, image, and terrain editor used by many engines. |
| [TrenchBroom](https://github.com/TrenchBroom/TrenchBroom) | Quake-style engines | GPL-3.0 | Level editor for BSP-based and compatible source games. |
| [OpenMW-CS](https://github.com/OpenMW/openmw) | OpenMW | GPL-3.0 | World, cell, dialog, record, quest, object, and asset editor for open-world RPG projects. |

## Validation

The GitHub and GitLab links above were checked on 2026-12-14. Repository-level licensing can be a custom engine license rather than a standard SPDX code, especially for O3DE-adjacent or commercial-source projects.

Entries marked **Custom** should be checked for redistribution, publishing, and commercial-use clauses in the canonical repository. Entries marked MIT, GPL, BSD, Apache, Zlib, or LGPL use the project-wide license when identifiable.

## Contributing

Contributions are welcome when they meet all of these rules:

1. The project is reusable as a game engine, editor, or engine-specific authoring suite.
2. It provides a bundled editor or an officially supported, practical editor.
3. The project has a redistributable open-source or explicitly public free license.
4. The canonical repository and editor status are linked and verified.
5. The description identifies the editor's actual features rather than merely saying "editor available."

Sort entries alphabetically within each table and avoid library-only, proprietary, placeholder, or archived projects unless their editor remains a stable historical alternative.
