![graphicseditor](https://user-images.githubusercontent.com/83262692/170195698-e60e1b88-5e48-4854-8325-48b795db06b9.png)

# Introduction

GraphicsEditor is a performance module for modifying the graphics side of things.

This module makes it easier to change or modify certain aspects of a game's graphics. This can be used to implement a Low-Quality option for low-end devices, a Setting system with multiple options, and more!

GraphicsEditor supersedes Perclean, an old module I made a while ago that does the same thing. The difference is, that I rewrote the module from scratch. Unlike Perclean, this utilizes OOP instead of folders for its inner workings. It is also more efficient, has more options, is easier to use, and the code is more organized which makes it easier to update this module.


# How To Use

Example usage:
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()

ge:SetOption(ge.Lighting, false)
```

There are two functions for the entire module, making it easier to use and navigate through. These are ```ge.new()``` and ```ge:SetOption(option: any, state: boolean)```

The current available options are `CastShadow`, `Lighting`, `RenderDistance`, `PostProcessing`, `TextureAppearance`, and `ParticleRendering`.

# Options
The options are the main aspects of what you can modify in the scope of graphics *(what Roblox allows us to edit graphics-wise)*. 

Do note that all of these options are reversible!

## CastShadow
<img src="https://user-images.githubusercontent.com/83262692/170482064-2b468f82-909a-414d-a9ac-0a60c5d25298.png" width="820" height="460">

If disabled, all the BaseParts of workspace will have their CastShadow disabled.

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {workspace.Part1, workspace.Part2} -- BLACKLISTING

ge:SetOption(ge.CastShadow, false)
```

## Lighting
<img src="https://user-images.githubusercontent.com/83262692/170482741-92c7f60a-c8f6-463b-bfba-6669b4450e12.png" width="820" height="460">

If disabled, major Lighting effects such as GlobalShadows, ShadowSoftness, ExposureCompensation are disabled or false.

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.Lighting.Blacklist = {game:GetService("Lighting").GlobalShadows} -- BLACKLISTING

ge:SetOption(ge.Lighting, false)
```

## RenderDistance
<img src="https://user-images.githubusercontent.com/83262692/170483339-0c405609-abb6-4b2e-b1be-7bc3e2de0d08.png" width="820" height="460">

If enabled, RenderDistance limits the player's sight, saving up memory by making objects that are too far from the player's current Distance not render at all *(by making the transparency to 1 and disabling collisions)*. Do note that this option can only be used on the client.

You can blacklist specific objects that you don't want the module to change the transparency of.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.RenderDistance.Blacklist = {workspace.Part1} -- BLACKLISTING
ge.RenderDistance.Distance = 15 -- DISTANCE

ge:SetOption(ge.RenderDistance, false)
```

## PostProcessing
<img src="https://user-images.githubusercontent.com/83262692/170483730-b5a8c74f-b93c-4b2f-ad9d-5131c59bc8aa.png" width="820" height="460">

If disabled, post-processing effects like BloomEffect or ColorCorrectionEffect and other objects like Sky and Atmosphere are disabled _(moved to ReplicatedStorage)._

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.PostProcessing.Blacklist = {game:GetService("Lighting").Sky} -- BLACKLISTING

ge:SetOption(ge.PostProcessing, false)
```

## TextureAppearance
<img src="https://user-images.githubusercontent.com/83262692/170481176-998ca841-224e-4d2c-b177-c29e05a6d1d6.png" width="820" height="460">

If disabled, all Decals, Textures, and SurfaceAppearances will be disabled _(moved to ReplicatedStorage)._

You can blacklist specific objects that you don't want the module to touch.
```lua
local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.TextureAppearance.Blacklist = {workspace.SpawnLocation.Decal} -- BLACKLISTING

ge:SetOption(ge.TextureAppearance, false)
```
