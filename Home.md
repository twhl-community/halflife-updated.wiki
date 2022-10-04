[[Half-Life Updated|https://github.com/SamVanheer/halflife-updated]], [[Opposing Force Updated|https://github.com/SamVanheer/halflife-op4-updated]] and [[Blue Shift Updated|https://github.com/SamVanheer/halflife-bs-updated]] are repositories that provide updated versions of the Half-Life SDK, targeted to the 3 Half-Life 1 PC games officially available.

## Project navigation

| Project | | | | |
| --- | --- | --- | --- | --- |
| Half-Life Updated | [Source Code](https://github.com/SamVanheer/halflife-updated) | [Development changelog](https://github.com/SamVanheer/halflife-updated/wiki/Changelog) | [Full changelog](https://github.com/SamVanheer/halflife-updated/wiki/Full-changelog) | [Releases](https://github.com/SamVanheer/halflife-updated/releases)
| Half-Life: Opposing Force Updated | [Source Code](https://github.com/SamVanheer/halflife-op4-updated) | [Development changelog](https://github.com/SamVanheer/halflife-op4-updated/wiki/Changelog) | [Full changelog](https://github.com/SamVanheer/halflife-op4-updated/wiki/Full-changelog) | [Releases](https://github.com/SamVanheer/halflife-op4-updated/releases)
| Half-Life: Blue Shift Updated | [Source Code](https://github.com/SamVanheer/halflife-bs-updated) | [Development changelog](https://github.com/SamVanheer/halflife-bs-updated/wiki/Changelog) | [Full changelog](https://github.com/SamVanheer/halflife-bs-updated/wiki/Full-changelog) | [Releases](https://github.com/SamVanheer/halflife-bs-updated/releases)

## Purpose

Each repository provides project files compatible with Visual Studio 2019 and 2022, as well as bug fixes. The Opposing Force and Blue Shift projects are reference implementations of their respective games. This means they provide the original features, implemented as they are in the original games, including the many cases of code duplication.

The goal of the Updated repositories is to allow modders to make mods based on these games, while providing bug fixes that could be applied to the official games as well. A mod installation is also provided for each repository to allow players to play these games with all bug fixes applied.

This mod installation includes files that are required when making a mod based on these SDKs.

The **scope** of the Updated projects is **limited to bug fixes**, **feature requests to improve the game's code** and **fixing game-breaking bugs in the game assets** (e.g. soft-locked trigger setups). Changes like **graphical upgrades**, **physics engine changes** and other **engine changes** are **out of scope**.

If you need help setting up the SDK or developing a mod please ask on the [TWHL website](https://twhl.info/) or on its [Discord server](https://discord.gg/jEw8EqD).

See the `#welcome` channel for more information about the Discord server. Please do not use the `#unified-sdk` for general help requests, there are channels for modding help.

See the TWHL thread for status updates about these projects: https://twhl.info/thread/view/20055

## Requirements to run mods built with this SDK

Only the latest Steam version of Half-Life is supported. For the Opposing Force and Blue Shift repositories you will need to own the games and have them installed to use their assets.

## Requirements to build mods with this SDK

### Windows

* Visual Studio 2019 or newer

### Linux

* GCC 9 or newer
* Packages:
    * `g++-multilib`
    * `libgl1-mesa-dev` (or an equivalent package that provides the OpenGL headers)

## Setting up the source code

The TWHL tutorial on setting up the Half-Life SDK for C++ mod development explains how to set up the source code and how to configure the mod installation: https://twhl.info/wiki/page/Half-Life_Programming_-_Getting_Started

## Mod installation instructions

Go to [Installation instructions](https://github.com/SamVanheer/halflife-updated/wiki/Instructions)

## What isn't supported

Backwards compatibility with WON and older versions of Steam Half-Life is not supported. Xash isn't supported, but may work. You cannot use Updated clients to play on vanilla servers, you also cannot use vanilla clients to play on Updated servers.

Placing Updated game dlls in vanilla installations is not supported.

These repositories have a limited scope and will not have major changes applied.

## CMake version

A CMake version of this repository is available [[here|https://github.com/SamVanheer/halflife-updated-cmake]]. It allows you to create project files on Windows and Linux using CMake, and automatically sets up debugging settings on Windows to allow you to create mods that can be installed to a mod directory and launched from Visual Studio in a matter of minutes.

This project will be deprecated once the Half-Life Unified SDK has been released.

## Future

Once complete the Updated repositories will be merged into a single new project that aims to provide major changes. This project will be unveiled at some point in the future.

## Deathmatch Classic and Ricochet

The source code for Deathmatch Classic and Ricochet is in the original Half-Life SDK. The purpose of these updated repositories is to provide updated versions only for Half-Life and its expansion packs, so the source code for these mods has been removed.

Since the vanilla versions don't compile under newer versions of Visual Studio separate repositories have been made that provide the same updates to make them compile:
* https://github.com/SamVanheer/dmc-updated
* https://github.com/SamVanheer/ricochet-updated

Unlike the other updated repositories these only provide basic fixes. No further development and support will be provided.