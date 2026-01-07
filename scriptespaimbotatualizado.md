-- gustavo6cm - ESP & Aimbot (x2zu Stellar UI Edition)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local ESPEnabled = false
local AimbotEnabled = false
local HoldingE = false
local FOV = 150
local SmoothLevel = 50
local FOVCircleVisible = true

local ESPBoxes = {}
local fovCircle = Drawing.new("Circle")

fovCircle.Thickness = 2
fovCircle.NumSides = 100
fovCircle.Color = Color3.fromRGB(255, 255, 255)
fovCircle.Filled = false
fovCircle.Transparency = 1
fovCircle.Visible = false

local function GetSmoothness(level)
    return 1 - (level / 100) * 0.99
end
local Smoothness = GetSmoothness(SmoothLevel)

-- Criar ESP
local function CreateESP(player)
    if player == LocalPlayer then return end
    local box = Drawing.new("Square")
    box.Thickness = 2
    box.Color = Color3.fromRGB(255, 255, 255)
    box.Filled = false
    box.Transparency = 1
    box.Visible = false
    ESPBoxes[player] = box
end

-- Atualizar ESP
local function UpdateESP()
    for player, box in pairs(ESPBoxes) do
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart")
            and player.Character:FindFirstChild("Head")
            and player.Character:FindFirstChild("Humanoid")
            and player.Character.Humanoid.Health > 0 then

            local root = player.Character.HumanoidRootPart
            local head = player.Character.Head
            local vector, onScreen = Camera:WorldToViewportPoint(root.Position)

            if onScreen then
                local height = (root.Position - head.Position).Magnitude + head.Size.Y
                local boxSize = Vector2.new(2000 / vector.Z, height * 1000 / vector.Z)
                box.Size = boxSize
                box.Position = Vector2.new(vector.X - boxSize.X / 2, vector.Y - boxSize.Y / 2)
                box.Visible = true
            else
                box.Visible = false
            end
        else
            box.Visible = false
        end
    end
end

-- Jogador mais próximo
local function GetClosestPlayer()
    local closestDist = math.huge
    local closestPlayer = nil
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head")
            and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then

            local head = player.Character.Head
            local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)

            if onScreen then
                local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                if dist < closestDist and dist < FOV then
                    closestDist = dist
                    closestPlayer = player
                end
            end
        end
    end
    return closestPlayer
end

-- Aim
local function AimAt(targetPos, smoothness)
    local currentCFrame = Camera.CFrame
    local targetCFrame = CFrame.lookAt(currentCFrame.Position, targetPos)
    Camera.CFrame = currentCFrame:Lerp(targetCFrame, smoothness)
end

-- Eventos de jogadores
Players.PlayerAdded:Connect(CreateESP)
Players.PlayerRemoving:Connect(function(player)
    if ESPBoxes[player] then
        ESPBoxes[player]:Remove()
        ESPBoxes[player] = nil
    end
end)
for _, player in ipairs(Players:GetPlayers()) do
    CreateESP(player)
end

-- Loop principal
RunService.RenderStepped:Connect(function()
    if ESPEnabled then
        UpdateESP()
    end

    if AimbotEnabled then
        local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        fovCircle.Position = center
        fovCircle.Radius = FOV
        fovCircle.Visible = FOVCircleVisible

        if HoldingE then
            local closestPlayer = GetClosestPlayer()
            if closestPlayer then
                AimAt(closestPlayer.Character.Head.Position, Smoothness)
            end
        end
    else
        fovCircle.Visible = false
    end
end)

-- Input E
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.E then
        HoldingE = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.E then
        HoldingE = false
    end
end)

-- ===================================
-- x2zu Stellar UI - gustavo6cm Edition
-- ===================================

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/x2zu/OPEN-SOURCE-UI-ROBLOX/refs/heads/main/X2ZU%20UI%20ROBLOX%20OPEN%20SOURCE/DummyUi-leak-by-x2zu/fetching-main/Tools/Framework.luau"))()

local Window = Library:Window({
    Title = "gustavo6cm",
    Desc = "on top",
    Icon = 105059922903197,
    Theme = "Dark",
    Config = {
        Keybind = Enum.KeyCode.LeftControl,
        Size = UDim2.new(0, 520, 0, 420)
    },
    CloseUIButton = {
        Enabled = true,
        Text = "gustavo6cm"
    }
})

-- Aba ESP
local ESPTab = Window:Tab({Title = "ESP", Icon = "star"}) do
    ESPTab:Section({Title = "ESP Box"})

    ESPTab:Toggle({
        Title = "Ativar ESP",
        Desc = "Mostra caixas brancas em todos os jogadores",
        Value = false,
        Callback = function(v)
            ESPEnabled = v
        end
    })
end

-- Aba Aimbot
local AimbotTab = Window:Tab({Title = "Aimbot", Icon = "crosshair"}) do
    AimbotTab:Section({Title = "Configurações do Aimbot"})

    AimbotTab:Toggle({
        Title = "Ativar Aimbot",
        Desc = "Mira automaticamente no mais próximo (segure E)",
        Value = false,
        Callback = function(v)
            AimbotEnabled = v
        end
    })

    AimbotTab:Toggle({
        Title = "Mostrar Círculo FOV",
        Desc = "Exibe o alcance do aimbot na tela",
        Value = true,
        Callback = function(v)
            FOVCircleVisible = v
        end
    })

    AimbotTab:Slider({
        Title = "Tamanho do FOV",
        Min = 50,
        Max = 500,
        Rounding = 1,
        Value = 150,
        Callback = function(val)
            FOV = val
        end
    })

    AimbotTab:Slider({
        Title = "Smoothness",
        Min = 0,
        Max = 100,
        Rounding = 0,
        Value = 50,
        Callback = function(val)
            SmoothLevel = val
            Smoothness = GetSmoothness(val)
        end
    })

    AimbotTab:Section({Title = "Informações"})
    AimbotTab:Label("0 = snap (instantâneo)")
    AimbotTab:Label("100 = bem suave e legit")
    AimbotTab:Label("Segure E para ativar o aim")
end
