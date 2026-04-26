--[[
    KZ COMMUNITY - BLOX FRUITS PVP SCRIPT
    Interface Vermelha + Aimbot + Macro
    PAINEL ABRE/FECHA COM TECLA M
    SEM SISTEMA DE KEY
--]]

-- ============================================
-- SCRIPT PRINCIPAL (SEM KEY)
-- ============================================

-- Carregar biblioteca GUI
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
local isPanelOpen = true  -- Painel começa aberto
local mainWindow = nil     -- Referência para a janela principal

-- CRIAR INTERFACE VERMELHA KZ COMMUNITY
mainWindow = Library:CreateWindow("KZ COMMUNITY", Color3.fromRGB(200, 0, 0))

local MainTab = mainWindow:CreateTab("⚔️ PVP")
local SettingsTab = mainWindow:CreateTab("⚙️ Configurações")
local MacroTab = mainWindow:CreateTab("🎮 Macro")
local VisualsTab = mainWindow:CreateTab("👁️ Visuais")
local CreditsTab = mainWindow:CreateTab("📜 Créditos")

-- ABA PRINCIPAL
MainTab:CreateLabel("🎯 AIMBOT AUTOMÁTICO")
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
        fovCircle.Parent:Destroy()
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
            v:Destroy()
        end
    end
    loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/UILibrary.lua"))()
    print("🔄 Interface recarregada!")
end)

VisualsTab:CreateLabel("⭐ KZ COMMUNITY - Melhor script PvP")
VisualsTab:CreateLabel("⌨️ Tecla M: Abrir/Fechar Painel")
VisualsTab:CreateLabel("⌨️ Tecla Insert: Ligar/Desligar Aimbot")

-- ABA CRÉDITOS
CreditsTab:CreateLabel("👑 KZ COMMUNITY")
CreditsTab:CreateLabel("Versão: 4.0")
CreditsTab:CreateLabel("Desenvolvido por: KZ Team")
CreditsTab:CreateLabel(" ")
CreditsTab:CreateLabel("📌 Funcionalidades:")
CreditsTab:CreateLabel("• Aimbot automático")
CreditsTab:CreateLabel("• Macro de skills")
CreditsTab:CreateLabel("• Sistema de mira suave")
CreditsTab:CreateLabel("• Círculo FOV personalizável")
CreditsTab:CreateLabel("• Painel abre/fecha com M")
CreditsTab:CreateLabel(" ")
CreditsTab:CreateLabel("🔴 Use com responsabilidade!")
CreditsTab:CreateLabel(" ")
CreditsTab:CreateLabel("🎉 Bem-vindo à KZ COMMUNITY!")

-- ============================================
-- FUNÇÕES DO AIMBOT
-- ============================================

-- Função para criar círculo FOV
local function createFOVCircle()
    if not Settings.FOV.Enabled then return end
    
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
    
    -- Efeito pulsante
    spawn(function()
        while fovCircle and Settings.FOV.Enabled do
            for i = 1, 20 do
                if not fovCircle then break end
                fovCircle.BorderSizePixel = 2 + math.sin(tick() * 5) * 1
                task.wait(0.05)
            end
            task.wait(0.5)
        end
    end)
end

-- Atualizar círculo FOV
local function updateFOVCircle()
    if fovCircle and Settings.FOV.Enabled then
        fovCircle.Size = UDim2.new(0, Settings.FOV.Size * 2, 0, Settings.FOV.Size * 2)
        fovCircle.Position = UDim2.new(0.5, -Settings.FOV.Size, 0.5, -Settings.FOV.Size)
    end
end

-- Obter jogador mais próximo dentro do FOV
local function getClosestPlayerInFOV()
    local closestPlayer = nil
    local shortestDist = Settings.Range
    local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(Settings.AimPart) then
            -- Verificar equipe se necessário
            if Settings.TeamCheck and LocalPlayer.Team and player.Team == LocalPlayer.Team then
                continue
            end
            
            local targetPos, onScreen = Camera:WorldToViewportPoint(player.Character[Settings.AimPart].Position)
            
            if onScreen then
                local screenPos = Vector2.new(targetPos.X, targetPos.Y)
                local distToCenter = (screenPos - centerScreen).Magnitude
                
                -- Verificar se está dentro do círculo FOV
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
        end
    end
    
    return closestPlayer
end

-- Mira suave (smooth aiming)
local function smoothAim(targetPosition)
    if not Settings.Enabled or not targetPosition then return end
    
    local currentCFrame = Camera.CFrame
    local targetCFrame = CFrame.new(currentCFrame.Position, targetPosition)
    local newCFrame = currentCFrame:Lerp(targetCFrame, Settings.Smoothness)
    Camera.CFrame = newCFrame
end

-- Auto-disparo
local function autoShoot()
    if not Settings.AutoShoot or not currentTarget then return end
    
    if not UserInputService.TouchEnabled then
        VirtualInput:SendMouseButtonEvent(Vector2.new(0, 0), 0, true, game, 0)
        task.wait(0.05)
        VirtualInput:SendMouseButtonEvent(Vector2.new(0, 0), 0, false, game, 0)
    end
end

-- Executar macro de habilidades
local function executeMacro()
    if not isMacroRunning or not currentTarget then return end
    
    for _, key in pairs(Settings.Macro.Skills) do
        VirtualInput:SendKeyEvent(true, key, false, game)
        task.wait(0.05)
        VirtualInput:SendKeyEvent(false, key, false, game)
        task.wait(Settings.Macro.DelayBetweenSkills)
    end
end

-- Loop do macro
local function startMacroLoop()
    if not Settings.Macro.Enabled then return end
    
    isMacroRunning = true
    while isMacroRunning and Settings.Enabled do
        if currentTarget and currentTarget.Character and currentTarget.Character:FindFirstChild("Humanoid") and 
           currentTarget.Character.Humanoid.Health > 0 then
            
            local myPos = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            local targetPos = currentTarget.Character:FindFirstChild("HumanoidRootPart")
            
            if myPos and targetPos then
                local distance = (targetPos.Position - myPos.Position).Magnitude
                if distance <= 50 then  -- Alcance de ataque
                    executeMacro()
                end
            end
        end
        task.wait(Settings.Macro.RepeatInterval)
    end
end

-- Atualizar aimbot
local function updateAimbot()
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
-- FUNÇÃO PARA ABRIR/FECHAR PAINEL COM TECLA M
-- ============================================

local function TogglePanel()
    if not mainWindow then return end
    
    isPanelOpen = not isPanelOpen
    
    -- Encontrar o frame principal da interface
    local guiFrame = nil
    for _, v in pairs(game.CoreGui:GetChildren()) do
        if v.Name == "KavoUi" then
            guiFrame = v
            break
        end
    end
    
    if guiFrame then
        if isPanelOpen then
            -- Abrir painel
            guiFrame.Visible = true
            print("🔴 KZ COMMUNITY - Painel ABERTO")
            
            -- Feedback visual
            local notif = Instance.new("TextLabel")
            notif.Size = UDim2.new(0, 200, 0, 30)
            notif.Position = UDim2.new(0.5, -100, 0.8, 0)
            notif.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
            notif.BackgroundTransparency = 0.3
            notif.Text = "🔴 PAINEL ABERTO"
            notif.TextColor3 = Color3.fromRGB(255, 255, 255)
            notif.TextSize = 14
            notif.Font = Enum.Font.GothamBold
            notif.Parent = game.CoreGui
            
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 10)
            corner.Parent = notif
            
            wait(1.5)
            notif:Destroy()
        else
            -- Fechar painel
            guiFrame.Visible = false
            print("⚫ KZ COMMUNITY - Painel FECHADO")
            
            -- Feedback visual
            local notif = Instance.new("TextLabel")
            notif.Size = UDim2.new(0, 200, 0, 30)
            notif.Position = UDim2.new(0.5, -100, 0.8, 0)
            notif.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
            notif.BackgroundTransparency = 0.3
            notif.Text = "⚫ PAINEL FECHADO"
            notif.TextColor3 = Color3.fromRGB(255, 255, 255)
            notif.TextSize = 14
            notif.Font = Enum.Font.GothamBold
            notif.Parent = game.CoreGui
            
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 10)
            corner.Parent = notif
            
            wait(1.5)
            notif:Destroy()
        end
    end
end

-- ============================================
-- CRIAR INDICADOR NA TELA
-- ============================================

local function createHotkeyIndicator()
    local indicator = Instance.new("TextLabel")
    indicator.Name = "KZHotkeyIndicator"
    indicator.Size = UDim2.new(0, 130, 0, 30)
    indicator.Position = UDim2.new(1, -140, 0, 10)
    indicator.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    indicator.BackgroundTransparency = 0.5
    indicator.Text = "🔴 M | Fechar Painel"
    indicator.TextColor3 = Color3.fromRGB(255, 255, 255)
    indicator.TextSize = 12
    indicator.Font = Enum.Font.GothamBold
    indicator.Parent = game.CoreGui
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = indicator
    
    -- Atualizar texto quando o painel abrir/fechar
    local function updateIndicatorText()
        if isPanelOpen then
            indicator.Text = "🔴 M | Fechar Painel"
            indicator.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
        else
            indicator.Text = "🟢 M | Abrir Painel"
            indicator.BackgroundColor3 = Color3.fromRGB(0, 100, 0)
        end
    end
    
    -- Sobrescrever TogglePanel para atualizar o indicador
    local originalToggle = TogglePanel
    _G.TogglePanel = function()
        originalToggle()
        updateIndicatorText()
    end
    
    updateIndicatorText()
end

-- ============================================
-- INICIALIZAÇÃO
-- ============================================

-- Criar círculo FOV se ativado
if Settings.FOV.Enabled then
    createFOVCircle()
end

-- Loop principal do aimbot
RunService.RenderStepped:Connect(function()
    updateAimbot()
    updateFOVCircle()
end)

-- Teclas de atalho
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    -- Tecla M para abrir/fechar painel
    if input.KeyCode == Enum.KeyCode.M then
        TogglePanel()
    end
    
    -- Tecla Insert para toggle rápido do aimbot
    if input.KeyCode == Enum.KeyCode.Insert then
        Settings.Enabled = not Settings.Enabled
        
        if Settings.Enabled and Settings.Macro.Enabled and not isMacroRunning then
            task.spawn(startMacroLoop)
        elseif not Settings.Enabled then
            isMacroRunning = false
        end
        
        -- Feedback visual do aimbot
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
    end
end)

-- Criar indicador de hotkey
createHotkeyIndicator()

-- Mensagem de sucesso
print("=":rep(50))
print("    🔴 KZ COMMUNITY CARREGADO COM SUCESSO! 🔴")
print("=":rep(50))
print("✅ Interface vermelha criada")
print("✅ Aimbot e macro prontos")
print("📌 Pressione M para abrir/fechar o painel")
print("📌 Pressione INSERT para ligar/desligar o aimbot")
print("=":rep(50))
print("🎉 Bem-vindo à KZ COMMUNITY!")
