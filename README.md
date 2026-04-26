--[[
    KZ COMMUNITY - BLOX FRUITS PVP SCRIPT
    Compatível com XENO EXECUTOR
    Interface Vermelha + Aimbot + Macro
    PAINEL ABRE/FECHA COM TECLA M
--]]

-- Aguardar o jogo carregar completamente
repeat wait() until game:IsLoaded()
wait(1)

-- Verificar se o Xeno está rodando
local XenoLoaded = pcall(function()
    return getgenv().XenoVersion
end)

print("🚀 Carregando KZ COMMUNITY no Xeno...")

-- Carregar biblioteca GUI (compatível com Xeno)
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/UILibrary.lua"))()

-- VARIÁVEIS DO SCRIPT
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualInput = game:GetService("VirtualInput")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- CONFIGURAÇÕES
local Settings = {
    Enabled = false,
    Range = 150,
    Smoothness = 0.3,
    AimPart = "Head",
    AutoShoot = true,
    TeamCheck = true,
    FOV = {
        Enabled = true,
        Size = 200,
        Color = Color3.fromRGB(255, 0, 0)
    },
    Macro = {
        Enabled = false,
        Skills = {"Z", "X", "C", "V"},
        DelayBetweenSkills = 0.5,
        RepeatInterval = 3
    }
}

local currentTarget = nil
local isMacroRunning = false
local fovCircle = nil
local isPanelOpen = true
local mainWindow = nil

-- CRIAR INTERFACE VERMELHA KZ COMMUNITY
mainWindow = Library:CreateWindow("KZ COMMUNITY", Color3.fromRGB(200, 0, 0))

local MainTab = mainWindow:CreateTab("⚔️ PVP")
local SettingsTab = mainWindow:CreateTab("⚙️ Configurações")
local MacroTab = mainWindow:CreateTab("🎮 Macro")
local VisualsTab = mainWindow:CreateTab("👁️ Visuais")
local CreditsTab = mainWindow:CreateTab("📜 Créditos")

-- ABA PRINCIPAL
MainTab:CreateLabel("🎯 AIMBOT AUTOMÁTICO | XENO")
MainTab:CreateToggle("Ativar Aimbot", Settings.Enabled, function(state)
    Settings.Enabled = state
    if not state then
        currentTarget = nil
        isMacroRunning = false
    elseif Settings.Macro.Enabled and not isMacroRunning then
        task.spawn(startMacroLoop)
    end
end)

MainTab:CreateSlider("Alcance Máximo", 50, 300, Settings.Range, function(value)
    Settings.Range = value
end)

MainTab:CreateSlider("Suavidade da Mira", 0.1, 0.8, Settings.Smoothness, function(value)
    Settings.Smoothness = value
end)

MainTab:CreateDropdown("Parte do Corpo", {"Head", "Torso", "HumanoidRootPart"}, function(option)
    Settings.AimPart = option
end)

MainTab:CreateToggle("Auto Disparo", Settings.AutoShoot, function(state)
    Settings.AutoShoot = state
end)

MainTab:CreateToggle("Verificar Time", Settings.TeamCheck, function(state)
    Settings.TeamCheck = state
end)

MainTab:CreateLabel("📌 Pressione M para abrir/fechar o painel")
MainTab:CreateLabel("📌 Pressione INSERT para ligar/desligar aimbot")

-- ABA CONFIGURAÇÕES
SettingsTab:CreateLabel("🎨 CÍRCULO DE MIRA")
SettingsTab:CreateToggle("Ativar Círculo FOV", Settings.FOV.Enabled, function(state)
    Settings.FOV.Enabled = state
    if state and not fovCircle then
        createFOVCircle()
    elseif not state and fovCircle then
        pcall(function() fovCircle.Parent:Destroy() end)
        fovCircle = nil
    end
end)

SettingsTab:CreateSlider("Tamanho do Círculo", 50, 400, Settings.FOV.Size, function(value)
    Settings.FOV.Size = value
    updateFOVCircle()
end)

SettingsTab:CreateColorPicker("Cor do Círculo", Settings.FOV.Color, function(color)
    Settings.FOV.Color = color
    if fovCircle then
        fovCircle.BorderColor3 = color
    end
end)

SettingsTab:CreateLabel("🔧 OUTRAS CONFIGURAÇÕES")
SettingsTab:CreateButton("Resetar Configurações", function()
    Settings.Range = 150
    Settings.Smoothness = 0.3
    Settings.AimPart = "Head"
    Settings.AutoShoot = true
    Settings.TeamCheck = true
    Settings.FOV.Size = 200
    Settings.FOV.Color = Color3.fromRGB(255, 0, 0)
    print("⚙️ Configurações resetadas!")
end)

-- ABA MACRO
MacroTab:CreateLabel("🤖 MACRO DE HABILIDADES")
MacroTab:CreateToggle("Ativar Macro", Settings.Macro.Enabled, function(state)
    Settings.Macro.Enabled = state
    if state and Settings.Enabled then
        task.spawn(startMacroLoop)
    elseif not state then
        isMacroRunning = false
    end
end)

MacroTab:CreateTextBox("Skill 1 (Tecla)", "Z", function(text)
    if #text == 1 then
        Settings.Macro.Skills[1] = string.upper(text)
    end
end)

MacroTab:CreateTextBox("Skill 2 (Tecla)", "X", function(text)
    if #text == 1 then
        Settings.Macro.Skills[2] = string.upper(text)
    end
end)

MacroTab:CreateTextBox("Skill 3 (Tecla)", "C", function(text)
    if #text == 1 then
        Settings.Macro.Skills[3] = string.upper(text)
    end
end)

MacroTab:CreateTextBox("Skill 4 (Ultimate)", "V", function(text)
    if #text == 1 then
        Settings.Macro.Skills[4] = string.upper(text)
    end
end)

MacroTab:CreateSlider("Delay entre Skills (s)", 0.1, 2, Settings.Macro.DelayBetweenSkills, function(value)
    Settings.Macro.DelayBetweenSkills = value
end)

MacroTab:CreateSlider("Intervalo do Combo (s)", 1, 10, Settings.Macro.RepeatInterval, function(value)
    Settings.Macro.RepeatInterval = value
end)

-- ABA VISUAIS
VisualsTab:CreateLabel("🎨 INTERFACE KZ COMMUNITY")
VisualsTab:CreateButton("Remover Fundo da Interface", function()
    for _, v in pairs(game.CoreGui:GetChildren()) do
        if v.Name == "KavoUi" then
            v.BackgroundTransparency = 1
        end
    end
end)

VisualsTab:CreateButton("Resetar Interface", function()
    for _, v in pairs(game.CoreGui:GetChildren()) do
        if v.Name == "KavoUi" then
            pcall(function() v:Destroy() end)
        end
    end
    print("🔄 Interface recarregada!")
end)

VisualsTab:CreateLabel("⭐ KZ COMMUNITY - Xeno Edition")
VisualsTab:CreateLabel("⌨️ Tecla M: Abrir/Fechar Painel")
VisualsTab:CreateLabel("⌨️ Tecla Insert: Ligar/Desligar Aimbot")

-- ABA CRÉDITOS
CreditsTab:CreateLabel("👑 KZ COMMUNITY")
CreditsTab:CreateLabel("Versão: 4.0 | Xeno Compatível")
CreditsTab:CreateLabel("Desenvolvido por: KZ Team")
CreditsTab:CreateLabel(" ")
CreditsTab:CreateLabel("📌 Funcionalidades:")
CreditsTab:CreateLabel("• Aimbot automático")
CreditsTab:CreateLabel("• Macro de skills")
CreditsTab:CreateLabel("• Sistema de mira suave")
CreditsTab:CreateLabel("• Círculo FOV personalizável")
CreditsTab:CreateLabel("• Otimizado para XENO")
CreditsTab:CreateLabel(" ")
CreditsTab:CreateLabel("🔴 Use com responsabilidade!")

-- ============================================
-- FUNÇÕES DO AIMBOT
-- ============================================

function createFOVCircle()
    if not Settings.FOV.Enabled then return end
    
    pcall(function()
        local screenGui = Instance.new("ScreenGui")
        screenGui.Name = "KZHUB_FOV"
        screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
        
        fovCircle = Instance.new("Frame")
        fovCircle.Size = UDim2.new(0, Settings.FOV.Size * 2, 0, Settings.FOV.Size * 2)
        fovCircle.Position = UDim2.new(0.5, -Settings.FOV.Size, 0.5, -Settings.FOV.Size)
        fovCircle.BackgroundTransparency = 1
        fovCircle.BorderSizePixel = 3
        fovCircle.BorderColor3 = Settings.FOV.Color
        fovCircle.BackgroundColor3 = Settings.FOV.Color
        fovCircle.Parent = screenGui
        
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(1, 0)
        corner.Parent = fovCircle
        
        spawn(function()
            while fovCircle and Settings.FOV.Enabled do
                wait(0.1)
                pcall(function()
                    fovCircle.BorderSizePixel = 2 + math.sin(tick() * 5) * 1
                end)
            end
        end)
    end)
end

function updateFOVCircle()
    if fovCircle and Settings.FOV.Enabled then
        pcall(function()
            fovCircle.Size = UDim2.new(0, Settings.FOV.Size * 2, 0, Settings.FOV.Size * 2)
            fovCircle.Position = UDim2.new(0.5, -Settings.FOV.Size, 0.5, -Settings.FOV.Size)
        end)
    end
end

function getClosestPlayerInFOV()
    local closestPlayer = nil
    local shortestDist = Settings.Range
    local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(Settings.AimPart) then
            if Settings.TeamCheck and LocalPlayer.Team and player.Team == LocalPlayer.Team then
                goto continue
            end
            
            local targetPos, onScreen = Camera:WorldToViewportPoint(player.Character[Settings.AimPart].Position)
            
            if onScreen then
                local screenPos = Vector2.new(targetPos.X, targetPos.Y)
                local distToCenter = (screenPos - centerScreen).Magnitude
                
                if distToCenter <= Settings.FOV.Size then
                    local worldDist = (player.Character[Settings.AimPart].Position - 
                        (LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and 
                        LocalPlayer.Character.HumanoidRootPart.Position or Vector3.zero())).Magnitude
                    
                    if worldDist < shortestDist then
                        shortestDist = worldDist
                        closestPlayer = player
                    end
                end
            end
            
            ::continue::
        end
    end
    
    return closestPlayer
end

function smoothAim(targetPosition)
    if not Settings.Enabled or not targetPosition then return end
    
    pcall(function()
        local currentCFrame = Camera.CFrame
        local targetCFrame = CFrame.new(currentCFrame.Position, targetPosition)
        local newCFrame = currentCFrame:Lerp(targetCFrame, Settings.Smoothness)
        Camera.CFrame = newCFrame
    end)
end

function autoShoot()
    if not Settings.AutoShoot or not currentTarget then return end
    
    pcall(function()
        if not UserInputService.TouchEnabled then
            VirtualInput:SendMouseButtonEvent(Vector2.new(0, 0), 0, true, game, 0)
            wait(0.05)
            VirtualInput:SendMouseButtonEvent(Vector2.new(0, 0), 0, false, game, 0)
        end
    end)
end

function executeMacro()
    if not isMacroRunning or not currentTarget then return end
    
    for _, key in pairs(Settings.Macro.Skills) do
        pcall(function()
            VirtualInput:SendKeyEvent(true, key, false, game)
            wait(0.05)
            VirtualInput:SendKeyEvent(false, key, false, game)
            wait(Settings.Macro.DelayBetweenSkills)
        end)
    end
end

function startMacroLoop()
    if not Settings.Macro.Enabled then return end
    
    isMacroRunning = true
    while isMacroRunning and Settings.Enabled do
        if currentTarget and currentTarget.Character and currentTarget.Character:FindFirstChild("Humanoid") and 
           currentTarget.Character.Humanoid.Health > 0 then
            
            local myPos = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            local targetPos = currentTarget.Character:FindFirstChild("HumanoidRootPart")
            
            if myPos and targetPos then
                local distance = (targetPos.Position - myPos.Position).Magnitude
                if distance <= 50 then
                    executeMacro()
                end
            end
        end
        wait(Settings.Macro.RepeatInterval)
    end
end

function updateAimbot()
    if not Settings.Enabled then
        currentTarget = nil
        return
    end
    
    if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        currentTarget = nil
        return
    end
    
    local target = getClosestPlayerInFOV()
    
    if target and target.Character and target.Character:FindFirstChild(Settings.AimPart) then
        currentTarget = target
        local targetPosition = target.Character[Settings.AimPart].Position
        smoothAim(targetPosition)
        
        if Settings.AutoShoot then
            autoShoot()
        end
    else
        currentTarget = nil
    end
end

-- ============================================
-- FUNÇÃO PARA ABRIR/FECHAR PAINEL
-- ============================================

function TogglePanel()
    if not mainWindow then return end
    
    isPanelOpen = not isPanelOpen
    
    local guiFrame = nil
    for _, v in pairs(game.CoreGui:GetChildren()) do
        if v.Name == "KavoUi" then
            guiFrame = v
            break
        end
    end
    
    if guiFrame then
        guiFrame.Visible = isPanelOpen
        print(isPanelOpen and "🔴 KZ COMMUNITY - Painel ABERTO" or "⚫ KZ COMMUNITY - Painel FECHADO")
        
        -- Feedback visual
        pcall(function()
            local notif = Instance.new("TextLabel")
            notif.Size = UDim2.new(0, 200, 0, 30)
            notif.Position = UDim2.new(0.5, -100, 0.8, 0)
            notif.BackgroundColor3 = isPanelOpen and Color3.fromRGB(200, 0, 0) or Color3.fromRGB(100, 0, 0)
            notif.BackgroundTransparency = 0.3
            notif.Text = isPanelOpen and "🔴 PAINEL ABERTO" or "⚫ PAINEL FECHADO"
            notif.TextColor3 = Color3.fromRGB(255, 255, 255)
            notif.TextSize = 14
            notif.Font = Enum.Font.GothamBold
            notif.Parent = game.CoreGui
            
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 10)
            corner.Parent = notif
            
            wait(1.5)
            notif:Destroy()
        end)
    end
end

-- ============================================
-- INDICADOR NA TELA
-- ============================================

pcall(function()
    local indicator = Instance.new("TextLabel")
    indicator.Name = "KZHotkeyIndicator"
    indicator.Size = UDim2.new(0, 130, 0, 30)
    indicator.Position = UDim2.new(1, -140, 0, 10)
    indicator.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    indicator.BackgroundTransparency = 0.5
    indicator.Text = "🔴 M | Fechar Painel"
    indicator.TextColor3 = Color3.fromRGB(255, 255, 255)
    indicator.TextSize = 12
    indicator.Font = Enum.Font.GothamBold
    indicator.Parent = game.CoreGui
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = indicator
    
    local function updateIndicator()
        indicator.Text = isPanelOpen and "🔴 M | Fechar Painel" or "🟢 M | Abrir Painel"
        indicator.BackgroundColor3 = isPanelOpen and Color3.fromRGB(200, 0, 0) or Color3.fromRGB(0, 100, 0)
    end
    
    local originalToggle = TogglePanel
    _G.TogglePanel = function()
        originalToggle()
        updateIndicator()
    end
end)

-- ============================================
-- INICIALIZAÇÃO
-- ============================================

-- Criar círculo FOV
if Settings.FOV.Enabled then
    createFOVCircle()
end

-- Loop do aimbot
RunService.RenderStepped:Connect(function()
    updateAimbot()
    updateFOVCircle()
end)

-- Teclas de atalho
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.M then
        TogglePanel()
    end
    
    if input.KeyCode == Enum.KeyCode.Insert then
        Settings.Enabled = not Settings.Enabled
        
        if Settings.Enabled and Settings.Macro.Enabled and not isMacroRunning then
            task.spawn(startMacroLoop)
        elseif not Settings.Enabled then
            isMacroRunning = false
        end
        
        -- Feedback do aimbot
        pcall(function()
            local notif = Instance.new("TextLabel")
            notif.Size = UDim2.new(0, 180, 0, 30)
            notif.Position = UDim2.new(0.5, -90, 0.7, 0)
            notif.BackgroundColor3 = Settings.Enabled and Color3.fromRGB(200, 0, 0) or Color3.fromRGB(100, 0, 0)
            notif.BackgroundTransparency = 0.3
            notif.Text = Settings.Enabled and "🔴 AIMBOT ATIVADO" or "⚫ AIMBOT DESATIVADO"
            notif.TextColor3 = Color3.fromRGB(255, 255, 255)
            notif.TextSize = 14
            notif.Font = Enum.Font.GothamBold
            notif.Parent = game.CoreGui
            
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 10)
            corner.Parent = notif
            
            wait(1.5)
            notif:Destroy()
        end)
    end
end)

-- Mensagem final
print("=":rep(50))
print("    🔴 KZ COMMUNITY CARREGADO NO XENO! 🔴")
print("=":rep(50))
print("✅ Interface compatível com Xeno")
print("✅ Aimbot e macro prontos")
print("📌 Pressione M para abrir/fechar o painel")
print("📌 Pressione INSERT para ligar/desligar o aimbot")
print("=":rep(50))
