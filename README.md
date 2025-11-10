-- Ronaldo Hub | Blox Fruits
-- GUI Inspirado no Redz Hub
-- Otimizado para Mobile (Arceus X)

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local plr = Players.LocalPlayer
local char = plr.Character or plr.CharacterAdded:Wait()
local hum = char:WaitForChild("Humanoid")
local hrp = char:WaitForChild("HumanoidRootPart")

-- Detector de Sea
local function GetSea()
    if game.PlaceId == 2753915549 then return 1, "First Sea"
    elseif game.PlaceId == 4442272183 then return 2, "Second Sea"
    elseif game.PlaceId == 7449423635 then return 3, "Third Sea"
    end
    return 1, "First Sea"
end

local seaNum, seaName = GetSea()

-- Configurações
_G.Settings = {
    AutoFarmLevel = false,
    AutoKaitun = false,
    AutoFarmNearest = false,
    AutoFarmMastery = false,
    AutoFarmBone = false,
    AutoFarmCake = false,
    AutoFarmChest = false,
    AutoFarmBoss = false,
    AutoFarmMaterial = false,
    AutoBartilo = false,
    AutoRengoku = false,
    AutoHolyTorch = false,
    AutoSaber = false,
    AutoPole = false,
    AutoObservation = false,
    AutoRaceV2 = false,
    AutoRaceV3 = false,
    AutoRaceV4 = false,
    AutoSoulGuitar = false,
    AutoSharkmanKarate = false,
    AutoElectricClaw = false,
    AutoDeathStep = false,
    AutoDragonTalon = false,
    AutoSuperhuman = false,
    AutoGodhuman = false,
    AutoBuddySword = false,
    AutoDarkDagger = false,
    AutoTushita = false,
    AutoYama = false,
    AutoCursedDualKatana = false,
    AutoFarmElite = false,
    AutoFactoryRaid = false,
    AutoSeaBeast = false,
    AutoPiranha = false,
    AutoTerrorshark = false,
    AutoShip = false,
    AutoTrial = false,
    AutoMirageIsland = false,
    AutoAdvancedDungeon = false,
    FastAttack = false,
    BringMobs = false,
    SelectedWeapon = "Melee",
    SelectedQuest = nil,
    SelectedBoss = nil,
    KillAura = false,
    NoClip = false,
    InfiniteEnergy = false,
    AutoStats = false,
    MeleePoints = 0,
    DefensePoints = 0,
    SwordPoints = 0,
    GunPoints = 0,
    FruitPoints = 0,
    ESP = false,
    ESPChests = false,
    ESPFruits = false,
    ESPFlowers = false,
    WalkSpeed = 16,
    JumpPower = 50,
    Fly = false,
    FlySpeed = 1,
    CollectBerries = false,
    ServerHop = false,
}

-- UI Library
local Library = {}

function Library:CreateWindow(title)
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "RonaldoHub"
    ScreenGui.Parent = game.CoreGui
    ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    ScreenGui.ResetOnSpawn = false
    
    local MainFrame = Instance.new("Frame")
    MainFrame.Name = "MainFrame"
    MainFrame.Parent = ScreenGui
    MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    MainFrame.BorderSizePixel = 0
    MainFrame.Position = UDim2.new(0.3, 0, 0.2, 0)
    MainFrame.Size = UDim2.new(0, 650, 0, 450)
    MainFrame.Active = true
    MainFrame.Draggable = true
    
    local UICorner = Instance.new("UICorner")
    UICorner.CornerRadius = UDim.new(0, 8)
    UICorner.Parent = MainFrame
    
    local TopBar = Instance.new("Frame")
    TopBar.Name = "TopBar"
    TopBar.Parent = MainFrame
    TopBar.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    TopBar.BorderSizePixel = 0
    TopBar.Size = UDim2.new(1, 0, 0, 35)
    
    local TopCorner = Instance.new("UICorner")
    TopCorner.CornerRadius = UDim.new(0, 8)
    TopCorner.Parent = TopBar
    
    local Title = Instance.new("TextLabel")
    Title.Name = "Title"
    Title.Parent = TopBar
    Title.BackgroundTransparency = 1
    Title.Position = UDim2.new(0, 10, 0, 0)
    Title.Size = UDim2.new(0, 200, 1, 0)
    Title.Font = Enum.Font.GothamBold
    Title.Text = title
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.TextSize = 16
    Title.TextXAlignment = Enum.TextXAlignment.Left
    
    local CloseBtn = Instance.new("TextButton")
    CloseBtn.Name = "CloseBtn"
    CloseBtn.Parent = TopBar
    CloseBtn.BackgroundTransparency = 1
    CloseBtn.Position = UDim2.new(1, -35, 0, 0)
    CloseBtn.Size = UDim2.new(0, 35, 0, 35)
    CloseBtn.Font = Enum.Font.GothamBold
    CloseBtn.Text = "X"
    CloseBtn.TextColor3 = Color3.fromRGB(255, 85, 85)
    CloseBtn.TextSize = 18
    CloseBtn.MouseButton1Click:Connect(function()
        ScreenGui:Destroy()
    end)
    
    local Sidebar = Instance.new("Frame")
    Sidebar.Name = "Sidebar"
    Sidebar.Parent = MainFrame
    Sidebar.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    Sidebar.BorderSizePixel = 0
    Sidebar.Position = UDim2.new(0, 0, 0, 35)
    Sidebar.Size = UDim2.new(0, 180, 1, -35)
    
    local SidebarCorner = Instance.new("UICorner")
    SidebarCorner.CornerRadius = UDim.new(0, 8)
    SidebarCorner.Parent = Sidebar
    
    local SidebarList = Instance.new("UIListLayout")
    SidebarList.Parent = Sidebar
    SidebarList.SortOrder = Enum.SortOrder.LayoutOrder
    SidebarList.Padding = UDim.new(0, 2)
    
    local ContentFrame = Instance.new("Frame")
    ContentFrame.Name = "ContentFrame"
    ContentFrame.Parent = MainFrame
    ContentFrame.BackgroundTransparency = 1
    ContentFrame.Position = UDim2.new(0, 185, 0, 40)
    ContentFrame.Size = UDim2.new(1, -190, 1, -45)
    
    local Window = {}
    Window.Tabs = {}
    Window.CurrentTab = nil
    
    function Window:CreateTab(name, icon)
        local TabButton = Instance.new("TextButton")
        TabButton.Name = name
        TabButton.Parent = Sidebar
        TabButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
        TabButton.BorderSizePixel = 0
        TabButton.Size = UDim2.new(1, 0, 0, 40)
        TabButton.Font = Enum.Font.Gotham
        TabButton.Text = "  " .. (icon or "📋") .. "  " .. name
        TabButton.TextColor3 = Color3.fromRGB(200, 200, 200)
        TabButton.TextSize = 13
        TabButton.TextXAlignment = Enum.TextXAlignment.Left
        
        local TabCorner = Instance.new("UICorner")
        TabCorner.CornerRadius = UDim.new(0, 6)
        TabCorner.Parent = TabButton
        
        local TabContent = Instance.new("ScrollingFrame")
        TabContent.Name = name .. "Content"
        TabContent.Parent = ContentFrame
        TabContent.BackgroundTransparency = 1
        TabContent.BorderSizePixel = 0
        TabContent.Size = UDim2.new(1, 0, 1, 0)
        TabContent.CanvasSize = UDim2.new(0, 0, 0, 0)
        TabContent.ScrollBarThickness = 4
        TabContent.Visible = false
        TabContent.ScrollBarImageColor3 = Color3.fromRGB(80, 80, 80)
        
        local ContentList = Instance.new("UIListLayout")
        ContentList.Parent = TabContent
        ContentList.SortOrder = Enum.SortOrder.LayoutOrder
        ContentList.Padding = UDim.new(0, 5)
        
        ContentList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            TabContent.CanvasSize = UDim2.new(0, 0, 0, ContentList.AbsoluteContentSize.Y + 10)
        end)
        
        TabButton.MouseButton1Click:Connect(function()
            for _, tab in pairs(Window.Tabs) do
                tab.Content.Visible = false
                tab.Button.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
                tab.Button.TextColor3 = Color3.fromRGB(200, 200, 200)
            end
            TabContent.Visible = true
            TabButton.BackgroundColor3 = Color3.fromRGB(255, 140, 50)
            TabButton.TextColor3 = Color3.fromRGB(255, 255, 255)
            Window.CurrentTab = Tab
        end)
        
        local Tab = {}
        Tab.Content = TabContent
        Tab.Button = TabButton
        
        function Tab:CreateSection(text)
            local Section = Instance.new("Frame")
            Section.Name = "Section"
            Section.Parent = TabContent
            Section.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            Section.BorderSizePixel = 0
            Section.Size = UDim2.new(1, -10, 0, 35)
            
            local SectionCorner = Instance.new("UICorner")
            SectionCorner.CornerRadius = UDim.new(0, 6)
            SectionCorner.Parent = Section
            
            local SectionLabel = Instance.new("TextLabel")
            SectionLabel.Parent = Section
            SectionLabel.BackgroundTransparency = 1
            SectionLabel.Size = UDim2.new(1, -10, 1, 0)
            SectionLabel.Position = UDim2.new(0, 10, 0, 0)
            SectionLabel.Font = Enum.Font.GothamBold
            SectionLabel.Text = text
            SectionLabel.TextColor3 = Color3.fromRGB(255, 140, 50)
            SectionLabel.TextSize = 14
            SectionLabel.TextXAlignment = Enum.TextXAlignment.Left
            
            return Section
        end
        
        function Tab:CreateToggle(name, default, callback)
            local Toggle = Instance.new("Frame")
            Toggle.Name = "Toggle"
            Toggle.Parent = TabContent
            Toggle.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
            Toggle.BorderSizePixel = 0
            Toggle.Size = UDim2.new(1, -10, 0, 35)
            
            local ToggleCorner = Instance.new("UICorner")
            ToggleCorner.CornerRadius = UDim.new(0, 6)
            ToggleCorner.Parent = Toggle
            
            local ToggleLabel = Instance.new("TextLabel")
            ToggleLabel.Parent = Toggle
            ToggleLabel.BackgroundTransparency = 1
            ToggleLabel.Position = UDim2.new(0, 10, 0, 0)
            ToggleLabel.Size = UDim2.new(1, -50, 1, 0)
            ToggleLabel.Font = Enum.Font.Gotham
            ToggleLabel.Text = name
            ToggleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
            ToggleLabel.TextSize = 12
            ToggleLabel.TextXAlignment = Enum.TextXAlignment.Left
            
            local ToggleButton = Instance.new("TextButton")
            ToggleButton.Parent = Toggle
            ToggleButton.BackgroundColor3 = default and Color3.fromRGB(255, 140, 50) or Color3.fromRGB(50, 50, 50)
            ToggleButton.BorderSizePixel = 0
            ToggleButton.Position = UDim2.new(1, -35, 0.5, -10)
            ToggleButton.Size = UDim2.new(0, 30, 0, 20)
            ToggleButton.Text = ""
            
            local ButtonCorner = Instance.new("UICorner")
            ButtonCorner.CornerRadius = UDim.new(1, 0)
            ButtonCorner.Parent = ToggleButton
            
            local toggled = default
            ToggleButton.MouseButton1Click:Connect(function()
                toggled = not toggled
                ToggleButton.BackgroundColor3 = toggled and Color3.fromRGB(255, 140, 50) or Color3.fromRGB(50, 50, 50)
                callback(toggled)
            end)
            
            return Toggle
        end
        
        function Tab:CreateDropdown(name, options, callback)
            local Dropdown = Instance.new("Frame")
            Dropdown.Name = "Dropdown"
            Dropdown.Parent = TabContent
            Dropdown.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
            Dropdown.BorderSizePixel = 0
            Dropdown.Size = UDim2.new(1, -10, 0, 35)
            Dropdown.ClipsDescendants = true
            
            local DropdownCorner = Instance.new("UICorner")
            DropdownCorner.CornerRadius = UDim.new(0, 6)
            DropdownCorner.Parent = Dropdown
            
            local DropdownLabel = Instance.new("TextLabel")
            DropdownLabel.Parent = Dropdown
            DropdownLabel.BackgroundTransparency = 1
            DropdownLabel.Position = UDim2.new(0, 10, 0, 0)
            DropdownLabel.Size = UDim2.new(1, -30, 0, 35)
            DropdownLabel.Font = Enum.Font.Gotham
            DropdownLabel.Text = name .. ": " .. (options[1] or "None")
            DropdownLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
            DropdownLabel.TextSize = 12
            DropdownLabel.TextXAlignment = Enum.TextXAlignment.Left
            
            local DropdownButton = Instance.new("TextButton")
            DropdownButton.Parent = Dropdown
            DropdownButton.BackgroundTransparency = 1
            DropdownButton.Position = UDim2.new(1, -25, 0, 0)
            DropdownButton.Size = UDim2.new(0, 25, 0, 35)
            DropdownButton.Font = Enum.Font.GothamBold
            DropdownButton.Text = "▼"
            DropdownButton.TextColor3 = Color3.fromRGB(255, 140, 50)
            DropdownButton.TextSize = 12
            
            local OptionsList = Instance.new("Frame")
            OptionsList.Name = "OptionsList"
            OptionsList.Parent = Dropdown
            OptionsList.BackgroundTransparency = 1
            OptionsList.Position = UDim2.new(0, 0, 0, 35)
            OptionsList.Size = UDim2.new(1, 0, 0, 0)
            
            local opened = false
            DropdownButton.MouseButton1Click:Connect(function()
                opened = not opened
                if opened then
                    Dropdown.Size = UDim2.new(1, -10, 0, 35 + (#options * 30))
                    DropdownButton.Text = "▲"
                else
                    Dropdown.Size = UDim2.new(1, -10, 0, 35)
                    DropdownButton.Text = "▼"
                end
            end)
            
            for i, option in ipairs(options) do
                local OptionButton = Instance.new("TextButton")
                OptionButton.Parent = OptionsList
                OptionButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
                OptionButton.BorderSizePixel = 0
                OptionButton.Position = UDim2.new(0, 5, 0, (i-1) * 30)
                OptionButton.Size = UDim2.new(1, -10, 0, 28)
                OptionButton.Font = Enum.Font.Gotham
                OptionButton.Text = option
                OptionButton.TextColor3 = Color3.fromRGB(200, 200, 200)
                OptionButton.TextSize = 11
                
                local OptionCorner = Instance.new("UICorner")
                OptionCorner.CornerRadius = UDim.new(0, 4)
                OptionCorner.Parent = OptionButton
                
                OptionButton.MouseButton1Click:Connect(function()
                    DropdownLabel.Text = name .. ": " .. option
                    Dropdown.Size = UDim2.new(1, -10, 0, 35)
                    DropdownButton.Text = "▼"
                    opened = false
                    callback(option)
                end)
            end
            
            return Dropdown
        end
        
        function Tab:CreateButton(name, callback)
            local Button = Instance.new("TextButton")
            Button.Name = "Button"
            Button.Parent = TabContent
            Button.BackgroundColor3 = Color3.fromRGB(255, 140, 50)
            Button.BorderSizePixel = 0
            Button.Size = UDim2.new(1, -10, 0, 35)
            Button.Font = Enum.Font.GothamBold
            Button.Text = name
            Button.TextColor3 = Color3.fromRGB(255, 255, 255)
            Button.TextSize = 12
            
            local ButtonCorner = Instance.new("UICorner")
            ButtonCorner.CornerRadius = UDim.new(0, 6)
            ButtonCorner.Parent = Button
            
            Button.MouseButton1Click:Connect(callback)
            
            return Button
        end
        
        table.insert(Window.Tabs, Tab)
        if #Window.Tabs == 1 then
            TabButton.MouseButton1Click:Fire()
        end
        
        return Tab
    end
    
    return Window
end

-- Criar GUI
local Window = Library:CreateWindow("Ronaldo Hub | " .. seaName)

-- Farm Tab
local FarmTab = Window:CreateTab("Farm", "🏠")

FarmTab:CreateSection("Farm Mode")

local weaponOptions = {"Melee", "Sword", "Gun", "Devil Fruit"}
FarmTab:CreateDropdown("Select Weapon", weaponOptions, function(opt)
    _G.Settings.SelectedWeapon = opt
end)

FarmTab:CreateSection("Farming")

FarmTab:CreateToggle("Auto Farm Level", false, function(val)
    _G.Settings.AutoFarmLevel = val
end)

FarmTab:CreateToggle("Auto Kaitun", false, function(val)
    _G.Settings.AutoKaitun = val
end)

FarmTab:CreateToggle("Auto Farm Nearest", false, function(val)
    _G.Settings.AutoFarmNearest = val
end)

FarmTab:CreateToggle("Auto Farm Mastery", false, function(val)
    _G.Settings.AutoFarmMastery = val
end)

FarmTab:CreateToggle("Fast Attack", false, function(val)
    _G.Settings.FastAttack = val
end)

FarmTab:CreateToggle("Bring Mobs", false, function(val)
    _G.Settings.BringMobs = val
end)

FarmTab:CreateSection("Auto Farm Materials")

FarmTab:CreateToggle("Auto Farm Bone", false, function(val)
    _G.Settings.AutoFarmBone = val
end)

FarmTab:CreateToggle("Auto Farm Cake Prince", false, function(val)
    _G.Settings.AutoFarmCake = val
end)

FarmTab:CreateToggle("Auto Farm Chest", false, function(val)
    _G.Settings.AutoFarmChest = val
end)

FarmTab:CreateToggle("Auto Farm Boss", false, function(val)
    _G.Settings.AutoFarmBoss = val
end)

FarmTab:CreateToggle("Auto Farm Material", false, function(val)
    _G.Settings.AutoFarmMaterial = val
end)

FarmTab:CreateSection("Berry")

FarmTab:CreateToggle("Collect Berries", false, function(val)
    _G.Settings.CollectBerries = val
end)

FarmTab:CreateToggle("Auto Server Hop", false, function(val)
    _G.Settings.ServerHop = val
end)

-- Quest/Item Tab
local QuestTab = Window:CreateTab("Quest/Item", "⚔️")

QuestTab:CreateSection("Second Sea Quests")

QuestTab:CreateToggle("Auto Bartilo Quest", false, function(val)
    _G.Settings.AutoBartilo = val
end)

QuestTab:CreateToggle("Auto Rengoku", false, function(val)
    _G.Settings.AutoRengoku = val
end)

QuestTab:CreateToggle("Auto Holy Torch", false, function(val)
    _G.Settings.AutoHolyTorch = val
end)

QuestTab:CreateSection("Third Sea Quests")

QuestTab:CreateToggle("Auto Soul Guitar", false, function(val)
    _G.Settings.AutoSoulGuitar = val
end)

QuestTab:CreateToggle("Auto Buddy Sword", false, function(val)
    _G.Settings.AutoBuddySword = val
end)

QuestTab:CreateToggle("Auto Dark Dagger", false, function(val)
    _G.Settings.AutoDarkDagger = val
end)

QuestTab:CreateToggle("Auto Tushita", false, function(val)
    _G.Settings.AutoTushita = val
end)

QuestTab:CreateToggle("Auto Cursed Dual Katana", false, function(val)
    _G.Settings.AutoCursedDualKatana = val
end)

QuestTab:CreateSection("First Sea Quests")

QuestTab:CreateToggle("Auto Saber", false, function(val)
    _G.Settings.AutoSaber = val
end)

QuestTab:CreateToggle("Auto Pole V1", false, function(val)
    _G.Settings.AutoPole = val
end)

-- Race/Mirage Tab
local RaceTab = Window:CreateTab("Race/Mirage", "👤")

RaceTab:CreateSection("Race V2-V4")

RaceTab:CreateToggle("Auto Race V2", false, function(val)
    _G.Settings.AutoRaceV2 = val
end)

RaceTab:CreateToggle("Auto Race V3", false, function(val)
    _G.Settings.AutoRaceV3 = val
end)

RaceTab:CreateToggle("Auto Race V4", false, function(val)
    _G.Settings.AutoRaceV4 = val
end)

RaceTab:CreateSection("Mirage Island")

RaceTab:CreateToggle("Auto Find Mirage Island", false, function(val)
    _G.Settings.AutoMirageIsland = val
end)

RaceTab:CreateToggle("Auto Advanced Dungeon", false, function(val)
    _G.Settings.AutoAdvancedDungeon = val
end)

-- Combat Tab
local CombatTab = Window:CreateTab("Combat", "⚡")

CombatTab:CreateSection("Fighting Styles")

CombatTab:CreateToggle("Auto Superhuman", false, function(val)
    _G.Settings.AutoSuperhuman = val
end)

CombatTab:CreateToggle("Auto Electric Claw", false, function(val)
    _G.Settings.AutoElectricClaw = val
end)

CombatTab:CreateToggle("Auto Death Step", false, function(val)
    _G.Settings.AutoDeathStep = val
end)

CombatTab:CreateToggle("Auto Sharkman Karate", false, function(val)
    _G.Settings.AutoSharkmanKarate = val
end)

CombatTab:CreateToggle("Auto Dragon Talon", false, function(val)
    _G.Settings.AutoDragonTalon = val
end)

CombatTab:CreateToggle("Auto Godhuman", false, function(val)
    _G.Settings.AutoGodhuman = val
end)

CombatTab:Create
