![graphicseditor](https://user-images.githubusercontent.com/83262692/170195698-e60e1b88-5e48-4854-8325-48b795db06b9.png)

# Introduction

GraphicsEditor is a performance module for modifying the graphics side of things.

This module makes it easier to change or modify certain aspects of a game's graphics. This can be used to implement a Low-Quality option for low-end devices, a Setting system with multiple options, and more!

GraphicsEditor supersedes Perclean, an old module I made a while ago that does the same thing. The old difference is, that I rewrote the module from scratch. Unlike Perclean, this utilizes OOP instead of folders for its inner workings. It is also more efficient, has more options, is easier to use, and the code is more organized which makes it easier to update this module.


# How To Use

Example usage:
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()

ge:SetOption(ge.Lighting, false)
```

There are two functions for the entire module, making it easier to use and navigate through. These are ```ge.new()``` and ```ge:SetOption(option: any, state: boolean)```

The current available options are `CastShadow`, `Lighting`, `RenderDistance`, `PostProcessing`, and `TextureAppearance`.

# Functions

## CastShadow
Supports:
* Blacklists

If disabled, all the BaseParts of workspace will have their CastShadow disabled.

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {workspace.Part1, workspace.Part2} -- BLACKLISTING

ge:SetOption(ge.CastShadow, false)
```

## Lighting
Supports:
* Blacklists

If disabled, major Lighting effects such as GlobalShadows, ShadowSoftness, ExposureCompensation are disabled or false.

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {game:GetService("Lighting").GlobalShadows} -- BLACKLISTING

ge:SetOption(ge.Lighting, false)
```

# RenderDistance
Supports:
* Blacklists
* Distance

If enabled, RenderDistance limits the player's sight, saving up memory by making objects that are too far from the player's current Distance not render at all *(by making the transparency to 1)*. Do note that this option can only be used on the client.

You can blacklist specific objects that you don't want the module to change the transparency of.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {game:GetService("Lighting").GlobalShadows} -- BLACKLISTING

ge:SetOption(ge.Lighting, false)
```

## PostProcessing
Supports:
* Blacklists

If disabled, post-processing effects like BloomEffect or ColorCorrectionEffect and other objects like Sky and Atmosphere are disabled _(moved to ReplicatedStorage)._

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {game:GetService("Lighting").Sky} -- BLACKLISTING

ge:SetOption(ge.PostProcessing, false)
```

## TextureAppearance
Supports:
* Blacklists

If disabled, all Decals, Textures, and SurfaceAppearances will be disabled _(moved to ReplicatedStorage)._

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {workspace.SpawnLocation.Decal} -- BLACKLISTING

ge:SetOption(ge.TextureAppearance, false)
```
