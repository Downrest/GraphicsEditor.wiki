![graphicseditor](https://user-images.githubusercontent.com/83262692/170195698-e60e1b88-5e48-4854-8325-48b795db06b9.png)

# API

## *[function](https://developer.roblox.com/en-us/articles/Function)* GraphicsEditor.new(): [metatable](https://developer.roblox.com/en-us/articles/Metatables)
* Returns a metatable that stores the settings for GraphicsEditor

```lua
-- e.g.

local ge = require(game.ReplicatedStorage.GraphicsEditor).new()
```

## *[function](https://developer.roblox.com/en-us/articles/Function)* GraphicsEditor:SetGraphic(option: [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string), state: [boolean](https://developer.roblox.com/en-us/articles/Boolean))
* Toggles a graphics option

```lua
-- e.g.

ge:SetGraphic("ParticleRendering", false)
```
______
## *[option]()* All
* Toggles all current options

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()

ge:SetGraphic("All", false)
```

## *[option]()* CastShadow
<details>
<summary>Screenshot</summary>
<br>
<img src="https://user-images.githubusercontent.com/83262692/170482064-2b468f82-909a-414d-a9ac-0a60c5d25298.png" width="820" height="460">
</details>

* If disabled, all the BaseParts of workspace will have their CastShadow disabled.

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.CastShadow.Blacklist = {workspace.Part1, workspace.Part2} -- BLACKLISTING

ge:SetGraphic("CastShadow", false)
```

## *[option]()* Lighting
<details>
<summary>Screenshot</summary>
<br>
<img src="https://user-images.githubusercontent.com/83262692/170482741-92c7f60a-c8f6-463b-bfba-6669b4450e12.png" width="820" height="460">
</details>

* If disabled, major Lighting effects such as GlobalShadows, ShadowSoftness, ExposureCompensation are disabled or false.

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.Lighting.Blacklist = {game:GetService("Lighting").GlobalShadows} -- BLACKLISTING

ge:SetGraphic("Lighting", false)
```

## *[option]()* RenderDistance
<details>
<summary>Screenshot</summary>
<br>
<img src="https://user-images.githubusercontent.com/83262692/170483339-0c405609-abb6-4b2e-b1be-7bc3e2de0d08.png" width="820" height="460">
</details>

* If enabled, RenderDistance limits the player's sight, saving up memory by making objects that are too far from the player's current Distance not render at all *(by making the transparency to 1 and disabling collisions)*. Do note that this option can only be used on the client.

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.RenderDistance.Blacklist = {workspace.Part1} -- BLACKLISTING
ge.RenderDistance.Distance = 15 -- DISTANCE

ge:SetGraphic("RenderDistance", false)
```

## *[option]()* PostProcessing
<details>
<summary>Screenshot</summary>
<br>
<img src="https://user-images.githubusercontent.com/83262692/170483730-b5a8c74f-b93c-4b2f-ad9d-5131c59bc8aa.png" width="820" height="460">
</details>

* If disabled, post-processing effects like BloomEffect or ColorCorrectionEffect and other objects like Sky and Atmosphere are disabled _(moved to ReplicatedStorage)_.

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.PostProcessing.Blacklist = {game:GetService("Lighting").Sky} -- BLACKLISTING

ge:SetGraphic("PostProcessing", false)
```

## *[option]()* TextureAppearance
<details>
<summary>Screenshot</summary>
<br>
<img src="https://user-images.githubusercontent.com/83262692/170481176-998ca841-224e-4d2c-b177-c29e05a6d1d6.png" width="820" height="460">
</details>

* If disabled, all Decals, Textures, and SurfaceAppearances will be disabled _(moved to ReplicatedStorage)_.

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.TextureAppearance.Blacklist = {workspace.SpawnLocation.Decal} -- BLACKLISTING

ge:SetGraphic("TextureAppearance", false)
```

## *[option]()* ParticleRendering
<details>
<summary>Screenshot</summary>
<br>
<img src="https://user-images.githubusercontent.com/83262692/176996984-ffecbcfa-7a2e-4ba1-9ec2-c82b0c8f0e0b.png" width="820" height="460">
</details>

* If disabled, all particle effects _(ParticleEmitter, Smoke, Fire, Beam, Trail, Sparkles)_ will be disabled _(moved to ReplicatedStorage)_.

```lua
-- e.g.

local ge = require(game:GetService("ReplicatedStorage").GraphicsEditor).new()
ge.ParticleRendering.Blacklist = {workspace.Part1.Fire} -- BLACKLISTING

ge:SetGraphic("ParticleRendering", false)
```