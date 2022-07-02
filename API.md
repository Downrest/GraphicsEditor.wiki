![graphicseditor](https://user-images.githubusercontent.com/83262692/170195698-e60e1b88-5e48-4854-8325-48b795db06b9.png)

# API

## *[function](https://developer.roblox.com/en-us/articles/Function)* GraphicsEditor.new(): [metatable](https://developer.roblox.com/en-us/articles/Metatables)
* Returns a metatable that stores the settings for GraphicsEditor

```lua
-- e.g.

local ge = require(game.ReplicatedStorage.GraphicsEditor).new()
```

## *[function](https://developer.roblox.com/en-us/articles/Function)* GraphicsEditor:SetOption(option: any, state: [boolean](https://developer.roblox.com/en-us/articles/Boolean))
* Toggles a graphics option

```lua
-- e.g.

ge:SetOption(ge.ParticleRendering, false)
```