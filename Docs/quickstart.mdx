## Installation

Load Mirage into your script using `loadstring`:

```lua
local Mirage = loadstring(game:HttpGet("YOUR_RAW_URL_HERE"))()
```

---

## Minimal Example

```lua
local Mirage = loadstring(game:HttpGet("YOUR_RAW_URL_HERE"))()

-- 1. Create Window
local Window = Mirage:CreateWindow({
    Name = "Mirage UI",
    Width = 660,
    Height = 400,
    ToggleUIKeybind = Enum.KeyCode.RightShift,
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "MirageConfig",
        FileName = "Settings"
    }
})

-- 2. Create Tab (Icons powered by Fluent / Molto)
local MainTab = Window:CreateTab({
    Name = "Main",
    Title = "Main Features",
    Icon = "home-24-filled"
})

-- 3. Add Elements
MainTab:CreateSection("Combat")

MainTab:CreateToggle({
    Name = "Kill Aura",
    CurrentValue = false,
    Flag = "KillAura",
    Callback = function(Value)
        print("Kill Aura:", Value)
    end
})

MainTab:CreateSlider({
    Name = "WalkSpeed",
    Range = {16, 250},
    Increment = 1,
    Suffix = "studs",
    CurrentValue = 16,
    Flag = "SpeedSlider",
    Callback = function(Value)
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = Value
    end
})

MainTab:CreateButton({
    Name = "Reset Character",
    Callback = function()
        game.Players.LocalPlayer.Character:BreakJoints()
    end
})

-- Send a Notification
Mirage:Notify({
    Title = "Loaded",
    Content = "Mirage UI initialized successfully.",
    Duration = 3
})
```

---

## Window Options

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Name` | `string` | `"Mirage"` | Title shown on the top bar & minimize pill. |
| `Width` | `number` | `660` | Starting window width (Min: 560, Max: 1100). |
| `Height` | `number` | `400` | Starting window height (Min: 300, Max: 800). |
| `Blur` | `boolean` | `true` | Enables camera background blur when open. |
| `ToggleUIKeybind` | `KeyCode` / `string` | `RightShift` | Key to show/hide the window. |
| `ConfigurationSaving` | `table` | `nil` | Auto-saving options (`Enabled`, `FolderName`, `FileName`). |

---

## Elements

All elements are created using `Tab:Create<Element>(options)`.

### Button
```lua
local Button = Tab:CreateButton({
    Name = "Click Me",
    Callback = function()
        print("Pressed")
    end
})

Button:Set("New Button Label")
```

### Toggle
```lua
local Toggle = Tab:CreateToggle({
    Name = "Godmode",
    CurrentValue = false,
    Flag = "GodmodeToggle",
    Callback = function(State)
        print("Toggled:", State)
    end
})

Toggle:Set(true) -- Update programmatically
```

### Slider
```lua
local Slider = Tab:CreateSlider({
    Name = "FOV",
    Range = {30, 120},
    Increment = 1,
    Suffix = "°",
    CurrentValue = 70,
    Flag = "FOVSlider",
    Callback = function(Value)
        workspace.CurrentCamera.FieldOfView = Value
    end
})

Slider:Set(90)
```

### Input (Text Box)
```lua
local Input = Tab:CreateInput({
    Name = "Teleport To",
    PlaceholderText = "Player username...",
    RemoveTextAfterFocusLost = false,
    Flag = "TeleportTarget",
    Callback = function(Text)
        print("Input submitted:", Text)
    end
})

Input:Set("fivexyy")
```

### Dropdown
```lua
local Dropdown = Tab:CreateDropdown({
    Name = "Target Mode",
    Options = {"Closest", "Lowest HP", "Random"},
    CurrentOption = "Closest", -- or {"Closest"}
    MultipleOptions = false,
    Flag = "TargetMode",
    Callback = function(SelectedList)
        print("Selected:", SelectedList[1])
    end
})

Dropdown:Set("Lowest HP")
Dropdown:Refresh({"Closest", "Lowest HP", "Random", "Cursor"})
```

### Color Picker
```lua
local ColorPicker = Tab:CreateColorPicker({
    Name = "ESP Color",
    Color = Color3.fromRGB(255, 0, 128),
    Flag = "ESPColor",
    Callback = function(Color)
        print("Hex:", Color:ToHex())
    end
})

ColorPicker:Set(Color3.fromRGB(0, 255, 0))
```

### Keybind
```lua
local Keybind = Tab:CreateKeybind({
    Name = "Fly Key",
    CurrentKeybind = "F",
    HoldToInteract = false, -- If true, returns true on hold and false on release
    Flag = "FlyKey",
    Callback = function(State)
        print("Key pressed or hold state:", State)
    end
})

Keybind:Set("X")
```

### Visual Helpers
```lua
Tab:CreateSection("Section Name")
Tab:CreateDivider()
local Label = Tab:CreateLabel("Static status text")
Label:Set("Updated status")

local Paragraph = Tab:CreateParagraph({
    Title = "Information",
    Content = "Mirage UI is loaded and ready to use."
})
Paragraph:Set({ Title = "New Title", Content = "Updated message body." })
```

---

## Notifications

Display toast notifications in the bottom-right corner:

```lua
Mirage:Notify({
    Title = "Alert",
    Content = "Operation completed.",
    Duration = 4 -- Seconds
})
```

---

## Themes & Config

### Themes
Built-in themes: `Dark`, `Midnight`, `Ocean`, `Forest`, `Amethyst`, `Crimson`, `Amber`.

```lua
Mirage:SetTheme("Midnight")
```

### Config Saving
Configs automatically save after values change if enabled in `CreateWindow`:

```lua
Mirage:SaveConfiguration()
Mirage:LoadConfiguration()
```
```
