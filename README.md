
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local VirtualInputManager = game:GetService("VirtualInputManager")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootpart = character:WaitForChild("HumanoidRootPart")

-- CONFIGS (Ajuste aqui)
getgenv().AutoFarm = true
getgenv().AutoBoss = true
getgenv().AutoRaid = true
getgenv().AutoMirage = true
getgenv().FruitSniper = true
getgenv().AutoHop = true  -- Hop se sem fruit boa
getgenv().CollectChests = true
getgenv().ESPFruits = true
getgenv().FlySpeed = 100
getgenv().WalkSpeed = 100

-- POSICOES IMPORTANTES (Sea 1/2/3 - Atual 2026)
local Teleports = {
    ["First Sea"] = CFrame.new(0, 100, 0),  -- Safe zone
    ["Second Sea"] = CFrame.new(-2000, 100, 0),
    ["Third Sea"] = CFrame.new(5000, 100, 0),
    ["Dough King"] = CFrame.new(-5000, 100, -5000),  -- Ajuste coords reais do seu server
    ["Rip Indra"] = CFrame.new(10000, 100, 10000),
    -- Adicione mais bosses/quests
}

-- FUNCOES BASE
local function TweenTo(cf)
    local tween = game:GetService("TweenService"):Create(rootpart, TweenInfo.new(1), {CFrame = cf})
    tween:Play()
    tween.Completed:Wait()
end

local function EquipTool(toolName)
    for _, tool in pairs(character:GetChildren()) do
        if tool:IsA("Tool") and tool.Name == toolName then
            humanoid:EquipTool(tool)
        end
    end
end

local function Attack()
    VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 1)
    wait(0.1)
    VirtualInputManager:SendMouseButtonEvent(0, 0, 0, false, game, 1)
end

local function GetClosestEnemy()
    local closest, dist = nil, math.huge
    for _, obj in pairs(Workspace.Enemies:GetChildren()) do
        if obj:FindFirstChild("Humanoid") and obj.Humanoid.Health > 0 then
            local magnitude = (rootpart.Position - obj.HumanoidRootPart.Position).Magnitude
            if magnitude < dist then
                closest = obj
                dist = magnitude
            end
        end
    end
    return closest
end

-- FLY
getgenv().Fly = false
local function Fly()
    local bg = Instance.new('BodyGyro', rootpart)
    local bv = Instance.new('BodyVelocity', rootpart)
    bg.MaxTorque = Vector3.new(9e9,9e9,9e9)
    bg.P = 9e4
    bg.D = 500
    bv.MaxForce = Vector3.new(9e9,9e9,9e9)
    bv.Velocity = Vector3.new(0,0,0)
    bv.P = 9e4
    local speed = FlySpeed
    spawn(function()
        repeat wait()
            if not getgenv().Fly then
                rootpart.Velocity = Vector3.new(0,0,0)
                break
            end
            local cam = Workspace.CurrentCamera.CFrame
            if game:GetService("UserInputService"):IsKeyDown(Enums.KeyCode.W) then
                bv.Velocity = cam.LookVector * speed
            end
            -- Add A S D Space Shift for full fly
        until not getgenv().Fly
        bg:Destroy()
        bv:Destroy()
    end)
end

-- ESP (Fruits/Players/Chests)
local function CreateESP(obj, text, color)
    local billboard = Instance.new("BillboardGui", obj:FindFirstChild("Head") or obj)
    billboard.Size = UDim2.new(0,100,0,50)
    billboard.StudsOffset = Vector3.new(0,2,0)
    billboard.AlwaysOnTop = true
    local label = Instance.new("TextLabel", billboard)
    label.Size = UDim2.new(1,0,1,0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = color
    label.TextStrokeTransparency = 0
    label.TextScaled = true
end

if ESPFruits then
    for _, fruit in pairs(Workspace:GetChildren()) do
        if fruit.Name:find("Fruit") then
            CreateESP(fruit, fruit.Name, Color3.new(0,1,0))
        end
    end
end

-- MAIN LOOPS
spawn(function()
    while AutoFarm do
        wait(0.5)
        local enemy = GetClosestEnemy()
        if enemy then
            TweenTo(enemy.HumanoidRootPart.CFrame * CFrame.new(0,5,0))
            EquipTool("Combat")  -- Ou sua melee
            Attack()
        end
        -- Auto Quest: Fire Remotes pra quests (ajuste nomes reais)
        ReplicatedStorage.Remotes.CommF_:InvokeServer("StartQuest")
    end
end)

spawn(function()
    while AutoBoss do
        wait(1)
        -- Tween pra boss positions
        for name, cf in pairs(Teleports) do
            TweenTo(cf)
            Attack()
        end
    end
end)

spawn(function()
    while FruitSniper do
        wait(0.1)
        for _, fruit in pairs(Workspace:GetChildren()) do
            if fruit:IsA("Tool") and fruit:FindFirstChild("Handle") then  -- Fruit
                TweenTo(fruit.Handle.CFrame)
                firetouchinterest(rootpart, fruit.Handle, 0)
                wait(0.1)
                firetouchinterest(rootpart, fruit.Handle, 1)
            end
        end
        if AutoHop and not goodFruit then  -- Defina goodFruit
            TeleportService:Teleport(game.PlaceId)
        end
    end
end)

spawn(function()
    while CollectChests do
        wait(0.5)
        for _, chest in pairs(Workspace:GetChildren()) do
            if chest.Name == "Chest" then
                TweenTo(chest.CFrame)
            end
        end
    end
end)

-- Speed/NoClip
humanoid.WalkSpeed = WalkSpeed
humanoid.JumpPower = 50
local noclip = false
spawn(function()
    while true do
        wait()
        if noclip then
            for _, part in pairs(character:GetChildren()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
end)
getgenv().NoClip = function(state) noclip = state end
NoClip(true)

-- Anti-AFK
spawn(function()
    while true do
        wait(60)
        local vu = game:GetService("VirtualUser")
        vu:CaptureController()
        vu:ClickButton2(Vector2.new())
    end
end)
