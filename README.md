--[[
    KZ HUB - BLOX FRUITS PVP SCRIPT
    Interface Vermelha + Aimbot + Macro
    SISTEMA DE KEY: SHIRO
--]]

-- ============================================
-- SISTEMA DE VERIFICAÇÃO DE KEY
-- ============================================

local KeySystem = {
    CorrectKey = "SHIRO",  -- KEY correta
    UserKey = "",
    Verified = false,
    Attempts = 0,
    MaxAttempts = 5
}

-- Função para criar a tela de verificação de key
local function CreateKeyWindow()
    -- Tela escura de fundo
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "KeySystemKZ"
    ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    ScreenGui.Parent = game.CoreGui
    
    -- Fundo preto com fade
    local Background = Instance.new("Frame")
    Background.Size = UDim2.new(1, 0, 1, 0)
    Background.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    Background.BackgroundTransparency = 0.3
    Background.Parent = ScreenGui
    
    -- Janela principal da key
    local MainFrame = Instance.new("Frame")
    MainFrame.Size = UDim2.new(0, 450, 0, 350)
    MainFrame.Position = UDim2.new(0.5, -225, 0.5, -175)
    MainFrame.BackgroundColor3 = Color3.fromRGB(20, 0, 0)  -- Vermelho escuro
    MainFrame.BorderSizePixel = 0
    MainFrame.ClipsDescendants = true
    MainFrame.Parent = ScreenGui
    
    -- Bordas arredondadas
    local UICorner = Instance.new("UICorner")
    UICorner.CornerRadius = UDim.new(0, 15)
    UICorner.Parent = MainFrame
    
    -- Borda vermelha
    local Border = Instance.new("Frame")
    Border.Size = UDim2.new(1, 0, 0, 3)
    Border.Position = UDim2.new(0, 0, 0, 0)
    Border.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    Border.BorderSizePixel = 0
    Border.Parent = MainFrame
    
    -- Título "KZ HUB"
    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(1, 0, 0, 60)
    Title.Position = UDim2.new(0, 0, 0, 20)
    Title.BackgroundTransparency = 1
    Title.Text = "KZ HUB"
    Title.TextColor3 = Color3.fromRGB(255, 50, 50)
    Title.TextScaled = true
    Title.Font = Enum.Font.GothamBold
    Title.TextStrokeTransparency = 0.5
    Title.TextStrokeColor3 = Color3.fromRGB(100, 0, 0)
    Title.Parent = MainFrame
    
    -- Subtítulo
    local SubTitle = Instance.new("TextLabel")
    SubTitle.Size = UDim2.new(1, 0, 0, 30)
    SubTitle.Position = UDim2.new(0, 0, 0, 80)
    SubTitle.BackgroundTransparency = 1
    SubTitle.Text = "INSIRA A KEY PARA CONTINUAR"
    SubTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
    SubTitle.TextSize = 14
    SubTitle.Font = Enum.Font.Gotham
    SubTitle.Parent = MainFrame
    
    -- Campo de texto para a key
    local KeyBox = Instance.new("TextBox")
    KeyBox.Size = UDim2.new(0.8, 0, 0, 45)
    KeyBox.Position = UDim2.new(0.1, 0, 0, 130)
    KeyBox.BackgroundColor3 = Color3.fromRGB(40, 0, 0)
    KeyBox.BorderSizePixel = 2
    KeyBox.BorderColor3 = Color3.fromRGB(200, 0, 0)
    KeyBox.Text = ""
    KeyBox.PlaceholderText = "INSIRA A KEY AQUI"
    KeyBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    KeyBox.TextSize = 16
    KeyBox.Font = Enum.Font.Gotham
    KeyBox.ClearTextOnFocus = false
    KeyBox.Parent = MainFrame
    
    local KeyCorner = Instance.new("UICorner")
    KeyCorner.CornerRadius = UDim.new(0, 8)
    KeyCorner.Parent = KeyBox
    
    -- Botão Verificar
    local VerifyButton = Instance.new("TextButton")
    VerifyButton.Size = UDim2.new(0.4, 0, 0, 45)
    VerifyButton.Position = UDim2.new(0.3, 0, 0, 195)
    VerifyButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    VerifyButton.BorderSizePixel = 0
    VerifyButton.Text = "VERIFICAR"
    VerifyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    VerifyButton.TextSize = 16
    VerifyButton.Font = Enum.Font.GothamBold
    VerifyButton.Parent = MainFrame
    
    local ButtonCorner = Instance.new("UICorner")
    ButtonCorner.CornerRadius = UDim.new(0, 8)
    ButtonCorner.Parent = VerifyButton
    
    -- Label de status
    local StatusLabel = Instance.new("TextLabel")
    StatusLabel.Size = UDim2.new(1, 0, 0, 30)
    StatusLabel.Position = UDim2.new(0, 0, 0, 260)
    StatusLabel.BackgroundTransparency = 1
    StatusLabel.Text = "AGUARDANDO KEY..."
    StatusLabel.TextColor3 = Color3.fromRGB(255, 200, 0)
    StatusLabel.TextSize = 12
    StatusLabel.Font = Enum.Font.Gotham
    StatusLabel.Parent = MainFrame
    
    -- Tentativas restantes
    local AttemptsLabel = Instance.new("TextLabel")
    AttemptsLabel.Size = UDim2.new(1, 0, 0, 25)
    AttemptsLabel.Position = UDim2.new(0, 0, 0, 290)
    AttemptsLabel.BackgroundTransparency = 1
    AttemptsLabel.Text = "TENTATIVAS: " .. KeySystem.MaxAttempts
    AttemptsLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
    AttemptsLabel.TextSize = 11
    AttemptsLabel.Font = Enum.Font.Gotham
    AttemptsLabel.Parent = MainFrame
    
    -- Efeito de brilho na borda
    local Glow = Instance.new("Frame")
    Glow.Size = UDim2.new(1, 10, 1, 10)
    Glow.Position = UDim2.new(0, -5, 0, -5)
    Glow.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    Glow.BackgroundTransparency = 0.9
    Glow.BorderSizePixel = 0
    Glow.Parent = MainFrame
    
    local GlowCorner = Instance.new("UICorner")
    GlowCorner.CornerRadius = UDim.new(0, 20)
    GlowCorner.Parent = Glow
    
    -- Animação de pulsar
    spawn(function()
        while ScreenGui and ScreenGui.Parent do
            for i = 1, 30 do
                wait(0.05)
                local alpha = 0.85 + math.sin(tick() * 8) * 0.05
                Glow.BackgroundTransparency = alpha
                Border.BackgroundColor3 = Color3.fromRGB(200 + math.sin(tick() * 10) * 55, 0, 0)
            end
            wait(0.1)
        end
    end)
    
    -- Função para verificar key
    local function VerifyKey()
        local inputKey = string.upper(string.gsub(KeyBox.Text, "%s+", ""))
        
        if inputKey == KeySystem.CorrectKey then
            StatusLabel.Text = "✅ KEY ACEITA! CARREGANDO SCRIPT..."
            StatusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
            KeySystem.Verified = true
            
            -- Fechar janela após 1 segundo
            wait(1)
            ScreenGui:Destroy()
            
            -- Carregar o script principal
            LoadMainScript()
        else
            KeySystem.Attempts = KeySystem.Attempts + 1
            local remaining = KeySystem.MaxAttempts - KeySystem.Attempts
            
            StatusLabel.Text = "❌ KEY INVÁLIDA! Tente novamente."
            StatusLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
            AttemptsLabel.Text = "TENTATIVAS RESTANTES: " .. remaining
            
            KeyBox.Text = ""
            
            if remaining <= 0 then
                StatusLabel.Text = "🔒 MUITAS TENTATIVAS! FECHANDO..."
                VerifyButton.Visible = false
                KeyBox.Visible = false
                wait(2)
                ScreenGui:Destroy()
                game:Shutdown()  -- Fecha o jogo
            end
        end
    end
    
    VerifyButton.MouseButton1Click:Connect(VerifyKey)
    
    -- Permitir pressionar Enter
    KeyBox.FocusLost:Connect(function(enterPressed)
        if enterPressed then
            VerifyKey()
        end
    end)
    
    return ScreenGui
end

-- ============================================
-- SCRIPT PRINCIPAL (SÓ CARREGA SE KEY CORRETA)
-- ============================================

local function LoadMainScript()
    print("✅ KEY VERIFICADA! CARREGANDO KZ HUB...")
    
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
    
    -- CRIAR INTERFACE VERMELHA KZ HUB
    local Window = Library:CreateWindow("KZ HUB | SHIRO KEY", Color3.fromRGB(200, 0, 0))
    local MainTab = Window:CreateTab("⚔️ PVP")
    local SettingsTab = Window:CreateTab("⚙️ Configurações")
    local MacroTab = Window:CreateTab("🎮 Macro")
    local VisualsTab = Window:CreateTab("👁️ Visuais")
    local CreditsTab = Window:CreateTab("📜 Créditos")
    
    -- ABA PRINCIPAL
    MainTab:CreateLabel("🎯 AIMBOT AUTOMÁTICO | KEY: SHIRO")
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
    VisualsTab:CreateLabel("🎨 INTERFACE KZ HUB")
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
    
    VisualsTab:CreateLabel("⭐ KZ HUB - Versão com Key SHIRO")
    VisualsTab:CreateLabel("🔐 KEY ATUAL: SHIRO")
    
    -- ABA CRÉDITOS
    CreditsTab:CreateLabel("👑 KZ HUB")
    CreditsTab:CreateLabel("Versão: 3.0 | KEY SYSTEM")
    CreditsTab:CreateLabel("Desenvolvido por: KZ Team")
    CreditsTab:CreateLabel("🔑 Key: SHIRO")
    CreditsTab:CreateLabel(" ")
    CreditsTab:CreateLabel("📌 Funcionalidades:")
    CreditsTab:CreateLabel("• Aimbot automático")
    CreditsTab:CreateLabel("• Macro de skills")
    CreditsTab:CreateLabel("• Sistema de mira suave")
    CreditsTab:CreateLabel("• Círculo FOV personalizável")
    CreditsTab:CreateLabel("• Sistema de Key SHIRO")
    CreditsTab:CreateLabel(" ")
    CreditsTab:CreateLabel("🔴 Use com responsabilidade!")
    
    -- FUNÇÕES DO AIMBOT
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
    
    local function updateFOVCircle()
        if fovCircle and Settings.FOV.Enabled then
            fovCircle.Size = UDim2.new(0, Settings.FOV.Size * 2, 0, Settings.FOV.Size * 2)
            fovCircle.Position = UDim2.new(0.5, -Settings.FOV.Size, 0.5, -Settings.FOV.Size)
        end
    end
    
    local function getClosestPlayerInFOV()
        local closestPlayer = nil
        local shortestDist = Settings.Range
        local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(Settings.AimPart) then
                if Settings.TeamCheck and LocalPlayer.Team and player.Team == LocalPlayer.Team then
                    continue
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
            end
        end
        
        return closestPlayer
    end
    
    local function smoothAim(targetPosition)
        if not Settings.Enabled or not targetPosition then return end
        
        local currentCFrame = Camera.CFrame
        local targetCFrame = CFrame.new(currentCFrame.Position, targetPosition)
        local newCFrame = currentCFrame:Lerp(targetCFrame, Settings.Smoothness)
        Camera.CFrame = newCFrame
    end
    
    local function autoShoot()
        if not Settings.AutoShoot or not currentTarget then return end
        
        if not UserInputService.TouchEnabled then
            VirtualInput:SendMouseButtonEvent(Vector2.new(0, 0), 0, true, game, 0)
            task.wait(0.05)
            VirtualInput:SendMouseButtonEvent(Vector2.new(0, 0), 0, false, game, 0)
        end
    end
    
    local function executeMacro()
        if not isMacroRunning or not currentTarget then return end
        
        for _, key in pairs(Settings.Macro.Skills) do
            VirtualInput:SendKeyEvent(true, key, false, game)
            task.wait(0.05)
            VirtualInput:SendKeyEvent(false, key, false, game)
            task.wait(Settings.Macro.DelayBetweenSkills)
        end
    end
    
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
                    if distance <= 50 then
                        executeMacro()
                    end
                end
            end
            task.wait(Settings.Macro.RepeatInterval)
        end
    end
    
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
            local targetPosition = target.Character[Setti
