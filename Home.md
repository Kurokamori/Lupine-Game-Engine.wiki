<h1 align="center">Welcome to the Lupine Engine Game Engine Wiki
<p>
Welcome to the all-in-one documentation for Lupine Game Engine. </br>
This wiki, like the engine itself, is still very under construction, so please be patient as it is slowly updated and expanded. </br>
</p>

## Who is Lupine Engine For?
Whether you're a long-time game developer or have never written a line of code, Lupine Engine is the engine for you. With an (indevelopment) visual scripting language that will allow you to abstract programming into digestable coding chunks as well as support for direct scripting in Python and Lua and even writing your own direct code chunks in C++ there's a place for everyone and no built in upper limit for how far you can take your development.

## What is Lupine Engine?
Lupine Engine is a code-first tool-powered game engine with robust 2D and 3D support, a strong and extensible node/component system for building your scene in a clear and clean system, and a wide variety of tools to help prototype and develop quickly and efficiently.

# Table of Contents


* [**Getting Started**](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Getting-Started)
  * [Installation](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Getting-Started#Installation)
  * [Building from Source](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Getting-Started#Buidling-From-Source)
  * [Getting Started in the Editor](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Getting-Started#Getting-Started-In-The-Editor)

* [**Core Concepts**](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Core-Concepts)
  * [Projects and Settings](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Core-Concepts#projects-and-settings)
  * [Scenes](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Core-Concepts#scenes)
  * [Nodes and Components](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Core-Concepts#nodes-and-components)
    * [Component Registry](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Core-Concepts#component-registry)
    * [Node Registry](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Core-Concepts#node-registry)

* [**Scripting Guide**](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Scripting-Guide)
  * [Python API](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Scripting-Guide#Python-API)
  * [Lua API](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Scripting-Guide#Lua-API)
  * [C++ API](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Scripting-Guide#C-API)

* [**Editor & Tools**](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools)
  * [Editor Widgets](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#editor-widgets)
  * [Tool Overview](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tool-overview)
    * [Animators](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#animators)
      * [Tween Animator](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tween-animator)
      * [Sprite Sheet Animator](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#sprite-sheet-animator)
      * [State Animator](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#state-animator)
    * [Tiles](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tiles)
      * [Tileset2D](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tileset2d)
      * [Tilemap2D](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tilemap2d)
      * [Tilemap2.5D](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tilemap25d)
      * [Tileset3D](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tileset3d)
        * [Tile Builder](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tile-builder)
      * [Tilemap3D](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#tilemap3d)
    * [Art Tools](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#art-tools)
      * [Pixel Painter](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#pixel-painter)
      * [Scribbler](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#scribbler)
      * [Voxel Builder](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#voxel-builder)
    * [Visual Scripter](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#visual-scripter)
    * [Globals Manager](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#globals-manager)
    * [Input Mapper](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#input-mapper)
    * [Scriptable Objects](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#scriptable-objects)
    * [Builders](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#builders)
      * [Menu Builder](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#menu-builder)
      * [Terrain Builder](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#terrain-builder)
      * [State Machine Designer](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#state-machine-designer)
    * [Localisation](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#localisation)
    * [Audio](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#audio)
      * [Mixer](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#mixer)
      * [SimpleDAW](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#simpledaw)
    * [Production](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#production)
      * [Notepad](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#notepad)
      * [ToDo List](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#todo-list)
      * [Milestone Tracker](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#milestone-tracker)
      * [Feature Bug Tracker](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#feature-bug-tracker)
      * [Asset Progress Tracker](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Editor-&-Tools#asset-progress-tracker)


* **Tutorials**
  * Building a Simple 2D Platformer
  * Building a Simple 3D Platformer

* [**Contribution**](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#contribution-guidelines)
  * [Contribution Guidelines](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#contribution-guidelines)
  * [Joining the Community](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#joining-the-community)
  * [Contribution Resources](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#contribution-resources)
    * [Building the Code from Source](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#building-the-code-from-source)
    * [General Infrastructure](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#general-infrastructure)
    * [Project Namespace](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#project-namespace)
    * [Project Node and Component Base Classes](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#project-node-and-component-base-classes)
      * [Adding Your Own Node Presets](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#adding-your-own-node-presets)
      * [Adding Your Own Components (C++ Only)](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#adding-your-own-components-c-only)
  * [Lupine Core Library](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#lupine-core-library)
    * [Core](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#core)
    * [Nodes](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#nodes)
    * [Components](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#components)
    * [Animation](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#animation)
    * [Rendering](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#rendering)
    * [Resource Management](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#resource-management)
    * [Tilemaps](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#tilemaps)
    * [Scripting](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#scripting)
    * [Scriptable Objects](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#scriptable-objects)
    * [Visual Scripting](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#visual-scripting)
    * [Input](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#input)
    * [Audio](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#audio)
    * [Physics](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#physics)
    * [Serialization](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#serialization)
    * [Localization](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#localization)
    * [Export](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#export)
  * [Lupine Runtime](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#lupine-runtime)
  * [Lupine Editor](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#lupine-editor)
    * [A note about QT](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#a-note-about-qt)
    * [Core UI (and Manager)](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#core-ui-and-manager)
    * [Panels](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#panels)
    * [Widgets](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#widgets)
    * [Dialogs (Tools and Misc.)](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#dialogs-tools-and-misc)
    * [Rendering & Utilities](https://github.com/Kurokamori/Lupine-Game-Engine/wiki/Contribution#rendering--utilities)




## Community and Support
This is an early build of the engine, problems are expected and bug reports are appreciated.
</br>

<div align="center">
<h3> Getting Connected </h3>
<img width="630" height="300" alt="image" src="https://github.com/Kurokamori/Lupine-Game-Engine/blob/main/join-discord.png" />
</div>

- *Discord* : [Discord Link]
Join in to talk to the dev(s) and other community members</br>
- *Itch.io* : [Itch Link] 
Leave Comments and Show Support </br>
- *Github*
Fork, report bugs, and ask questions/prepose ideas.

</br> </br>
Ready to dive in? Hop over to [Getting Started] and let's bring your game ideas to life with Lupine Game Engine!