local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LP = Players.LocalPlayer
local ESP = {}

------------------------------------------------
-- SISTEMA DE KEY
------------------------------------------------
local KEY_SISTEMA = "FRRH"

local LoginGui = Instance.new("ScreenGui")
pcall(function() LoginGui.Parent = game:GetService("CoreGui") end)
if LoginGui.Parent == nil then 
    pcall(function() LoginGui.Parent = LP:WaitForChild("PlayerGui") end) 
end
LoginGui.Name = "FRH_Login"
LoginGui.ResetOnSpawn = false

local LoginMainFrame = Instance.new("Frame", LoginGui)
LoginMainFrame.Size = UDim2.new(0, 380, 0, 280)
LoginMainFrame.Position = UDim2.new(0.5, -190, 0.5, -140)
LoginMainFrame.BackgroundColor3 = Color3.fromRGB(15, 0, 30)
LoginMainFrame.BorderSizePixel = 0
Instance.new("UICorner", LoginMainFrame).CornerRadius = UDim.new(0, 12)

local Blur = Instance.new("BlurEffect", game:GetService("Lighting"))
Blur.Size = 0

local function ApplyBlur() pcall(function() Blur.Size = 12 end) end
local function RemoveBlur() pcall(function() Blur.Size = 0 end) end

local LoginTopGlow = Instance.new("Frame", LoginMainFrame)
LoginTopGlow.Size = UDim2.new(1, 0, 0, 3)
LoginTopGlow.BackgroundColor3 = Color3.fromRGB(156, 0, 255)
LoginTopGlow.BorderSizePixel = 0
Instance.new("UICorner", LoginTopGlow).CornerRadius = UDim.new(0, 12)

local LoginLogo = Instance.new("TextLabel", LoginMainFrame)
LoginLogo.Size = UDim2.new(1, 0, 0, 50)
LoginLogo.Position = UDim2.new(0, 0, 0, 25)
LoginLogo.BackgroundTransparency = 1
LoginLogo.Text = "FRH V1"
LoginLogo.TextColor3 = Color3.fromRGB(156, 0, 255)
LoginLogo.Font = Enum.Font.GothamBold
LoginLogo.TextSize = 32

local LineDiv = Instance.new("Frame", LoginMainFrame)
LineDiv.Size = UDim2.new(0.8, 0, 0, 1)
LineDiv.Position = UDim2.new(0.1, 0, 0, 80)
LineDiv.BackgroundColor3 = Color3.fromRGB(100, 0, 150)

local LoginContent = Instance.new("Frame", LoginMainFrame)
LoginContent.Size = UDim2.new(1, -40, 1, -110)
LoginContent.Position = UDim2.new(0, 20, 0, 95)
LoginContent.BackgroundColor3 = Color3.fromRGB(25, 0, 50)
LoginContent.BorderSizePixel = 0
Instance.new("UICorner", LoginContent).CornerRadius = UDim.new(0, 8)

local KeyTitle = Instance.new("TextLabel", LoginContent)
KeyTitle.Size = UDim2.new(1, 0, 0, 30)
KeyTitle.Position = UDim2.new(0, 0, 0, 15)
KeyTitle.BackgroundTransparency = 1
KeyTitle.Text = "DIGITE A KEY DE ACESSO"
KeyTitle.TextColor3 = Color3.fromRGB(156, 0, 255)
KeyTitle.Font = Enum.Font.GothamBold
KeyTitle.TextSize = 14

local KeyInputBox = Instance.new("TextBox", LoginContent)
KeyInputBox.Size = UDim2.new(1, -40, 0, 45)
KeyInputBox.Position = UDim2.new(0, 20, 0, 60)
KeyInputBox.PlaceholderText = "DIGITE A KEY"
KeyInputBox.Text = ""
KeyInputBox.BackgroundColor3 = Color3.fromRGB(15, 0, 30)
KeyInputBox.TextColor3 = Color3.fromRGB(156, 0, 255)
KeyInputBox.Font = Enum.Font.GothamMedium
KeyInputBox.TextSize = 14
Instance.new("UICorner", KeyInputBox).CornerRadius = UDim.new(0, 8)

local KeyConfirmBtn = Instance.new("TextButton", LoginContent)
KeyConfirmBtn.Size = UDim2.new(1, -40, 0, 42)
KeyConfirmBtn.Position = UDim2.new(0, 20, 0, 120)
KeyConfirmBtn.BackgroundColor3 = Color3.fromRGB(156, 0, 255)
KeyConfirmBtn.Text = "CONFIRMAR"
KeyConfirmBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyConfirmBtn.Font = Enum.Font.GothamBold
KeyConfirmBtn.TextSize = 14
KeyConfirmBtn.BorderSizePixel = 0
Instance.new("UICorner", KeyConfirmBtn).CornerRadius = UDim.new(0, 8)

local StatusMessage = Instance.new("TextLabel", LoginContent)
StatusMessage.Size = UDim2.new(1, -40, 0, 35)
StatusMessage.Position = UDim2.new(0, 20, 1, -35)
StatusMessage.BackgroundTransparency = 1
StatusMessage.Text = ""
StatusMessage.TextColor3 = Color3.fromRGB(255, 255, 255)
StatusMessage.Font = Enum.Font.GothamMedium
StatusMessage.TextSize = 11

local CloseLoginBtn = Instance.new("TextButton", LoginMainFrame)
CloseLoginBtn.Size = UDim2.new(0, 30, 0, 30)
CloseLoginBtn.Position = UDim2.new(1, -40, 0, 10)
CloseLoginBtn.BackgroundColor3 = Color3.fromRGB(100, 0, 150)
CloseLoginBtn.Text = "✕"
CloseLoginBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseLoginBtn.Font = Enum.Font.GothamBold
CloseLoginBtn.TextSize = 16
CloseLoginBtn.BorderSizePixel = 0
Instance.new("UICorner", CloseLoginBtn).CornerRadius = UDim.new(0, 6)

local function AbrirPainel()
    RemoveBlur()
    LoginGui:Destroy()
    CarregarMenuPrincipal()
end

local function VerificarEAbrir(key)
    if key == "" then
        StatusMessage.Text = "❌ Digite a KEY!"
        StatusMessage.TextColor3 = Color3.fromRGB(255, 100, 100)
        return false
    end
    
    if key == KEY_SISTEMA then
        StatusMessage.Text = "✅ KEY VÁLIDA!"
        StatusMessage.TextColor3 = Color3.fromRGB(100, 255, 100)
        task.wait(1)
        AbrirPainel()
        return true
    else
        StatusMessage.Text = "❌ KEY INVÁLIDA!"
        StatusMessage.TextColor3 = Color3.fromRGB(255, 100, 100)
        KeyInputBox.Text = ""
        return false
    end
end

KeyConfirmBtn.MouseButton1Click:Connect(function()
    VerificarEAbrir(KeyInputBox.Text)
end)

KeyInputBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then VerificarEAbrir(KeyInputBox.Text) end
end)

UIS.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.Return or input.KeyCode == Enum.KeyCode.KeypadEnter then
        if KeyInputBox:IsFocused() then VerificarEAbrir(KeyInputBox.Text) end
    end
end)

CloseLoginBtn.MouseButton1Click:Connect(function()
    StatusMessage.Text = "❌ Digite a KEY para acessar!"
    StatusMessage.TextColor3 = Color3.fromRGB(255, 100, 100)
end)

ApplyBlur()

------------------------------------------------
-- MENU PRINCIPAL
------------------------------------------------
local MenuCarregado = false

function CarregarMenuPrincipal()
    if MenuCarregado then return end
    MenuCarregado = true

local SETTINGS = {
    ThirdPersonAimbot = false,
    CenterAimbot = false,
    AimbotKey = Enum.KeyCode.F,
    Skeleton = false,
    Name = false,
    ShowFOV = false,
    FOV = 100,
    Smoothness = 0.3,
    TargetPart = "Head",
    PanicMode = false,
    PanicKey = Enum.KeyCode.P,
    HeadSize = false,
    TorsoSize = false,
    TeamCheck = false,
    WallCheck = false,
    BoxESP = false,
    CornerBox = false,
    BunnyHop = false,
    DeleteTool = false,
    Noclip = false,
    NoclipKey = Enum.KeyCode.N, 
    Fly = false,
    FlyKey = Enum.KeyCode.E,    
    FlySpeed = 50,
    SpeedBooster = false,
    BoostAmount = 16,
    InstaInteract = false,
    ESP_Lines = false,
    DistanceESP = false,
    PuxaGrab = false,
    DistanciaMaximaLoot = 50,
    NoRecoil = false,
    InfiniteAmmo = false,
    AutoEquipWeapon = false,
    HitboxExpandida = false,
    Lines_Color = Color3.fromRGB(156, 0, 255),
    Name_Color = Color3.fromRGB(255, 255, 255),
    Distance_Color = Color3.fromRGB(156, 0, 255),
}

local THEME = {
    Background = Color3.fromRGB(20, 0, 40),      
    Sidebar = Color3.fromRGB(30, 0, 55),          
    Card = Color3.fromRGB(40, 0, 70),             
    NeonPurple = Color3.fromRGB(156, 0, 255),     
    NeonPurpleLight = Color3.fromRGB(200, 80, 255),   
    NeonPurpleDark = Color3.fromRGB(100, 0, 150),     
    TextMain = Color3.fromRGB(255, 255, 255),      
    TextDark = Color3.fromRGB(200, 150, 255),      
}

------------------------------------------------
-- HITBOX EXPANDIDA (IGUAL HITBLOX - TAMANHO 8)
------------------------------------------------
local HitboxAtivo = false

local function ExpandirHitbox(personagem)
    if not personagem then return end
    for _, parte in pairs(personagem:GetDescendants()) do
        if parte:IsA("BasePart") then
            parte.Size = Vector3.new(8, 8, 8)
            parte.Transparency = 0.3
        end
    end
end

local function RestaurarHitbox(personagem)
    if not personagem then return end
    for _, parte in pairs(personagem:GetDescendants()) do
        if parte:IsA("BasePart") then
            parte.Size = Vector3.new(2, 2, 2)
            parte.Transparency = 0
        end
    end
end

local function AtualizarHitbox()
    if SETTINGS.HitboxExpandida and not PanicActive then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LP and p.Character then
                ExpandirHitbox(p.Character)
            end
        end
        HitboxAtivo = true
    elseif not SETTINGS.HitboxExpandida and HitboxAtivo then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LP and p.Character then
                RestaurarHitbox(p.Character)
            end
        end
        HitboxAtivo = false
    end
end

Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(char)
        task.wait(0.5)
        if SETTINGS.HitboxExpandida and not PanicActive then
            ExpandirHitbox(char)
        end
    end)
end)

task.spawn(function()
    while task.wait(0.2) do
        if SETTINGS.HitboxExpandida and not PanicActive then
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LP and p.Character then
                    for _, parte in pairs(p.Character:GetDescendants()) do
                        if parte:IsA("BasePart") and parte.Size.X < 7 then
                            parte.Size = Vector3.new(8, 8, 8)
                        end
                    end
                end
            end
        end
    end
end)

------------------------------------------------
-- CONFIGURAÇÕES
------------------------------------------------
local SavedConfigs = {}
local ConfigFileName = "FRH_V1_Config.json"

local function CarregarConfiguracoesSalvas()
    pcall(function()
        local success, data = pcall(function()
            return game:GetService("HttpService"):JSONDecode(readfile(ConfigFileName))
        end)
        if success and data then
            for key, value in pairs(data) do
                if SETTINGS[key] ~= nil then
                    if key == "AimbotKey" and type(value) == "string" then
                        local success2, keyEnum = pcall(function() return Enum.KeyCode[value] end)
                        if success2 and keyEnum then SETTINGS[key] = keyEnum end
                    else
                        SETTINGS[key] = value
                    end
                end
            end
        end
    end)
end

local function SalvarConfiguracoes()
    pcall(function()
        local dados = {}
        for key, value in pairs(SETTINGS) do
            if type(value) ~= "function" and key ~= "PanicMode" then
                if typeof(value) == "EnumItem" then
                    dados[key] = tostring(value)
                else
                    dados[key] = value
                end
            end
        end
        writefile(ConfigFileName, game:GetService("HttpService"):JSONEncode(dados))
    end)
end

local function SalvarConfig(nome)
    if nome == nil or nome == "" then return false end
    local config = {}
    for key, value in pairs(SETTINGS) do
        if type(value) ~= "function" and key ~= "PanicMode" then
            config[key] = value
        end
    end
    SavedConfigs[nome] = config
    SalvarConfiguracoes()
    return true
end

local function CarregarConfig(nome)
    local config = SavedConfigs[nome]
    if config then
        for key, value in pairs(config) do
            if SETTINGS[key] ~= nil then SETTINGS[key] = value end
        end
        SalvarConfiguracoes()
        AtualizarHitbox()
        return true
    end
    return false
end

local function ResetarConfig()
    SETTINGS.ThirdPersonAimbot = false
    SETTINGS.CenterAimbot = false
    SETTINGS.AimbotKey = Enum.KeyCode.F
    SETTINGS.Skeleton = false
    SETTINGS.Name = false
    SETTINGS.ShowFOV = false
    SETTINGS.FOV = 100
    SETTINGS.Smoothness = 0.3
    SETTINGS.PanicMode = false
    SETTINGS.PanicKey = Enum.KeyCode.P
    SETTINGS.HeadSize = false
    SETTINGS.TorsoSize = false
    SETTINGS.TeamCheck = false
    SETTINGS.WallCheck = false
    SETTINGS.BoxESP = false
    SETTINGS.CornerBox = false
    SETTINGS.BunnyHop = false
    SETTINGS.DeleteTool = false
    SETTINGS.Noclip = false
    SETTINGS.NoclipKey = Enum.KeyCode.N
    SETTINGS.Fly = false
    SETTINGS.FlyKey = Enum.KeyCode.E
    SETTINGS.FlySpeed = 50
    SETTINGS.SpeedBooster = false
    SETTINGS.InstaInteract = false
    SETTINGS.ESP_Lines = false
    SETTINGS.PuxaGrab = false
    SETTINGS.NoRecoil = false
    SETTINGS.InfiniteAmmo = false
    SETTINGS.AutoEquipWeapon = false
    SETTINGS.HitboxExpandida = false
    SalvarConfiguracoes()
    AtualizarHitbox()
    return true
end

CarregarConfiguracoesSalvas()

------------------------------------------------
-- PÂNICO
------------------------------------------------
local SavedState = {}
local PanicActive = false

local function TogglePanic()
    PanicActive = not PanicActive
    if PanicActive then
        for key, value in pairs(SETTINGS) do
            if type(value) == "boolean" and key ~= "PanicMode" then
                SavedState[key] = value
                SETTINGS[key] = false
            end
        end
        AtualizarHitbox()
    else
        for key, value in pairs(SavedState) do
            SETTINGS[key] = value
        end
        AtualizarHitbox()
    end
end

UIS.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == SETTINGS.PanicKey and SETTINGS.PanicMode then TogglePanic() end
    if input.KeyCode == SETTINGS.FlyKey and not PanicActive then SETTINGS.Fly = not SETTINGS.Fly; SalvarConfiguracoes() end
    if input.KeyCode == SETTINGS.NoclipKey and not PanicActive then SETTINGS.Noclip = not SETTINGS.Noclip; SalvarConfiguracoes() end
end)

------------------------------------------------
-- GUI PRINCIPAL
------------------------------------------------
local gui = Instance.new("ScreenGui")
pcall(function() gui.Parent = game:GetService("CoreGui") end)
if gui.Parent == nil then pcall(function() gui.Parent = LP:WaitForChild("PlayerGui") end) end
gui.Name = "FRH_V1_MENU"
gui.ResetOnSpawn = false

local MainFrame = Instance.new("Frame", gui)
MainFrame.Size = UDim2.new(0, 650, 0, 520)
MainFrame.Position = UDim2.new(0.5, -325, 0.5, -260)
MainFrame.BackgroundColor3 = THEME.Background
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Visible = true

local MainCorner = Instance.new("UICorner", MainFrame)
MainCorner.CornerRadius = UDim.new(0, 12)

local TopGlow = Instance.new("Frame", MainFrame)
TopGlow.Size = UDim2.new(1, 0, 0, 4)
TopGlow.BackgroundColor3 = THEME.NeonPurpleLight
TopGlow.BorderSizePixel = 0
Instance.new("UICorner", TopGlow).CornerRadius = UDim.new(0, 12)

local Content = Instance.new("Frame", MainFrame)
Content.Size = UDim2.new(1, -195, 1, -40)
Content.Position = UDim2.new(0, 175, 0, 25)
Content.BackgroundTransparency = 1

local Grid = Instance.new("UIGridLayout", Content)
Grid.CellSize = UDim2.new(0, 390, 0, 48)
Grid.CellPadding = UDim2.new(0, 0, 0, 8)

local TeleportPanel = Instance.new("Frame", MainFrame)
TeleportPanel.Size = UDim2.new(1, -195, 1, -40)
TeleportPanel.Position = UDim2.new(0, 175, 0, 25)
TeleportPanel.BackgroundTransparency = 1
TeleportPanel.Visible = false

local PlayerCountLabel = Instance.new("TextLabel", TeleportPanel)
PlayerCountLabel.Size = UDim2.new(1, 0, 0, 25)
PlayerCountLabel.BackgroundTransparency = 1
PlayerCountLabel.Font = Enum.Font.GothamBold
PlayerCountLabel.TextSize = 14
PlayerCountLabel.TextColor3 = THEME.NeonPurpleLight
PlayerCountLabel.TextXAlignment = Enum.TextXAlignment.Left

local TPScroll = Instance.new("ScrollingFrame", TeleportPanel)
TPScroll.Size = UDim2.new(1, 0, 1, -35)
TPScroll.Position = UDim2.new(0, 0, 0, 35)
TPScroll.BackgroundTransparency = 1
TPScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
TPScroll.ScrollBarThickness = 4

local TPListLayout = Instance.new("UIListLayout", TPScroll)
TPListLayout.Padding = UDim.new(0, 6)

local Sidebar = Instance.new("Frame", MainFrame)
Sidebar.Size = UDim2.new(0, 160, 1, -4)
Sidebar.Position = UDim2.new(0, 0, 0, 4)
Sidebar.BackgroundColor3 = THEME.Sidebar
Sidebar.BorderSizePixel = 0
Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 12)

local RectFix = Instance.new("Frame", Sidebar)
RectFix.Size = UDim2.new(0, 20, 1, 0)
RectFix.Position = UDim2.new(1, -20, 0, 0)
RectFix.BackgroundColor3 = THEME.Sidebar
RectFix.BorderSizePixel = 0

local Logo = Instance.new("TextLabel", Sidebar)
Logo.Size = UDim2.new(1, 0, 0, 65)
Logo.BackgroundTransparency = 1
Logo.Text = "FRH V1"
Logo.TextColor3 = THEME.NeonPurpleLight
Logo.Font = Enum.Font.GothamBold
Logo.TextSize = 22

local LogoLine = Instance.new("Frame", Sidebar)
LogoLine.Size = UDim2.new(0.8, 0, 0, 2)
LogoLine.Position = UDim2.new(0.1, 0, 0, 60)
LogoLine.BackgroundColor3 = THEME.NeonPurple
LogoLine.BorderSizePixel = 0

local TabList = Instance.new("Frame", Sidebar)
TabList.Size = UDim2.new(1, 0, 1, -80)
TabList.Position = UDim2.new(0, 0, 0, 70)
TabList.BackgroundTransparency = 1

local Layout = Instance.new("UIListLayout", TabList)
Layout.Padding = UDim.new(0, 6)
Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center

local CurrentTab = "Aimbot"
local TabButtons = {}

local ConfigPanel = Instance.new("Frame", MainFrame)
ConfigPanel.Size = UDim2.new(1, -195, 1, -40)
ConfigPanel.Position = UDim2.new(0, 175, 0, 25)
ConfigPanel.BackgroundTransparency = 1
ConfigPanel.Visible = false

local ConfigTitle = Instance.new("TextLabel", ConfigPanel)
ConfigTitle.Size = UDim2.new(1, 0, 0, 40)
ConfigTitle.BackgroundTransparency = 1
ConfigTitle.Text = "⚙️ CONFIGURAÇÕES"
ConfigTitle.TextColor3 = THEME.NeonPurpleLight
ConfigTitle.Font = Enum.Font.GothamBold
ConfigTitle.TextSize = 18

local ConfigFrame = Instance.new("Frame", ConfigPanel)
ConfigFrame.Size = UDim2.new(1, -20, 0, 220)
ConfigFrame.Position = UDim2.new(0, 10, 0, 50)
ConfigFrame.BackgroundColor3 = THEME.Card
ConfigFrame.BorderSizePixel = 0
Instance.new("UICorner", ConfigFrame).CornerRadius = UDim.new(0, 8)

local SaveBtn = Instance.new("TextButton", ConfigFrame)
SaveBtn.Size = UDim2.new(0, 150, 0, 40)
SaveBtn.Position = UDim2.new(0.5, -160, 0, 20)
SaveBtn.BackgroundColor3 = THEME.NeonPurpleDark
SaveBtn.Text = "💾 SALVAR"
SaveBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
SaveBtn.Font = Enum.Font.GothamBold
SaveBtn.TextSize = 14
Instance.new("UICorner", SaveBtn).CornerRadius = UDim.new(0, 6)

local LoadBtn = Instance.new("TextButton", ConfigFrame)
LoadBtn.Size = UDim2.new(0, 150, 0, 40)
LoadBtn.Position = UDim2.new(0.5, 10, 0, 20)
LoadBtn.BackgroundColor3 = THEME.NeonPurple
LoadBtn.Text = "🔄 CARREGAR"
LoadBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
LoadBtn.Font = Enum.Font.GothamBold
LoadBtn.TextSize = 14
Instance.new("UICorner", LoadBtn).CornerRadius = UDim.new(0, 6)

local ResetBtn = Instance.new("TextButton", ConfigFrame)
ResetBtn.Size = UDim2.new(0, 150, 0, 40)
ResetBtn.Position = UDim2.new(0.5, -75, 0, 80)
ResetBtn.BackgroundColor3 = Color3.fromRGB(100, 0, 50)
ResetBtn.Text = "⚠️ RESETAR"
ResetBtn.TextColor3 = Color3.fromRGB(255, 200, 200)
ResetBtn.Font = Enum.Font.GothamBold
ResetBtn.TextSize = 14
Instance.new("UICorner", ResetBtn).CornerRadius = UDim.new(0, 6)

local ConfigNameInput = Instance.new("TextBox", ConfigFrame)
ConfigNameInput.Size = UDim2.new(0, 200, 0, 35)
ConfigNameInput.Position = UDim2.new(0.5, -100, 0, 140)
ConfigNameInput.PlaceholderText = "Nome da config"
ConfigNameInput.Text = ""
ConfigNameInput.BackgroundColor3 = Color3.fromRGB(20, 0, 40)
ConfigNameInput.TextColor3 = THEME.NeonPurpleLight
ConfigNameInput.Font = Enum.Font.GothamMedium
ConfigNameInput.TextSize = 13
Instance.new("UICorner", ConfigNameInput).CornerRadius = UDim.new(0, 6)

local ConfigStatus = Instance.new("TextLabel", ConfigPanel)
ConfigStatus.Size = UDim2.new(1, 0, 0, 30)
ConfigStatus.Position = UDim2.new(0, 0, 1, -35)
ConfigStatus.BackgroundTransparency = 1
ConfigStatus.Text = "✅ Pronto"
ConfigStatus.TextColor3 = THEME.TextDark
ConfigStatus.Font = Enum.Font.GothamMedium
ConfigStatus.TextSize = 12

SaveBtn.MouseButton1Click:Connect(function()
    local nome = ConfigNameInput.Text
    if nome ~= "" then
        if SalvarConfig(nome) then
            ConfigStatus.Text = "✅ Salvo!"
            ConfigStatus.TextColor3 = Color3.fromRGB(0, 255, 0)
            task.wait(2)
            ConfigStatus.Text = "✅ Pronto"
            ConfigStatus.TextColor3 = THEME.TextDark
        end
    end
end)

LoadBtn.MouseButton1Click:Connect(function()
    local nome = ConfigNameInput.Text
    if nome ~= "" then
        if CarregarConfig(nome) then
            ConfigStatus.Text = "✅ Carregado!"
            ConfigStatus.TextColor3 = Color3.fromRGB(0, 255, 0)
            task.wait(2)
            ConfigStatus.Text = "✅ Pronto"
            ConfigStatus.TextColor3 = THEME.TextDark
        else
            ConfigStatus.Text = "❌ Não encontrado!"
            ConfigStatus.TextColor3 = Color3.fromRGB(255, 0, 0)
            task.wait(2)
            ConfigStatus.Text = "✅ Pronto"
            ConfigStatus.TextColor3 = THEME.TextDark
        end
    end
end)

ResetBtn.MouseButton1Click:Connect(function()
    ResetarConfig()
    ConfigStatus.Text = "⚠️ Resetado!"
    ConfigStatus.TextColor3 = Color3.fromRGB(255, 255, 0)
    task.wait(2)
    ConfigStatus.Text = "✅ Pronto"
    ConfigStatus.TextColor3 = THEME.TextDark
end)

local function CreateTab(name)
    local btn = Instance.new("TextButton", TabList)
    btn.Size = UDim2.new(0, 140, 0, 34)
    btn.Text = "  " .. name
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 13
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.BackgroundColor3 = Color3.fromRGB(30, 0, 55)
    btn.TextColor3 = THEME.TextDark
    btn.BorderSizePixel = 0
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    
    TabButtons[name] = btn

    btn.MouseButton1Click:Connect(function()
        CurrentTab = name
        if name == "Teleport" then
            Content.Visible = false
            TeleportPanel.Visible = true
            ConfigPanel.Visible = false
        elseif name == "Config" then
            Content.Visible = false
            TeleportPanel.Visible = false
            ConfigPanel.Visible = true
        else
            Content.Visible = true
            TeleportPanel.Visible = false
            ConfigPanel.Visible = false
        end

        for tName, tBtn in pairs(TabButtons) do
            if tName == CurrentTab then
                tBtn.BackgroundColor3 = THEME.Card
                tBtn.TextColor3 = THEME.NeonPurpleLight
                local act = tBtn:FindFirstChild("ActiveIndicator") or Instance.new("Frame", tBtn)
                act.Name = "ActiveIndicator"
                act.Size = UDim2.new(0, 3, 0, 18)
                act.Position = UDim2.new(0, 6, 0.5, -9)
                act.BackgroundColor3 = THEME.NeonPurple
                act.BorderSizePixel = 0
            else
                tBtn.BackgroundColor3 = Color3.fromRGB(30, 0, 55)
                tBtn.TextColor3 = THEME.TextDark
                local act = tBtn:FindFirstChild("ActiveIndicator")
                if act then act:Destroy() end
            end
        end
    end)
end

CreateTab("Aimbot")
CreateTab("Combat") 
CreateTab("Visual")
CreateTab("Misc")
CreateTab("Player")
CreateTab("Teleport")
CreateTab("Config")

TabButtons["Aimbot"].BackgroundColor3 = THEME.Card
TabButtons["Aimbot"].TextColor3 = THEME.NeonPurpleLight
local initAct = Instance.new("Frame", TabButtons["Aimbot"])
initAct.Name = "ActiveIndicator"
initAct.Size = UDim2.new(0, 3, 0, 18)
initAct.Position = UDim2.new(0, 6, 0.5, -9)
initAct.BackgroundColor3 = THEME.NeonPurple
Instance.new("UICorner", initAct)

Content.Visible = true
TeleportPanel.Visible = false
ConfigPanel.Visible = false

------------------------------------------------
-- FUNÇÕES DA INTERFACE
------------------------------------------------
local function CreateToggle(tab, name, key)
    local Container = Instance.new("Frame", Content)
    Container.Visible = false
    Container.BackgroundColor3 = THEME.Card
    Container.BorderSizePixel = 0
    Instance.new("UICorner", Container).CornerRadius = UDim.new(0, 6)

    local TName = Instance.new("TextLabel", Container)
    TName.Size = UDim2.new(0.6, 0, 1, 0)
    TName.Position = UDim2.new(0.04, 0, 0, 0)
    TName.Text = "🔴 " .. name 
    TName.TextColor3 = THEME.TextMain
    TName.TextXAlignment = Enum.TextXAlignment.Left
    TName.Font = Enum.Font.GothamMedium
    TName.TextSize = 14
    TName.BackgroundTransparency = 1

    local Switch = Instance.new("Frame", Container)
    Switch.Size = UDim2.new(0, 42, 0, 20)
    Switch.Position = UDim2.new(1, -55, 0.5, -10)
    Switch.BackgroundColor3 = Color3.fromRGB(59, 52, 38)
    Instance.new("UICorner", Switch).CornerRadius = UDim.new(1, 0)

    local Circle = Instance.new("Frame", Switch)
    Circle.Size = UDim2.new(0, 14, 0, 14)
    Circle.Position = UDim2.new(0, 3, 0.5, -7)
    Circle.BackgroundColor3 = THEME.TextDark
    Instance.new("UICorner", Circle).CornerRadius = UDim.new(1, 0)

    Container.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            SETTINGS[key] = not SETTINGS[key]
            SalvarConfiguracoes()
            if key == "HitboxExpandida" then AtualizarHitbox() end
        end
    end)

    RunService.Heartbeat:Connect(function()
        Container.Visible = (CurrentTab == tab)
        if SETTINGS[key] then
            TName.Text = "🟣 " .. name 
            Switch.BackgroundColor3 = THEME.NeonPurpleDark
            Circle.Position = UDim2.new(1, -17, 0.5, -7)
            Circle.BackgroundColor3 = THEME.NeonPurpleLight
        else
            TName.Text = "⚫ " .. name 
            Switch.BackgroundColor3 = Color3.fromRGB(59, 52, 38)
            Circle.Position = UDim2.new(0, 3, 0.5, -7)
            Circle.BackgroundColor3 = THEME.TextDark
        end
    end)
end

local function CreateSlider(tab, name, key, min, max)
    local Container = Instance.new("Frame", Content)
    Container.Visible = false
    Container.BackgroundColor3 = THEME.Card
    Container.BorderSizePixel = 0
    Instance.new("UICorner", Container).CornerRadius = UDim.new(0, 6)

    local TName = Instance.new("TextLabel", Container)
    TName.Size = UDim2.new(0.4, 0, 1, 0)
    TName.Position = UDim2.new(0.04, 0, 0, 0)
    TName.Text = name
    TName.TextColor3 = THEME.TextMain
    TName.TextXAlignment = Enum.TextXAlignment.Left
    TName.Font = Enum.Font.GothamMedium
    TName.TextSize = 14
    TName.BackgroundTransparency = 1

    local ValueLabel = Instance.new("TextLabel", Container)
    ValueLabel.Size = UDim2.new(0, 40, 0, 20)
    ValueLabel.Position = UDim2.new(1, -50, 0.5, -10)
    ValueLabel.BackgroundTransparency = 1
    ValueLabel.Text = tostring(SETTINGS[key])
    ValueLabel.TextColor3 = THEME.NeonPurpleLight
    ValueLabel.Font = Enum.Font.GothamBold
    ValueLabel.TextSize = 13

    local SlideTrack = Instance.new("Frame", Container)
    SlideTrack.Size = UDim2.new(0, 120, 0, 6)
    SlideTrack.Position = UDim2.new(1, -180, 0.5, -3)
    SlideTrack.BackgroundColor3 = Color3.fromRGB(59, 52, 38)
    Instance.new("UICorner", SlideTrack)

    local SlideFill = Instance.new("Frame", SlideTrack)
    SlideFill.Size = UDim2.new((SETTINGS[key] - min) / (max - min), 0, 1, 0)
    SlideFill.BackgroundColor3 = THEME.NeonPurple
    Instance.new("UICorner", SlideFill)

    local MouseDown = false

    local function UpdateSlider(input)
        local posX = math.clamp((input.Position.X - SlideTrack.AbsolutePosition.X) / SlideTrack.AbsoluteSize.X, 0, 1)
        SlideFill.Size = UDim2.new(posX, 0, 1, 0)
        local calculatedValue = math.floor(min + (posX * (max - min)))
        SETTINGS[key] = calculatedValue
        ValueLabel.Text = tostring(calculatedValue)
        SalvarConfiguracoes()
    end

    SlideTrack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            MouseDown = true
            UpdateSlider(input)
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            MouseDown = false
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if MouseDown and input.UserInputType == Enum.UserInputType.MouseMovement then
            UpdateSlider(input)
        end
    end)

    RunService.Heartbeat:Connect(function()
        Container.Visible = (CurrentTab == tab)
    end)
end

local function CreateKeybind(tab, name, key)
    local Container = Instance.new("Frame", Content)
    Container.Visible = false
    Container.BackgroundColor3 = THEME.Card
    Container.BorderSizePixel = 0
    Instance.new("UICorner", Container).CornerRadius = UDim.new(0, 6)

    local TName = Instance.new("TextLabel", Container)
    TName.Size = UDim2.new(0.6, 0, 1, 0)
    TName.Position = UDim2.new(0.04, 0, 0, 0)
    TName.Text = name
    TName.TextColor3 = THEME.TextMain
    TName.TextXAlignment = Enum.TextXAlignment.Left
    TName.Font = Enum.Font.GothamMedium
    TName.TextSize = 14
    TName.BackgroundTransparency = 1

    local BindBtn = Instance.new("TextButton", Container)
    BindBtn.Size = UDim2.new(0, 80, 0, 24)
    BindBtn.Position = UDim2.new(1, -95, 0.5, -12)
    BindBtn.BackgroundColor3 = Color3.fromRGB(59, 52, 38)
    BindBtn.Text = tostring(SETTINGS[key]):gsub("UserInputType.", ""):gsub("Enum.KeyCode.", "")
    BindBtn.TextColor3 = THEME.NeonPurpleLight
    BindBtn.Font = Enum.Font.GothamBold
    BindBtn.TextSize = 12
    Instance.new("UICorner", BindBtn).CornerRadius = UDim.new(0, 4)

    local IsBinding = false

    BindBtn.MouseButton1Click:Connect(function()
        if IsBinding then return end
        IsBinding = true
        BindBtn.Text = "..."
        
        local connection
        connection = UIS.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Keyboard then
                SETTINGS[key] = input.KeyCode
                BindBtn.Text = input.KeyCode.Name
                connection:Disconnect()
                IsBinding = false
                SalvarConfiguracoes()
            elseif input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.MouseButton2 or input.UserInputType == Enum.UserInputType.MouseButton3 then
                SETTINGS[key] = input.UserInputType
                BindBtn.Text = input.UserInputType.Name:gsub("UserInputType.", "")
                connection:Disconnect()
                IsBinding = false
                SalvarConfiguracoes()
            end
        end)
    end)

    RunService.Heartbeat:Connect(function()
        Container.Visible = (CurrentTab == tab)
        if not IsBinding then
            local displayText = tostring(SETTINGS[key]):gsub("UserInputType.", ""):gsub("Enum.KeyCode.", "")
            BindBtn.Text = displayText
        end
    end)
end

-- CRIANDO OS BOTÕES
CreateToggle("Aimbot", "Mira em Terceira Pessoa", "ThirdPersonAimbot")
CreateToggle("Aimbot", "Prender Mira no Centro", "CenterAimbot")
CreateToggle("Aimbot", "Mostrar Circulo FOV", "ShowFOV")
CreateKeybind("Aimbot", "Tecla da Mira", "AimbotKey")
CreateSlider("Aimbot", "Tamanho do FOV", "FOV", 30, 300)
CreateSlider("Aimbot", "Suavidade", "Smoothness", 1, 20)

CreateToggle("Combat", "Auto Equipar", "AutoEquipWeapon")
CreateToggle("Combat", "PUXA GRAB", "PuxaGrab")
CreateSlider("Combat", "Distância do Loot", "DistanciaMaximaLoot", 10, 100)
CreateToggle("Combat", "Sem Recuo", "NoRecoil")
CreateToggle("Combat", "Munição Infinita", "InfiniteAmmo")
CreateToggle("Combat", "🎯 HITBOX EXPANDIDA", "HitboxExpandida")

CreateToggle("Visual", "Skeleton ESP", "Skeleton")
CreateToggle("Visual", "Name Tag", "Name")
CreateToggle("Visual", "Distance ESP", "DistanceESP")
CreateToggle("Visual", "ESP Lines", "ESP_Lines")
CreateToggle("Visual", "Box ESP", "BoxESP")
CreateToggle("Visual", "Corner Box", "CornerBox")

CreateToggle("Misc", "Panic Mode", "PanicMode")
CreateKeybind("Misc", "Tecla do Pânico", "PanicKey")
CreateToggle("Misc", "Bunny Hop", "BunnyHop")
CreateToggle("Misc", "Team Check", "TeamCheck")
CreateToggle("Misc", "Wall Check", "WallCheck")
CreateToggle("Misc", "Expand Head", "HeadSize")
CreateToggle("Misc", "Expand Torso", "TorsoSize")

CreateToggle("Player", "Noclip", "Noclip")
CreateKeybind("Player", "Tecla Noclip", "NoclipKey")
CreateToggle("Player", "Fly", "Fly")
CreateKeybind("Player", "Tecla Fly", "FlyKey")
CreateSlider("Player", "Velocidade Fly", "FlySpeed", 10, 200)
CreateToggle("Player", "Speed Booster", "SpeedBooster")
CreateSlider("Player", "Boost", "BoostAmount", 16, 100)
CreateToggle("Player", "Delete Tool", "DeleteTool")
CreateToggle("Player", "Instant Interact", "InstaInteract")

------------------------------------------------
-- TELEPORT
------------------------------------------------
local function UpdateTeleportList()
    for _, child in pairs(TPScroll:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end

    local list = Players:GetPlayers()
    PlayerCountLabel.Text = "👥 JOGADORES: " .. tostring(#list)
    TPScroll.CanvasSize = UDim2.new(0, 0, 0, #list * 44)

    for _, p in pairs(list) do
        if p == LP then continue end

        local ItemFrame = Instance.new("Frame", TPScroll)
        ItemFrame.Size = UDim2.new(1, -10, 0, 38)
        ItemFrame.BackgroundColor3 = THEME.Card
        ItemFrame.BorderSizePixel = 0
        Instance.new("UICorner", ItemFrame).CornerRadius = UDim.new(0, 4)

        local NameLbl = Instance.new("TextLabel", ItemFrame)
        NameLbl.Size = UDim2.new(0.5, 0, 1, 0)
        NameLbl.Position = UDim2.new(0.04, 0, 0, 0)
        NameLbl.Text = p.DisplayName
        NameLbl.TextColor3 = THEME.TextMain
        NameLbl.Font = Enum.Font.GothamMedium
        NameLbl.TextSize = 13
        NameLbl.TextXAlignment = Enum.TextXAlignment.Left
        NameLbl.BackgroundTransparency = 1

        local GoBtn = Instance.new("TextButton", ItemFrame)
        GoBtn.Size = UDim2.new(0, 65, 0, 24)
        GoBtn.Position = UDim2.new(1, -150, 0.5, -12)
        GoBtn.BackgroundColor3 = Color3.fromRGB(46, 117, 89)
        GoBtn.Text = "TP"
        GoBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        GoBtn.Font = Enum.Font.GothamBold
        GoBtn.TextSize = 11
        Instance.new("UICorner", GoBtn).CornerRadius = UDim.new(0, 4)

        local PullBtn = Instance.new("TextButton", ItemFrame)
        PullBtn.Size = UDim2.new(0, 65, 0, 24)
        PullBtn.Position = UDim2.new(1, -75, 0.5, -12)
        PullBtn.BackgroundColor3 = THEME.NeonPurpleDark
        PullBtn.Text = "Puxar"
        PullBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        PullBtn.Font = Enum.Font.GothamBold
        PullBtn.TextSize = 11
        Instance.new("UICorner", PullBtn).CornerRadius = UDim.new(0, 4)

        GoBtn.MouseButton1Click:Connect(function()
            pcall(function()
                if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    LP.Character.HumanoidRootPart.CFrame = p.Character.HumanoidRootPart.CFrame
                end
            end)
        end)

        PullBtn.MouseButton1Click:Connect(function()
            pcall(function()
                if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    p.Character.HumanoidRootPart.CFrame = LP.Character.HumanoidRootPart.CFrame
                end
            end)
        end)
    end
end

Players.PlayerAdded:Connect(UpdateTeleportList)
Players.PlayerRemoving:Connect(UpdateTeleportList)
task.spawn(function() while task.wait(1) do if TeleportPanel.Visible then pcall(UpdateTeleportList) end end end)
UpdateTeleportList()

------------------------------------------------
-- INSTANT INTERACT
------------------------------------------------
pcall(function()
    game:GetService("ProximityPromptService").PromptShown:Connect(function(prompt)
        if SETTINGS.InstaInteract then prompt.HoldDuration = 0 end
    end)
end)

local Mouse = LP:GetMouse()
local DeletedObjects = {}

UIS.InputBegan:Connect(function(input, gameProcessed)
    if input.KeyCode == Enum.KeyCode.K then MainFrame.Visible = not MainFrame.Visible end
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.J and SETTINGS.DeleteTool and Mouse.Target then
        pcall(function()
            local t = Mouse.Target
            if t:IsA("BasePart") and not t:IsDescendantOf(LP.Character) then
                table.insert(DeletedObjects, {obj = t, parent = t.Parent})
                t.Parent = nil
            end
        end)
    elseif input.KeyCode == Enum.KeyCode.H and SETTINGS.DeleteTool and #DeletedObjects > 0 then
        pcall(function()
            local last = table.remove(DeletedObjects)
            if last and last.obj then last.obj.Parent = last.parent end
        end)
    end
end)

------------------------------------------------
-- AIMBOT
------------------------------------------------
local function IsVisible(part, character)
    if not part or not character then return false end
    local origin = Camera.CFrame.Position
    local destination = part.Position
    local direction = destination - origin
    
    local params = RaycastParams.new()
    params.FilterDescendantsInstances = {LP.Character, character}
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.IgnoreWater = true
    
    local result = workspace:Raycast(origin, direction, params)
    return result == nil
end

local CurrentTarget = nil

local function GetClosestTarget(useCenter)
    local closest, dist = nil, SETTINGS.FOV
    local ref = useCenter and Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2) or UIS:GetMouseLocation()
    
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP and p.Character and p.Character:FindFirstChild(SETTINGS.TargetPart) then
            if SETTINGS.TeamCheck and p.Team == LP.Team then continue end
            
            local part = p.Character[SETTINGS.TargetPart]
            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            
            if hum and hum.Health > 0 then
                if SETTINGS.WallCheck and not IsVisible(part, p.Character) then continue end
                
                local vec, vis = Camera:WorldToViewportPoint(part.Position)
                if vis then
                    local m = (Vector2.new(vec.X, vec.Y) - ref).Magnitude
                    if m < dist then 
                        dist = m
                        closest = part 
                    end
                end
            end
        end
    end
    return closest
end

local function IsAimbotKeyPressed()
    local key = SETTINGS.AimbotKey
    if type(key) == "string" then return false end
    local keyStr = tostring(key)
    if keyStr:find("MouseButton") then
        return UIS:IsMouseButtonPressed(key)
    else
        return UIS:IsKeyDown(key)
    end
end

local function EngineAutoEquip()
    if not SETTINGS.AutoEquipWeapon or PanicActive then return end
    local character = LP.Character
    if not character or not character:FindFirstChildOfClass("Humanoid") then return end
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if character:FindFirstChildOfClass("Tool") then return end
    local backpack = LP:FindFirstChildOfClass("Backpack")
    if backpack then
        for _, item in pairs(backpack:GetChildren()) do
            if item:IsA("Tool") then
                pcall(function() humanoid:EquipTool(item) end)
                break 
            end
        end
    end
end

------------------------------------------------
-- PUXA GRAB
------------------------------------------------
local function PuxarItemUnico(item)
    if not item or not item.Parent then return false end
    if PanicActive then return false end
    local character = LP.Character
    if not character then return false end
    local sucesso = false
    
    if item:IsA("Tool") then
        if item.Parent == character then return false end
        pcall(function()
            local backpack = LP:FindFirstChildOfClass("Backpack")
            if backpack then item.Parent = backpack; sucesso = true end
        end)
        if not sucesso then pcall(function() item.Parent = character; sucesso = true end) end
    end
    
    if not sucesso and item:IsA("BasePart") then
        local cd = item:FindFirstChild("ClickDetector")
        if cd then pcall(function() cd:Click() end); sucesso = true end
    end
    
    if not sucesso then
        for _, prompt in pairs(item:GetChildren()) do
            if prompt:IsA("ProximityPrompt") then
                pcall(function() prompt:Prompt() end); sucesso = true; break
            end
        end
    end
    
    if not sucesso then
        for _, prompt in pairs(item:GetDescendants()) do
            if prompt:IsA("ProximityPrompt") then
                pcall(function() prompt:Prompt() end); sucesso = true; break
            end
        end
    end
    return sucesso
end

task.spawn(function()
    while task.wait(0.3) do
        if not SETTINGS.PuxaGrab or PanicActive then continue end
        pcall(function()
            local character = LP.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")
            if root then
                for _, item in pairs(workspace:GetDescendants()) do
                    if item and item.Parent then
                        local podePuxar = false
                        if item:IsA("Tool") then podePuxar = true
                        elseif item:IsA("BasePart") and (item:FindFirstChild("ClickDetector") or item:FindFirstChildWhichIsA("ProximityPrompt")) then podePuxar = true
                        elseif item:IsA("Model") and (item:FindFirstChildWhichIsA("Tool") or item:FindFirstChildWhichIsA("ClickDetector") or item:FindFirstChildWhichIsA("ProximityPrompt")) then podePuxar = true
                        end
                        if podePuxar then
                            local itemPos = item:IsA("BasePart") and item.Position or (item:FindFirstChild("Handle") and item.Handle.Position) or (item:FindFirstChildWhichIsA("BasePart") and item:FindFirstChildWhichIsA("BasePart").Position) or root.Position
                            local distancia = (root.Position - itemPos).Magnitude
                            if distancia < SETTINGS.DistanciaMaximaLoot then
                                PuxarItemUnico(item)
                                task.wait(0.05)
                            end
                        end
                    end
                end
            end
        end)
    end
end)

------------------------------------------------
-- ESP CORRIGIDO
------------------------------------------------
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 1
FOVCircle.NumSides = 40
FOVCircle.Filled = false
FOVCircle.Color = THEME.NeonPurple
FOVCircle.Visible = false
FOVCircle.Radius = SETTINGS.FOV

local function CreateESPVisuals(p)
    if ESP[p] then return end
    local success, objs = pcall(function()
        return {
            Box = Drawing.new("Square"),
            Tracer = Drawing.new("Line"),
            Name = Drawing.new("Text"),
            Distance = Drawing.new("Text"),
            Bones = {},
            Corners = {}
        }
    end)
    if not success then return end
    objs.Box.Thickness = 1; objs.Box.Filled = false; objs.Box.Visible = false
    objs.Tracer.Thickness = 1; objs.Tracer.Visible = false
    objs.Name.Size = 13; objs.Name.Center = true; objs.Name.Outline = true; objs.Name.Visible = false
    objs.Distance.Size = 11; objs.Distance.Center = true; objs.Distance.Outline = true; objs.Distance.Visible = false
    for i = 1, 8 do objs.Corners[i] = Drawing.new("Line"); objs.Corners[i].Thickness = 1; objs.Corners[i].Visible = false end
    for i = 1, 13 do objs.Bones[i] = Drawing.new("Line"); objs.Bones[i].Thickness = 1; objs.Bones[i].Visible = false end
    ESP[p] = objs
end

local function RemoveESPVisuals(p)
    if ESP[p] then
        pcall(function()
            for _, obj in pairs(ESP[p]) do
                if type(obj) == "table" then for _, s in pairs(obj) do pcall(function() s:Remove() end) end
                else pcall(function() obj:Remove() end) end
            end
        end)
        ESP[p] = nil
    end
end

Players.PlayerAdded:Connect(function(p)
    CreateESPVisuals(p)
    p.CharacterAdded:Connect(function()
        if ESP[p] then RemoveESPVisuals(p) end
        CreateESPVisuals(p)
    end)
end)
Players.PlayerRemoving:Connect(RemoveESPVisuals)
for _, p in pairs(Players:GetPlayers()) do CreateESPVisuals(p) end

------------------------------------------------
-- LOOP PRINCIPAL
------------------------------------------------
local bonePairs = {
    {"Head", "UpperTorso"}, {"UpperTorso", "LowerTorso"}, 
    {"UpperTorso", "LeftUpperArm"}, {"LeftUpperArm", "LeftLowerArm"},
    {"UpperTorso", "RightUpperArm"}, {"RightUpperArm", "RightLowerArm"},
    {"LowerTorso", "LeftUpperLeg"}, {"LeftUpperLeg", "LeftLowerLeg"},
    {"LowerTorso", "RightUpperLeg"}, {"RightUpperLeg", "RightLowerLeg"}
}

local LastCameraRotation = Camera.CFrame.Rotation

task.spawn(function()
    while task.wait(0.01) do 
        if PanicActive then continue end
        pcall(function()
            local charAtivo = LP.Character
            if charAtivo then
                local ferramentaEquipada = charAtivo:FindFirstChildOfClass("Tool")
                if ferramentaEquipada then
                    for _, obj in pairs(ferramentaEquipada:GetDescendants()) do 
                        if SETTINGS.NoRecoil then
                            local n = obj.Name:lower()
                            if n:find("recoil") or n:find("kick") or n:find("spread") or n:find("shake") then
                                if obj:IsA("Vector3Value") then obj.Value = Vector3.zero 
                                elseif obj:IsA("NumberValue") or obj:IsA("IntValue") then obj.Value = 0 end
                            end
                        end
                        if SETTINGS.InfiniteAmmo then
                            local n = obj.Name:lower()
                            if n:find("ammo") or n:find("clip") or n:find("mag") then
                                if obj:IsA("NumberValue") or obj:IsA("IntValue") then 
                                    if obj.Value < 3 then obj.Value = 30 end
                                end
                            end
                        end
                    end
                end
            end
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LP and p.Character then
                    if SETTINGS.HeadSize and p.Character:FindFirstChild("Head") then
                        p.Character.Head.Size = Vector3.new(4, 4, 4)
                        p.Character.Head.CanCollide = false
                    end
                    if SETTINGS.TorsoSize and p.Character:FindFirstChild("UpperTorso") then
                        p.Character.UpperTorso.Size = Vector3.new(4, 4, 4)
                        p.Character.UpperTorso.CanCollide = false
                    end
                end
            end
        end)
    end
end)

RunService.Stepped:Connect(function()
    pcall(function()
        if LP.Character then
            for _, child in pairs(LP.Character:GetChildren()) do
                if child:IsA("BasePart") then
                    child.CanCollide = not (SETTINGS.Noclip and not PanicActive)
                end
            end
        end
    end)
end)

task.spawn(function()
    while task.wait(0.1) do
        if SETTINGS.SpeedBooster and not PanicActive then
            local char = LP.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum then hum.WalkSpeed = SETTINGS.BoostAmount end
        elseif not SETTINGS.SpeedBooster then
            local char = LP.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum and hum.WalkSpeed ~= 16 then hum.WalkSpeed = 16 end
        end
    end
end)

RunService.RenderStepped:Connect(function()
    pcall(function()
        FOVCircle.Visible = SETTINGS.ShowFOV and not PanicActive
        FOVCircle.Radius = SETTINGS.FOV
        FOVCircle.Position = UIS:GetMouseLocation()
        EngineAutoEquip()

        if SETTINGS.NoRecoil and not PanicActive then
            if UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then
                Camera.CFrame = CFrame.new(Camera.CFrame.Position) * LastCameraRotation
            else
                LastCameraRotation = Camera.CFrame.Rotation
            end
        end

        if (SETTINGS.ThirdPersonAimbot or SETTINGS.CenterAimbot) and not PanicActive then
            if IsAimbotKeyPressed() then
                if not CurrentTarget or not CurrentTarget.Parent or not CurrentTarget.Parent:FindFirstChildOfClass("Humanoid") or CurrentTarget.Parent:FindFirstChildOfClass("Humanoid").Health <= 0 then
                    CurrentTarget = GetClosestTarget(SETTINGS.CenterAimbot)
                end
                if CurrentTarget then
                    local sPos, vis = Camera:WorldToViewportPoint(CurrentTarget.Position)
                    if vis then
                        local smooth = SETTINGS.Smoothness / 20
                        Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, CurrentTarget.Position), smooth)
                        LastCameraRotation = Camera.CFrame.Rotation
                    end
                end
            else CurrentTarget = nil end
        else CurrentTarget = nil end

        if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") and LP.Character:FindFirstChildOfClass("Humanoid") then
            local hum = LP.Character:FindFirstChildOfClass("Humanoid")
            local root = LP.Character.HumanoidRootPart
            if SETTINGS.BunnyHop and UIS:IsKeyDown(Enum.KeyCode.Space) and not SETTINGS.Fly then hum.Jump = true end
            if SETTINGS.Fly and not PanicActive then
                hum.PlatformStand = true
                root.AssemblyLinearVelocity = Vector3.zero
                root.AssemblyAngularVelocity = Vector3.zero
                local direcaoVoo = Vector3.zero
                if UIS:IsKeyDown(Enum.KeyCode.W) then direcaoVoo = direcaoVoo + Camera.CFrame.LookVector end
                if UIS:IsKeyDown(Enum.KeyCode.S) then direcaoVoo = direcaoVoo - Camera.CFrame.LookVector end
                if UIS:IsKeyDown(Enum.KeyCode.A) then direcaoVoo = direcaoVoo - Camera.CFrame.RightVector end
                if UIS:IsKeyDown(Enum.KeyCode.D) then direcaoVoo = direcaoVoo + Camera.CFrame.RightVector end
                if UIS:IsKeyDown(Enum.KeyCode.Space) then direcaoVoo = direcaoVoo + Vector3.new(0, 1, 0) end
                if UIS:IsKeyDown(Enum.KeyCode.LeftShift) then direcaoVoo = direcaoVoo - Vector3.new(0, 1, 0) end
                if direcaoVoo.Magnitude > 0 then root.CFrame = root.CFrame + (direcaoVoo.Unit * (SETTINGS.FlySpeed / 50)) end
            elseif hum.PlatformStand then hum.PlatformStand = false end
        end

        for _, p in pairs(Players:GetPlayers()) do
            local vis = ESP[p]
            if not vis then continue end
            for _, c in pairs(vis.Corners) do c.Visible = false end
            for _, b in pairs(vis.Bones) do b.Visible = false end
            vis.Box.Visible = false; vis.Tracer.Visible = false; vis.Name.Visible = false; vis.Distance.Visible = false

            local char = p.Character
            if char and p ~= LP and not PanicActive and not (SETTINGS.TeamCheck and p.Team == LP.Team) then
                local root = char:FindFirstChild("HumanoidRootPart")
                local hum = char:FindFirstChildOfClass("Humanoid")
                local head = char:FindFirstChild("Head")
                if root and hum and hum.Health > 0 and head then
                    local rPos, onScreen = Camera:WorldToViewportPoint(root.Position)
                    if onScreen then
                        local livreNaVista = IsVisible(head, char)
                        local corDinamica = livreNaVista and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 0, 0)
                        local topY = Camera:WorldToViewportPoint(root.Position + Vector3.new(0, 3, 0)).Y
                        local botY = Camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0)).Y
                        local h = math.abs(topY - botY)
                        local w = h * 0.6
                        local x = rPos.X - (w/2)

                        if SETTINGS.CornerBox then
                            local tl, tl2, tr, tr2, bl, bl2, br, br2 = vis.Corners[1], vis.Corners[2], vis.Corners[3], vis.Corners[4], vis.Corners[5], vis.Corners[6], vis.Corners[7], vis.Corners[8]
                            local len = w / 4
                            if tl and tl2 and tr and tr2 and bl and bl2 and br and br2 then
                                tl.From = Vector2.new(x, topY); tl.To = Vector2.new(x + len, topY); tl.Color = corDinamica; tl.Visible = true
                                tl2.From = Vector2.new(x, topY); tl2.To = Vector2.new(x, topY + len); tl2.Color = corDinamica; tl2.Visible = true
                                tr.From = Vector2.new(x + w, topY); tr.To = Vector2.new(x + w - len, topY); tr.Color = corDinamica; tr.Visible = true
                                tr2.From = Vector2.new(x + w, topY); tr2.To = Vector2.new(x + w, topY + len); tr2.Color = corDinamica; tr2.Visible = true
                                bl.From = Vector2.new(x, topY + h); bl.To = Vector2.new(x + len, topY + h); bl.Color = corDinamica; bl.Visible = true
                                bl2.From = Vector2.new(x, topY + h); bl2.To = Vector2.new(x, topY + h - len); bl2.Color = corDinamica; bl2.Visible = true
                                br.From = Vector2.new(x + w, topY + h); br.To = Vector2.new(x + w - len, topY + h); br.Color = corDinamica; br.Visible = true
                                br2.From = Vector2.new(x + w, topY + h); br2.To = Vector2.new(x + w, topY + h - len); br2.Color = corDinamica; br2.Visible = true
                            end
                        end
                        if SETTINGS.BoxESP then vis.Box.Size = Vector2.new(w, h); vis.Box.Position = Vector2.new(x, topY); vis.Box.Color = corDinamica; vis.Box.Visible = true end
                        if SETTINGS.ESP_Lines then vis.Tracer.From = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y); vis.Tracer.To = Vector2.new(rPos.X, rPos.Y); vis.Tracer.Color = SETTINGS.Lines_Color; vis.Tracer.Visible = true end
                        if SETTINGS.Name then vis.Name.Text = p.Name; vis.Name.Position = Vector2.new(rPos.X, topY - 20); vis.Name.Color = SETTINGS.Name_Color; vis.Name.Visible = true end
                        if SETTINGS.DistanceESP then local dist = math.floor((root.Position - Camera.CFrame.Position).Magnitude); vis.Distance.Text = dist .. "m"; vis.Distance.Position = Vector2.new(rPos.X, topY + h + 15); vis.Distance.Color = SETTINGS.Distance_Color; vis.Distance.Visible = true end
                        if SETTINGS.Skeleton then
                            local bIdx = 1
                            for _, pair in pairs(bonePairs) do
                                local pA, pB = char:FindFirstChild(pair[1]), char:FindFirstChild(pair[2])
                                if pA and pB and vis.Bones[bIdx] then
                                    local posA, vA = Camera:WorldToViewportPoint(pA.Position)
                                    local posB, vB = Camera:WorldToViewportPoint(pB.Position)
                                    if vA and vB then
                                        vis.Bones[bIdx].From = Vector2.new(posA.X, posA.Y)
                                        vis.Bones[bIdx].To = Vector2.new(posB.X, posB.Y)
                                        vis.Bones[bIdx].Color = corDinamica
                                        vis.Bones[bIdx].Visible = true
                                        bIdx = bIdx + 1
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
    end)
end)

print("✅ PAINEL CARREGADO! Pressione K para abrir/fechar")
MainFrame.Visible = true
end

print("✅ SISTEMA CARREGADO! KEY: FRRH")
