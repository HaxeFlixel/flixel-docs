---
title: "Game Development Tools"

---
A concise list of tools useful to HaxeFlixel developers.This list is under construction. Suggest more, [here](https://github.com/HaxeFlixel/flixel/issues/2764).

# External Flixel Libraries
A list of repos and libraries made with the purpose of extending HaxeFlixel's capabilities. One day, these may be officially incorporated into HaxeFlixel, but for now they serve a niche demand on their own.

## UI

### [HaxeUI-Flixel](https://www.haxeui.org/getting-started/haxeui-flixel/)

The official Flixel backend for [HaxeUI](https://www.haxeui.org/)

## Graphical, Rendering and Animation

### [FlxAnimate](https://github.com/Dot-Stuff/flxanimate)
A repository made by [CheemsAndFriends](https://github.com/CheemsAndFriends) and [DotWith](https://github.com/DotWith) made for playing all spritesheet formats and the mysterious but interesting export called `Texture Atlas`

### [FlxGif](https://github.com/MAJigsaw77/flxgif)
[Yagp's Gif Player](https://github.com/yanrishatum/yagp/) for HaxeFlixel.

### [HxCodec](https://github.com/polybiusproxy/hxCodec)
A library which adds native video support for OpenFL and HaxeFlixel.

### [FlxVlc](https://github.com/MAJigsaw77/hxvlc)

A Haxe/OpenFL library for @:native video playback using libVLC

### [flixel-depth](https://github.com/01010111/flixel-depth)

Flixel Depth is a fun 3D hack for making orthogonally 3D looking games using haxeflixel. It does so primarily by offsetting sprites according to the camera's current angle and scaling the primary game window down. This is NOT real 3D, you will still be making a 2D game, so expect a lot of edge cases!

### [depth-flixel (not to be confused with flixel-depth!)](https://github.com/AustinEast/depth-flixel)

A library aimed at making Stacked Sprites easy with Haxeflixel!

## Input

### [Flixel-Controls](https://github.com/Geokureli/FlxControls)

A simplified multi-device input manager

## Audio
### [Flixel-DJ](https://github.com/Geokureli/flixel-dj) (Not to be confused with djFlixel)

A multi-track and multi-channel music manager

## Misc/General Purpose

### [Flixel-Studio](https://github.com/Dovyski/flixel-studio)

<img src="https://user-images.githubusercontent.com/512405/46570435-79ab9280-c964-11e8-8824-9aca88a43786.gif"/>

Embeddable, in-game editor for HaxeFlixel. Turn the existing Flixel debugger into a full-featured editor!

### [FlxCameraTargeter](https://github.com/Geokureli/FlxCameraTargeter)

A multi-target following camera manager for HaxeFlixel

### [Zerolib-flixel](https://github.com/01010111/zerolib-flixel)
A library of extensions, utilities, and other helpful classes for making games quickly in haxeflixel! There's also a framework agnostic version simply called [Zerolib](https://github.com/01010111/zerolib)

### [djFlixel](https://github.com/john32b/djFlixel)
djFlixel is a small library with some helpful tools for HaxeFlixel, including a multi-page menu system, keyboard/gamepad helpers, and very fun effects.

# Haxe Libraries

## [Colysues](https://github.com/colyseus/colyseus-haxe/)

[Colyseus](https://colyseus.io/) Multiplayer SDK

## [FireTongue](https://github.com/larsiusprime/firetongue)

A translation/localization framework

## [PolyMod](https://github.com/FunkinCrew/polymod)

An atomic modding framework

## [CrashDumper](https://github.com/larsiusprime/crashdumper)

A cross-platform automated crash report generator/sender for Haxe/OpenFL apps.

# Non-Flixel specific

Useful tools for any gamedev, regardless of what you use to make games

## Graphics Editors

### [Gimp](http://www.gimp.org/)

<img src="https://www.gimp.org/tutorials/community/GIMP_Quickies/Scale-View-Pixel-Size-Original.png"/>

An advanced bitmap based image editor that has many capabilities similar to commercial software. It can be used as a simple paint program, an expert quality photo retouching program, an online batch processing system, a mass production image renderer, an image format converter, etc.

### [Paint.NET](http://www.getpaint.net)

<img src="https://www.getpaint.net/screenshots/pdn513_thumb.jpg"/>

With an easy-to-learn but powerful set of tools, Paint.NET can be used for photo retouching, tilemap editing, pixel art editing, and so on. It contains advanced features such as levels and curves editing, noise addition and reduction, fractal and Perlin noise generation and more, but can also be used as a simple image editor.

### [Inkscape](http://www.inkscape.org/)

An advanced vector image editor with an advanced editing toolset. Inkscape has capabilities similar to commercial software such as Adobe Illustrator, CorelDraw, or Xara X. Inkscape leverages the W3C standard Scalable Vector Graphics (SVG) file format.
Inkscape supports many advanced SVG features (markers, clones, alpha blending, etc.) and great care is taken in designing a streamlined interface. It is very easy to edit nodes, perform complex path operations, trace bitmaps and much more.

### [Krita](http://www.krita.org/)

Krita is a free digital painting and illustration application. Krita offers CMYK support, HDR painting, perspective grids, dockers, filters, painting assistants, and many other features you would expect.

### [Aseprite](https://www.aseprite.org/)

<img src="https://www.aseprite.org/assets/images/playback-modes.gif"/>

Aseprite is a program designed for drawing pixel art. It has layers, animation tools, tile map tools, blend modes, atlases, and many more useful features. It's not free, but it's a favorite for many developers.

### [Shoebox](https://renderhjs.net/shoebox/)

<img src="https://renderhjs.net/shoebox/img/screenshot_spritePack.jpg"/><img src="https://renderhjs.net/shoebox/img/example_aniFrames.jpg"/>

ShoeBox is a free Adobe Air based app for Windows and Mac OS X with game and UI related tools. It has many utilities that make asset management easier, such as [sprite packing](http://renderhjs.net/shoebox/packSprites.htm), [sprite extraction](http://renderhjs.net/shoebox/extractSprites.htm), [texture ripping](http://renderhjs.net/shoebox/textureRipper.htm), [bitmap font creation](http://renderhjs.net/shoebox/bitmapFont.htm), and more.

### [Texture Packer](https://www.codeandweb.com/texturepacker)

Texture Packer does one thing very well - it packs several sprites into one large image to help reduce load times for your game. It's easy to use and easy to integrate with HaxeFlixel. [This demo shows how to use a TexturePackerAtlas](http://haxeflixel.com/demos/TexturePackerAtlas/).

### [Free Texture Packer](https://github.com/odrick/free-tex-packer)

Free Texture Packer is an open source tool that allows you to pack multiple images into one atlas for you games or sites.

### [SpriteSheet.dev](https://spritesheet.dev)

SpriteSheet.dev is a free browser tool that packs frames or a GIF into one atlas with Sparrow XML or TexturePacker JSON, and cuts existing sheets back into frames. Nothing is uploaded.

### [Celpix](https://celpix.app/)

Celpix is a free, local-only browser toolkit for 2D sprite sheets and HaxeFlixel / Friday Night Funkin' atlases. Pack PNG frames with bottom-center foot alignment and export Sparrow v2 XML, Phaser 3, Godot 4, Unity, JSON Hash, or CSS `steps()`, convert a [spritesheet to gif](https://celpix.app/tools/spritesheet-to-gif/) with transparent alpha, or convert [FNF Sparrow XML to GIF](https://celpix.app/tools/fnf-spritesheet-to-gif/) preserving `frameX`/`frameY` offsets and `rotated="true"` flags. Core engine is MIT-licensed ([`celpix-engine`](https://github.com/wangbohua2942/celpix-engine)). No signup, no server uploads.

## Sound Editors

### [Audacity](https://www.audacityteam.org/)

Audacity is free, open source, cross-platform audio software for multi-track recording and editing.

### [LMMS](https://lmms.io/)

LMMS is a free cross-platform software which allows you to produce music with your computer.

### [ChipTone](https://sfbgames.itch.io/chiptone)

<img src="https://img.itch.zone/aW1hZ2UvNjg0MjU3LzQ5MDM3ODgucG5n/794x1000/FIkHg8.png" width="45%"/><img src="https://img.itch.zone/aW1hZ2UvNjg0MjU3LzQ5MDM3OTAucG5n/794x1000/3BTpSu.png" width="45%"/>

An OpenFL based sound effects generator for video games, build by Tom Vian of SFBGames. Available on HTML5, Windows, and Mac!

### [LabChirp](https://labbed.net/software/labchirp/)

LabChirp is a program for creating sound effects.

## Map Editors

### [Tiled Map Editor](https://www.mapeditor.org/)

<img src="https://www.mapeditor.org/img/tiled-logo-header.png" width="100%" />

Tiled is a general purpose tile map editor. It is meant to be used for editing maps of any tile-based game, be it an RPG, a platformer or a Breakout clone. [This demo shows how to load a Tiled map](http://haxeflixel.com/demos/TiledEditor/).

Source code: https://github.com/mapeditor/tiled

### [Ogmo Editor](https://ogmo-editor-3.github.io/)

<img src="https://ogmo-editor-3.github.io/img/screenshot.png" width="100%" />

Ogmo Editor is a generic level editor for indie game developers who use Windows. It also happens to be free and open source. The editor is built to be reconfigurable, so you can set it up to work well for your game project. [This HaxeFlixel tutorial](http://haxeflixel.com/documentation/part-v-tiles-maps-and-collisions/) demonstrates how to create a simple top-down level with Ogmo.

Source code: https://github.com/Ogmo-Editor-3/OgmoEditor3-CE

### [LDtk](https://ldtk.io/)

<img src="https://ldtk.io/wp-content/uploads/2023/12/appScreenshot.png" width="100%" />

LDtk is a level editor created by the lead game designer of [Dead Cells](https://store.steampowered.com/app/588650/Dead_Cells/). This editor has some extra features work nicely with Haxe and HaxeFlixel, and focuses on being easy to use. [This tutorial](https://goop.wtf/2021/06/05/loading-ldtk-maps-in-haxeflixel.html) shows you how to use LDtk tile maps with HaxeFlixel.

Source code: https://github.com/deepnight/ldtk

# More Resources

#### [ellisonleao/magictools](https://github.com/ellisonleao/magictools)

🎮 📝 A Github list of Game Development resources to make magic happen.

#### [Newgrounds Wiki: Creator Resources](https://www.newgrounds.com/wiki/creator-resources/)

Curated list of tools and software of all kind, useful for non-programming related things such as art, animation and music!

#### [(Archive.org) Ludum Dare List](https://web.archive.org/web/20171030171759/http://ludumdare.com/compo/tools/)

(Likely outdated) Ludum Dare hosts a great list of tools for general game development.

#### [(Archive.org)PixelProspector](https://web.archive.org/web/20170527203734/http://www.pixelprospector.com/indie-resources/)

(Likely outdated) Huge list of resources for game dev. A must read for indie developers.
