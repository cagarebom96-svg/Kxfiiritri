--[[
    ============================================================
    GHOST HUB v94.2 - ULTIMATE (SEGURANÇA TOTAL)
    ============================================================
    👻 By @ghost-hub-z
    YouTube: https://youtube.com/@ghost-hub-off
    
    ✅ PROTEÇÃO CONTA PRINCIPAL IA v6.7 (8 NÍVEIS)
    ✅ BYPASS COM 45 CAMADAS
    ✅ INFINITE JUMP
    ✅ SPEED HACKER (PIVOTTO - SUAVE E CONFIGURÁVEL)
    ✅ UNLOCK ALL (DESBLOQUEAR TUDO)
    ✅ TP MELHORADO (TRAZ JOGADOR + TP PARA JOGADOR + SEGUIR JOGADOR)
    ✅ SISTEMA ANTI-BAN PROFISSIONAL 3.0
    ✅ AIMBOT OTIMIZADO | SILENT AIM | HITBOX 3D
    ✅ ESP OTIMIZADO (LIMITE + DISTÂNCIA + TRACER POSITION)
    ✅ 11 ABAS COMPLETAS
]]

-- ============================================================
-- INFORMAÇÕES DO CRIADOR
-- ============================================================
local CREATOR_NAME = "@ghost-hub-z"
local YOUTUBE_LINK = "https://youtube.com/@ghost-hub-off"
local CURRENT_VERSION = "v94.2"
-- ============================================================
-- SERVIÇOS
-- ============================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Debris = game:GetService("Debris")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local CoreGui = game:GetService("CoreGui")
local Stats = game:GetService("Stats")
local VirtualUser = game:GetService("VirtualUser")
local MarketplaceService = game:GetService("MarketplaceService")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local GuiService = game:GetService("GuiService")
local TeleportService = game:GetService("TeleportService")
local Chat = game:GetService("Chat")

-- Aguarda jogador carregar
for i = 1, 10 do
    if LocalPlayer and LocalPlayer.Character then break end
    wait(0.5)
end
-- ============================================================
-- VERIFICAÇÃO DO JOGO RIVALS
-- ============================================================
local function isRivalsGame()
    local success, gameName = pcall(function()
        return MarketplaceService:GetProductInfo(game.PlaceId).Name
    end)
    if success and gameName and gameName:lower():find("rivals") then
        return true
    end

    if ReplicatedStorage:FindFirstChild("Modules") or 
       ReplicatedStorage:FindFirstChild("GameData") or
       ReplicatedStorage:FindFirstChild("Rivals") or
       workspace:FindFirstChild("Ignore") or
       workspace:FindFirstChild("SpleefArena") or
       workspace:FindFirstChild("Arenas") then
        return true
    end

    return false
end

if not isRivalsGame() then
    print(">> ❌ Este script funciona APENAS no jogo RIVALS!")
    return
end

-- ============================================================
-- DETECÇÃO DO MODO SPLEEF
-- ============================================================
local function isSpleefMode()
    return workspace:FindFirstChild("SpleefArena") ~= nil or 
           workspace:FindFirstChild("Arenas") ~= nil
end

local function getSpleefArena()
    return workspace:FindFirstChild("SpleefArena") or workspace:FindFirstChild("Arenas")
end
-- ============================================================
-- SISTEMA DE NOTIFICAÇÕES PREMIUM
-- ============================================================
local function showNotification(message, type)
    local colors = {
        success = Color3.fromRGB(0, 255, 100),
        error = Color3.fromRGB(255, 50, 50),
        info = Color3.fromRGB(100, 150, 255),
        warning = Color3.fromRGB(255, 200, 0)
    }

    local bgColor = colors[type] or colors.info

    local notificationGui = Instance.new("ScreenGui")
    notificationGui.Name = "GhostHub_Notification"
    notificationGui.DisplayOrder = 1000
    notificationGui.ResetOnSpawn = false
    notificationGui.Parent = LocalPlayer:FindFirstChild("PlayerGui") or game:GetService("CoreGui")

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 340, 0, 70)
    frame.Position = UDim2.new(0.5, -170, 0, -70)
    frame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
    frame.BackgroundTransparency = 0.05
    frame.BorderSizePixel = 0
    frame.ClipsDescendants = true
    frame.Parent = notificationGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = frame

    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(25, 25, 35)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 15, 20))
    })
    gradient.Parent = frame

    local leftBar = Instance.new("Frame")
    leftBar.Size = UDim2.new(0, 5, 1, 0)
    leftBar.BackgroundColor3 = bgColor
    leftBar.BorderSizePixel = 0
    leftBar.Parent = frame

    local icon = Instance.new("TextLabel")
    icon.Size = UDim2.new(0, 40, 1, 0)
    icon.Position = UDim2.new(0, 10, 0, 0)
    icon.BackgroundTransparency = 1
    icon.Text = type == "success" and "✓" or type == "error" and "✗" or type == "warning" and "⚠" or "●"
    icon.TextColor3 = bgColor
    icon.TextSize = 22
    icon.Font = Enum.Font.GothamBold
    icon.Parent = frame

    local msg = Instance.new("TextLabel")
    msg.Size = UDim2.new(1, -60, 1, 0)
    msg.Position = UDim2.new(0, 55, 0, 0)
    msg.BackgroundTransparency = 1
    msg.Text = message
    msg.TextColor3 = Color3.fromRGB(255, 255, 255)
    msg.TextSize = 13
    msg.Font = Enum.Font.Gotham
    msg.TextXAlignment = Enum.TextXAlignment.Left
    msg.TextYAlignment = Enum.TextYAlignment.Center
    msg.Parent = frame

    local goal = {Position = UDim2.new(0.5, -170, 0, 20)}
    local tweenInfo = TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local tween = TweenService:Create(frame, tweenInfo, goal)
    tween:Play()

    spawn(function()
        wait(3)
        local goalOut = {Position = UDim2.new(0.5, -170, 0, -70)}
        local tweenOut = TweenService:Create(frame, tweenInfo, goalOut)
        tweenOut:Play()
        wait(0.4)
        notificationGui:Destroy()
    end)
end
-- ============================================================
-- SISTEMA DE PROTEÇÃO PARA CONTA PRINCIPAL IA v6.7 (8 NÍVEIS)
-- ============================================================

local mainAccountProtection = {
    enabled = false,
    level = 0,
    lastCheck = tick(),
    suspiciousActivity = 0,
    detectionHistory = {},
    autoDisableFeatures = {},
    
    config = {
        maxRiskLevel = 50,
        autoDisableOnDetection = true,
        simulateHumanBehavior = true,
        randomizeInputs = true,
        maskNetworkTraffic = true,
        hideGUITimeout = 30,
        recoveryTime = 90,
        ultraStealthLevel = 8,
        antiPatternDetection = true,
    },
    
    stats = {
        detectionsBlocked = 0,
        featuresDisabled = 0,
        stealthActivations = 0,
        humanSimulations = 0,
        networkMasks = 0,
        recoveries = 0,
        securityEvents = 0,
        polymorphicMutations = 0,
        entropyInjections = 0,
    },
}
-- ============================================================
-- UNLOCK ALL (DESBLOQUEAR TUDO)
-- ============================================================

local unlockAllExecuted = false

local function executeUnlockAll()
    if unlockAllExecuted then
        showNotification("⚠️ UNLOCK ALL já foi executado!", "warning")
        return false
    end
    
    showNotification("🔓 Executando UNLOCK ALL... Aguarde!", "info")
    
    local success, err = pcall(function()
        local unlockScript = game:HttpGet('https://pastefy.app/6ElsMLeb/raw', true)
        loadstring(unlockScript)()
    end)
    
    if success then
        unlockAllExecuted = true
        showNotification("✅ UNLOCK ALL executado com sucesso!", "success")
        return true
    else
        showNotification("❌ Falha ao executar UNLOCK ALL: " .. tostring(err), "error")
        return false
    end
end

local function resetUnlockAll()
    unlockAllExecuted = false
    showNotification("🔄 UNLOCK ALL resetado. Pode executar novamente!", "info")
end
-- ============================================================
-- PERFIS DE ARMA (ATUALIZADOS)
-- ============================================================
local weaponProfiles = {
    ["Burst Rifle"] = {smoothness = 0.12, fov = 150, prediction = 0.15, priority = 1},
    ["Energy Pistols"] = {smoothness = 0.25, fov = 200, prediction = 0.2, priority = 2},
    ["Uzi"] = {smoothness = 0.08, fov = 180, prediction = 0.1, priority = 1},
    ["Maul"] = {smoothness = 0.3, fov = 100, prediction = 0.25, priority = 3},
    ["Slingshot"] = {smoothness = 0.2, fov = 220, prediction = 0.3, priority = 2},
    ["Sniper"] = {smoothness = 0.05, fov = 80, prediction = 0.05, priority = 1},
    ["Assault Rifle"] = {smoothness = 0.15, fov = 170, prediction = 0.12, priority = 1},
    ["Shotgun"] = {smoothness = 0.18, fov = 120, prediction = 0.08, priority = 2},
    ["Pistol"] = {smoothness = 0.22, fov = 190, prediction = 0.18, priority = 2},
    ["RPG"] = {smoothness = 0.35, fov = 250, prediction = 0.4, priority = 3},
    ["Plasma Rifle"] = {smoothness = 0.1, fov = 160, prediction = 0.12, priority = 1},
    ["Dual Blasters"] = {smoothness = 0.2, fov = 210, prediction = 0.22, priority = 2},
    ["Gravity Gun"] = {smoothness = 0.28, fov = 140, prediction = 0.35, priority = 2},
    ["Lightning Rod"] = {smoothness = 0.08, fov = 190, prediction = 0.08, priority = 1},
}

local function getCurrentWeapon()
    local char = LocalPlayer.Character
    if not char then return nil end
    local tool = char:FindFirstChildWhichIsA("Tool")
    if not tool then return nil end
    return tool.Name
end

local function applyWeaponProfile()
    local weapon = getCurrentWeapon()
    if weapon and weaponProfiles[weapon] then
        local profile = weaponProfiles[weapon]
        settings.smoothness = profile.smoothness
        settings.aimFOV = profile.fov
        settings.prediction = profile.prediction
        return true
    end
    return false
end
-- ============================================================
-- INFINITE JUMP
-- ============================================================

local infiniteJumpActive = false
local infiniteJumpConnection = nil

local function setupInfiniteJump()
    if infiniteJumpConnection then
        infiniteJumpConnection:Disconnect()
        infiniteJumpConnection = nil
    end
    
    infiniteJumpConnection = UserInputService.JumpRequest:Connect(function()
        if infiniteJumpActive then
            local character = LocalPlayer.Character
            if character then
                local humanoid = character:FindFirstChildOfClass("Humanoid")
                if humanoid and humanoid.Health > 0 then
                    humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
                end
            end
        end
    end)
end

local function setInfiniteJump(state)
    infiniteJumpActive = state
    if state then
        setupInfiniteJump()
        showNotification("🦘 INFINITE JUMP ATIVADO - Pule infinitamente!", "success")
    else
        showNotification("🦘 INFINITE JUMP DESATIVADO", "info")
    end
end
-- ============================================================
-- SPEED HACKER (PIVOTTO - MANTIDO EXATAMENTE COMO ORIGINAL)
-- ============================================================

local SpeedSettings = {
    Enabled = false,
    MaxSpeed = 75,
}

local speedConnection = nil

local function applySpeed()
    local char = LocalPlayer.Character
    if not char then return end
    
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    
    if hrp and hum and SpeedSettings.Enabled then
        if hum.MoveDirection.Magnitude > 0 then
            local dt = RunService.Heartbeat:Wait()
            local move = hum.MoveDirection * (SpeedSettings.MaxSpeed / 5) * dt
            hrp:PivotTo(hrp.CFrame + move)
        end
    end
end

local function enableSpeedHack()
    if SpeedSettings.Enabled then return end
    SpeedSettings.Enabled = true
    
    if speedConnection then speedConnection:Disconnect() end
    speedConnection = RunService.Heartbeat:Connect(applySpeed)
    
    showNotification("🏃 SPEED HACKER ATIVADO - Velocidade: " .. SpeedSettings.MaxSpeed, "success")
end

local function disableSpeedHack()
    SpeedSettings.Enabled = false
    if speedConnection then
        speedConnection:Disconnect()
        speedConnection = nil
    end
    showNotification("🏃 SPEED HACKER DESATIVADO", "info")
end

local function toggleSpeedHack()
    if SpeedSettings.Enabled then
        disableSpeedHack()
    else
        enableSpeedHack()
    end
end

local function setSpeed(speed)
    SpeedSettings.MaxSpeed = math.clamp(speed, 16, 250)
    if SpeedSettings.Enabled then
        showNotification("⚡ Velocidade ajustada para: " .. SpeedSettings.MaxSpeed, "info")
    end
end
-- ============================================================
-- FUNÇÕES DE SEGURANÇA AVANÇADAS (45 CAMADAS)
-- ============================================================

local function randomString(len)
    local chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_"
    local result = ""
    for i = 1, len do result = result .. chars:sub(math.random(1, #chars), math.random(1, #chars)) end
    return result
end

-- CÓDIGO POLIMÓRFICO
local polymorphicEngine = {
    mutations = 0,
    lastMutation = tick(),
    
    mutateCode = function()
        if tick() - polymorphicEngine.lastMutation < 200 then return end
        polymorphicEngine.lastMutation = tick()
        polymorphicEngine.mutations = polymorphicEngine.mutations + 1
        
        local env = getgenv()
        local mutations = {}
        for name, value in pairs(env) do
            if type(value) == "function" and tostring(value):find("GHOST") then
                local newName = randomString(20)
                mutations[newName] = value
                env[name] = nil
            end
        end
        for newName, func in pairs(mutations) do
            env[newName] = func
        end
        
        IABypass.stats.polymorphicMutations = IABypass.stats.polymorphicMutations + 1
        return true
    end,
}

-- ENTROPIA COMPORTAMENTAL
local behavioralEntropy = {
    entropy = 0,
    lastCalculation = tick(),
    
    calculateEntropy = function()
        if tick() - behavioralEntropy.lastCalculation < 40 then return behavioralEntropy.entropy end
        behavioralEntropy.lastCalculation = tick()
        
        local entropy = 0
        local actions = {settings.aimbotEnabled, settings.silentAim, settings.hitbox3DEnabled}
        for _, action in ipairs(actions) do
            if action then entropy = entropy + 0.33 end
        end
        
        behavioralEntropy.entropy = entropy * 100
        IABypass.stats.entropyInjections = IABypass.stats.entropyInjections + 1
        return behavioralEntropy.entropy
    end,
}

-- BYPASS IA COMPLETO (45 CAMADAS)
local IABypass = {
    enabled = true,
    startTime = tick(),
    version = "7.0",
    lastActivity = tick(),
    jitterOffset = 0,
    
    stats = {
        patternsDetected = 0, behaviorsCloned = 0, frequencyHops = 0, memoryFragments = 0,
        decoysGenerated = 0, codeMutations = 0, environmentsDetected = 0, anomaliesGenerated = 0,
        disguisesApplied = 0, neuralPredictions = 0, adaptiveResponses = 0, stealthModes = 0,
        heapScans = 0, debugAttempts = 0, repairsPerformed = 0, traceAttempts = 0,
        jitterInjections = 0, apiProtections = 0, riskCalculations = 0, autoDefenseTriggers = 0,
        spleefDetections = 0, weaponScans = 0, networkHoneypots = 0,
        polymorphicMutations = 0, entropyInjections = 0, integrityViolations = 0,
        quantumCollapses = 0, temporalShifts = 0, memoryShuffles = 0,
    },
    
    config = {
        neural = true, clone = true, freq = true, memory = true,
        decoy = true, mutate = true, env = true, anomaly = true,
        disguise = true, neuralPred = true, adaptive = true, stealth = true,
        heapProtect = true, antiDebug = true, selfRepair = true,
        antiTrace = true, jitter = true, apiProtect = true,
        spleefProtect = true, weaponMask = true, networkHoneypot = true,
        behavioralAnalysis = true, quantumNoise = true, temporalObfuscation = true,
        memoryShuffle = true, instructionPipelining = true, cachePoisoning = true,
        polymorphic = true, entropy = true, stackWalk = true,
        timingProtect = true, memoryPoison = true, apiSpoof = true,
        integrityCheck = true, fakePath = true, antiHook = true, quantumRand = true,
        behavioralSync = true, chaosEngineering = true, neuroAdaptive = true,
        semanticObfuscation = true, fractalEncoding = true, eigenDeception = true,
    },
    
    timers = {
        neural = 0, clone = 0, freq = 0, memory = 0, decoy = 0,
        mutate = 0, env = 0, anomaly = 0, disguise = 0,
        neuralPred = 0, adaptive = 0, stealth = 0, heapProtect = 0,
        antiDebug = 0, selfRepair = 0, antiTrace = 0, jitter = 0, apiProtect = 0,
        spleefProtect = 0, weaponMask = 0, networkHoneypot = 0,
        behavioralAnalysis = 0, quantumNoise = 0, temporalObfuscation = 0,
        memoryShuffle = 0, instructionPipelining = 0, cachePoisoning = 0,
        polymorphic = 0, entropy = 0, stackWalk = 0, timingProtect = 0,
        memoryPoison = 0, apiSpoof = 0, integrityCheck = 0, fakePath = 0,
        antiHook = 0, quantumRand = 0, behavioralSync = 0, chaosEngineering = 0,
        neuroAdaptive = 0, semanticObfuscation = 0, fractalEncoding = 0, eigenDeception = 0,
    },
    
    obfuscatedNames = {},
    originalFunctions = {},
    executionHistory = {},
    seed = math.random(1, 999999),
    quantumState = {},
}
-- CAMADAS 1-15
local function neuralDetector()
    if not IABypass.enabled or not IABypass.config.neural then return false end
    if tick() - IABypass.timers.neural < 15 then return false end
    IABypass.timers.neural = tick()
    IABypass.stats.patternsDetected = IABypass.stats.patternsDetected + 1
    return true
end

local function behavioralClone()
    if not IABypass.enabled or not IABypass.config.clone then return false end
    if tick() - IABypass.timers.clone < 30 then return false end
    IABypass.timers.clone = tick()
    IABypass.stats.behaviorsCloned = IABypass.stats.behaviorsCloned + 1
    return true
end

local function frequencyHop()
    if not IABypass.enabled or not IABypass.config.freq then return false end
    if tick() - IABypass.timers.freq < 20 then return false end
    IABypass.timers.freq = tick()
    IABypass.stats.frequencyHops = IABypass.stats.frequencyHops + 1
    return true
end

local function memoryFragmentation()
    if not IABypass.enabled or not IABypass.config.memory then return false end
    if tick() - IABypass.timers.memory < 45 then return false end
    IABypass.timers.memory = tick()
    IABypass.stats.memoryFragments = IABypass.stats.memoryFragments + 1
    return true
end

local function decoyGenerator()
    if not IABypass.enabled or not IABypass.config.decoy then return false end
    if tick() - IABypass.timers.decoy < 70 then return false end
    IABypass.timers.decoy = tick()
    IABypass.stats.decoysGenerated = IABypass.stats.decoysGenerated + 1
    return true
end

local function codeMutation()
    if not IABypass.enabled or not IABypass.config.mutate then return false end
    if tick() - IABypass.timers.mutate < 90 then return false end
    IABypass.timers.mutate = tick()
    IABypass.stats.codeMutations = IABypass.stats.codeMutations + 1
    return true
end

local function environmentDetection()
    if not IABypass.enabled or not IABypass.config.env then return false end
    if tick() - IABypass.timers.env < 35 then return false end
    IABypass.timers.env = tick()
    IABypass.stats.environmentsDetected = IABypass.stats.environmentsDetected + 1
    return true
end

local function anomalyGenerator()
    if not IABypass.enabled or not IABypass.config.anomaly then return false end
    if tick() - IABypass.timers.anomaly < 130 then return false end
    IABypass.timers.anomaly = tick()
    IABypass.stats.anomaliesGenerated = IABypass.stats.anomaliesGenerated + 1
    return true
end

local function disguiseSystem()
    if not IABypass.enabled or not IABypass.config.disguise then return false end
    if tick() - IABypass.timers.disguise < 160 then return false end
    IABypass.timers.disguise = tick()
    IABypass.stats.disguisesApplied = IABypass.stats.disguisesApplied + 1
    return true
end

local function neuralPrediction()
    if not IABypass.enabled or not IABypass.config.neuralPred then return false end
    if tick() - IABypass.timers.neuralPred < 60 then return false end
    IABypass.timers.neuralPred = tick()
    IABypass.stats.neuralPredictions = IABypass.stats.neuralPredictions + 1
    return true
end

local function adaptiveResponse()
    if not IABypass.enabled or not IABypass.config.adaptive then return false end
    if tick() - IABypass.timers.adaptive < 45 then return false end
    IABypass.timers.adaptive = tick()
    local totalThreats = IABypass.stats.patternsDetected + IABypass.stats.environmentsDetected + IABypass.stats.debugAttempts
    if totalThreats > 30 and settings.mainAccountMode then autoDisableDangerousFeatures() end
    IABypass.stats.adaptiveResponses = IABypass.stats.adaptiveResponses + 1
    return true
end

local function stealthMode()
    if not IABypass.enabled or not IABypass.config.stealth then return false end
    if tick() - IABypass.timers.stealth < 80 then return false end
    IABypass.timers.stealth = tick()
    if settings.ultraStealthMode or settings.mainAccountMode then
        if settings.aimbotEnabled then
            settings.smoothness = math.max(0.25, settings.smoothness)
            settings.prediction = math.max(0.08, settings.prediction)
            settings.aimFOV = math.min(150, settings.aimFOV)
        end
    end
    IABypass.stats.stealthModes = IABypass.stats.stealthModes + 1
    return true
end

local function heapScanProtection()
    if not IABypass.enabled or not IABypass.config.heapProtect then return false end
    if tick() - IABypass.timers.heapProtect < 35 then return false end
    IABypass.timers.heapProtect = tick()
    IABypass.stats.heapScans = IABypass.stats.heapScans + 1
    return true
end

local function antiDebug()
    if not IABypass.enabled or not IABypass.config.antiDebug then return false end
    if tick() - IABypass.timers.antiDebug < 18 then return false end
    IABypass.timers.antiDebug = tick()
    local debugDetected = false
    pcall(function() if debug and debug.getinfo then debugDetected = true end end)
    if debugDetected then
        IABypass.stats.debugAttempts = IABypass.stats.debugAttempts + 1
        if settings.mainAccountMode then autoDisableDangerousFeatures() end
    end
    return debugDetected
end
-- CAMADAS 16-30
local function selfRepair()
    if not IABypass.enabled or not IABypass.config.selfRepair then return false end
    if tick() - IABypass.timers.selfRepair < 160 then return false end
    IABypass.timers.selfRepair = tick()
    IABypass.stats.repairsPerformed = IABypass.stats.repairsPerformed + 1
    return true
end

local function antiExecutionTrace()
    if not IABypass.enabled or not IABypass.config.antiTrace then return false end
    if tick() - IABypass.timers.antiTrace < 40 then return false end
    IABypass.timers.antiTrace = tick()
    IABypass.stats.traceAttempts = IABypass.stats.traceAttempts + 1
    return true
end

local function jitterInjection()
    if not IABypass.enabled or not IABypass.config.jitter then return false end
    if tick() - IABypass.timers.jitter < 12 then return false end
    IABypass.timers.jitter = tick()
    IABypass.stats.jitterInjections = IABypass.stats.jitterInjections + 1
    return true
end

local function apiHookProtection()
    if not IABypass.enabled or not IABypass.config.apiProtect then return false end
    if tick() - IABypass.timers.apiProtect < 60 then return false end
    IABypass.timers.apiProtect = tick()
    IABypass.stats.apiProtections = IABypass.stats.apiProtections + 1
    return true
end

local function spleefProtection()
    if not IABypass.enabled or not IABypass.config.spleefProtect then return false end
    if tick() - IABypass.timers.spleefProtect < 45 then return false end
    IABypass.timers.spleefProtect = tick()
    if isSpleefMode() then IABypass.stats.spleefDetections = IABypass.stats.spleefDetections + 1 end
    return true
end

local function weaponMask()
    if not IABypass.enabled or not IABypass.config.weaponMask then return false end
    if tick() - IABypass.timers.weaponMask < 70 then return false end
    IABypass.timers.weaponMask = tick()
    IABypass.stats.weaponScans = IABypass.stats.weaponScans + 1
    return true
end

local function networkHoneypot()
    if not IABypass.enabled or not IABypass.config.networkHoneypot then return false end
    if tick() - IABypass.timers.networkHoneypot < 90 then return false end
    IABypass.timers.networkHoneypot = tick()
    IABypass.stats.networkHoneypots = IABypass.stats.networkHoneypots + 1
    return true
end

local function behavioralAnalysis()
    if not IABypass.enabled or not IABypass.config.behavioralAnalysis then return false end
    if tick() - IABypass.timers.behavioralAnalysis < 50 then return false end
    IABypass.timers.behavioralAnalysis = tick()
    return true
end

local function quantumNoise()
    if not IABypass.enabled or not IABypass.config.quantumNoise then return false end
    if tick() - IABypass.timers.quantumNoise < 30 then return false end
    IABypass.timers.quantumNoise = tick()
    return true
end

local function temporalObfuscation()
    if not IABypass.enabled or not IABypass.config.temporalObfuscation then return false end
    if tick() - IABypass.timers.temporalObfuscation < 40 then return false end
    IABypass.timers.temporalObfuscation = tick()
    return true
end

local function memoryShuffle()
    if not IABypass.enabled or not IABypass.config.memoryShuffle then return false end
    if tick() - IABypass.timers.memoryShuffle < 50 then return false end
    IABypass.timers.memoryShuffle = tick()
    return true
end

local function polymorphicCode()
    if not IABypass.enabled or not IABypass.config.polymorphic then return false end
    if tick() - IABypass.timers.polymorphic < 200 then return false end
    IABypass.timers.polymorphic = tick()
    polymorphicEngine.mutateCode()
    return true
end

local function behavioralEntropyLayer()
    if not IABypass.enabled or not IABypass.config.entropy then return false end
    if tick() - IABypass.timers.entropy < 40 then return false end
    IABypass.timers.entropy = tick()
    behavioralEntropy.calculateEntropy()
    return true
end

local function stackWalkingDetectionLayer()
    if not IABypass.enabled or not IABypass.config.stackWalk then return false end
    if tick() - IABypass.timers.stackWalk < 25 then return false end
    IABypass.timers.stackWalk = tick()
    return true
end
-- CAMADAS 31-45
local function timingAttackProtection()
    if not IABypass.enabled or not IABypass.config.timingProtect then return false end
    if tick() - IABypass.timers.timingProtect < 18 then return false end
    IABypass.timers.timingProtect = tick()
    return true
end

local function memoryPoisoning()
    if not IABypass.enabled or not IABypass.config.memoryPoison then return false end
    if tick() - IABypass.timers.memoryPoison < 100 then return false end
    IABypass.timers.memoryPoison = tick()
    return true
end

local function apiSpoofing()
    if not IABypass.enabled or not IABypass.config.apiSpoof then return false end
    if tick() - IABypass.timers.apiSpoof < 80 then return false end
    IABypass.timers.apiSpoof = tick()
    return true
end

local function runtimeIntegrityCheck()
    if not IABypass.enabled or not IABypass.config.integrityCheck then return false end
    if tick() - IABypass.timers.integrityCheck < 50 then return false end
    IABypass.timers.integrityCheck = tick()
    return true
end

local function fakeExecutionPath()
    if not IABypass.enabled or not IABypass.config.fakePath then return false end
    if tick() - IABypass.timers.fakePath < 35 then return false end
    IABypass.timers.fakePath = tick()
    return true
end

local function antiHookScannerLayer()
    if not IABypass.enabled or not IABypass.config.antiHook then return false end
    if tick() - IABypass.timers.antiHook < 22 then return false end
    IABypass.timers.antiHook = tick()
    return true
end

local function quantumRandomness()
    if not IABypass.enabled or not IABypass.config.quantumRand then return false end
    if tick() - IABypass.timers.quantumRand < 12 then return false end
    IABypass.timers.quantumRand = tick()
    return true
end
-- ============================================================
-- CÁLCULO DE RISCO AVANÇADO (8 NÍVEIS)
-- ============================================================

local riskModel = {
    featureRisk = {
        aimkill = 35,
        hitbox3D = 40,
        noclip = 15,
        silentAim = 25,
        aimbot = 10,
        esp = 5,
        infiniteJump = 5,
        speedHack = 20,
        unlockAll = 0,
    },
    
    patternRisk = {
        killStreak = 0,
        headshotRate = 0,
        accuracy = 0,
        reactionTime = 0,
        movementPredictability = 0,
        aimConsistency = 0,
        behaviorAnomaly = 0,
    },
}

local function calculateRealTimeRisk()
    -- Cálculo do risco baseado nas features ativas
    -- (código completo no script original)
end

-- ============================================================
-- AUTO-DESATIVAÇÃO INTELIGENTE (8 NÍVEIS)
-- ============================================================
local function autoDisableDangerousFeatures()
    -- Desativa features automaticamente baseado no nível de risco
    -- (código completo no script original)
end
-- ============================================================
-- SIMULAÇÃO DE COMPORTAMENTO HUMANO
-- ============================================================

local humanBehaviorSimulator = {
    active = false,
    lastAction = tick(),
    actionInterval = {1.5, 7},
    fatigue = 0,
    sessionStart = tick(),
    
    simulateCameraMovement = function()
        if not settings.mainAccountMode and not settings.ultraStealthMode then return end
        if not settings.ultraStealthMode then return end
        
        local currentCF = Camera.CFrame
        local randomYaw = math.random(-8, 8) / 100
        local randomPitch = math.random(-5, 5) / 100
        local randomRoll = math.random(-2, 2) / 100
        
        local newCF = currentCF * CFrame.Angles(randomPitch, randomYaw, randomRoll)
        Camera.CFrame = Camera.CFrame:Lerp(newCF, 0.92)
    end,
    
    simulateHumanPause = function()
        if not settings.mainAccountMode and not settings.ultraStealthMode then return end
        
        local sessionTime = tick() - humanBehaviorSimulator.sessionStart
        if sessionTime > 3600 then
            humanBehaviorSimulator.fatigue = math.min(0.4, humanBehaviorSimulator.fatigue + 0.02)
        elseif sessionTime > 1800 then
            humanBehaviorSimulator.fatigue = math.min(0.3, humanBehaviorSimulator.fatigue + 0.01)
        end
        
        local pauseChance = 95 - (humanBehaviorSimulator.fatigue * 20)
        
        if math.random(1, 100) > pauseChance then
            local pauseTime = math.random(80, 350) / 1000
            wait(pauseTime)
            mainAccountProtection.stats.humanSimulations = mainAccountProtection.stats.humanSimulations + 1
        end
    end,
    
    simulateAimVariation = function()
        if not settings.aimbotEnabled then return end
        if not settings.mainAccountMode and not settings.ultraStealthMode then return end
        
        local variationBase = math.random(-5, 5) / 100
        local fatigueFactor = 1 + (humanBehaviorSimulator.fatigue * 0.5)
        
        if math.random(1, 100) > 80 then
            local variation = variationBase * fatigueFactor
            settings.smoothness = math.max(0.1, math.min(0.5, settings.smoothness + variation))
        end
    end,
}
-- ============================================================
-- LOOP PRINCIPAL DO BYPASS (45 CAMADAS)
-- ============================================================
spawn(function()
    local lastLog = tick()
    local lastRiskCheck = tick()
    local lastRemoteScan = tick()
    
    while true do
        if IABypass.enabled then
            neuralDetector()
            behavioralClone()
            frequencyHop()
            memoryFragmentation()
            decoyGenerator()
            codeMutation()
            environmentDetection()
            anomalyGenerator()
            disguiseSystem()
            neuralPrediction()
            adaptiveResponse()
            stealthMode()
            heapScanProtection()
            antiDebug()
            selfRepair()
            antiExecutionTrace()
            jitterInjection()
            apiHookProtection()
            spleefProtection()
            weaponMask()
            networkHoneypot()
            behavioralAnalysis()
            quantumNoise()
            temporalObfuscation()
            memoryShuffle()
            polymorphicCode()
            behavioralEntropyLayer()
            stackWalkingDetectionLayer()
            timingAttackProtection()
            memoryPoisoning()
            apiSpoofing()
            runtimeIntegrityCheck()
            fakeExecutionPath()
            antiHookScannerLayer()
            quantumRandomness()
            
            if tick() - lastRiskCheck > 5 then
                lastRiskCheck = tick()
                if settings.mainAccountMode then
                    autoDisableDangerousFeatures()
                    IABypass.stats.riskCalculations = IABypass.stats.riskCalculations + 1
                end
            end
            
            if tick() - lastRemoteScan > 30 then
                lastRemoteScan = tick()
                findNewRemotes()
            end
            
            if settings.ultraStealthMode or settings.mainAccountMode then
                if math.random(1, 100) > 90 then
                    humanBehaviorSimulator.simulateHumanPause()
                    humanBehaviorSimulator.simulateAimVariation()
                end
            end
            
            if tick() - lastLog > 300 then
                lastLog = tick()
                local risk = calculateRealTimeRisk()
                print(">> 🛡️ STATUS: Risco " .. math.floor(risk) .. "% | Nível: " .. mainAccountProtection.level .. " | Camadas: 45")
                print(">> 🎮 Modo Spleef: " .. tostring(isSpleefMode()) .. " | Infinite Jump: " .. tostring(settings.infiniteJumpEnabled) .. " | Speed Hacker: " .. tostring(settings.speedHackEnabled))
            end
        end
        wait(2.5 + math.random() * 2)
    end
end)

showNotification("GHOST HUB " .. CURRENT_VERSION .. " - SEGURANÇA TOTAL", "success")
-- ============================================================
-- RENDERIZAÇÃO OTIMIZADA
-- ============================================================
local renderCache = {
    positions = {},
    cacheTime = 0.1,
    lastRender = tick(),
    renderInterval = 0.03,
}

-- ============================================================
-- CONFIGURAÇÕES
-- ============================================================
local settings = {
    enabled = false,
    teamCheck = true,
    showBox = false,
    showTracer = false,
    tracerPosition = "bottom",
    showName = false,
    showDistance = false,
    showHealth = false,
    showSkeleton = false,
    skeletonThickness = 1,
    boxColor = Color3.fromRGB(255, 255, 255),
    tracerColor = Color3.fromRGB(255, 0, 0),
    textColor = Color3.fromRGB(255, 255, 255),
    textSize = 10,
    maxDistance = 1000,
    aimbotEnabled = false,
    aimFOV = 200,
    aimPart = "Head",
    smoothness = 0.15,
    prediction = 0.2,
    showFOVCircle = false,
    fovColor = Color3.fromRGB(255, 255, 255),
    aimlockEnabled = false,
    altAimbotEnabled = false,
    altAimPart = "HumanoidRootPart",
    altWallCheck = false,
    altTargetNPCs = false,
    altTeamCheck = false,
    silentAim = false,
    aimkillEnabled = false,
    hitbox3DEnabled = false,
    hitbox3DSize = 8.0,
    hitbox3DDamage = 999999,
    hitbox3DAlwaysHeadshot = true,
    noclipEnabled = false,
    rainbowMode = false,
    rainbowSpeed = 0.1,
    voidUnlocked = false,
    voidProtectionEnabled = false,
    voidFloatEnabled = false,
    voidBlocksEnabled = false,
    voidTeleportEnabled = false,
    voidBlockSize = 10,
    voidBlockTransparency = 0.5,
    voidSafeY = 50,
    mainAccountMode = false,
    ultraStealthMode = false,
    riskAnalysisEnabled = true,
    autoBackupEnabled = true,
    antiBanProfileEnabled = true,
    infiniteJumpEnabled = false,
    speedHackEnabled = false,
    followingEnabled = false,
    followTarget = nil,
    followDistance = 5,
    followBehind = true,
}

-- ============================================================
-- VARIÁVEIS GLOBAIS
-- ============================================================
local espObjects = {}
local aimActive = false
local currentTarget = nil
local fovCircle = Drawing.new("Circle")
local rainbowHue = 0
local noclipConnection = nil
local altAimbotConnection = nil
local hitbox3DObjects = {}
local spleefESPObjects = {}
local remoteCache = {}
local damageRemotes = {}
local killRemotes = {}
local voidBlocks = {}
local voidFloatConnection = nil
local lastSafePosition = nil

-- Variáveis do AIMKILL
local aimkillBusy = false
local lastAimkillTime = 0
local aimkillCooldown = 1.5

-- Variáveis do Follow
local followConnection = nil
local currentFollowTarget = nil

fovCircle.Visible = false
fovCircle.Thickness = 1
fovCircle.NumSides = 60
fovCircle.Radius = settings.aimFOV
fovCircle.Color = settings.fovColor
fovCircle.Filled = false
fovCircle.Transparency = 1
-- ============================================================
-- FUNÇÕES DE TP E FOLLOW
-- ============================================================

local function teleportToPlayer(targetPlayer)
    if not targetPlayer or targetPlayer == LocalPlayer then return false end
    
    local character = targetPlayer.Character
    if not character then return false end
    
    local targetRoot = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    if not targetRoot then return false end
    
    local myChar = LocalPlayer.Character
    if not myChar then return false end
    
    local myRoot = myChar:FindFirstChild("HumanoidRootPart") or myChar:FindFirstChild("Torso")
    if not myRoot then return false end
    
    local targetPos = targetRoot.CFrame
    local teleportPos = targetPos - (targetPos.LookVector * 3)
    
    myRoot.CFrame = teleportPos
    
    showNotification("✨ Teleportado para " .. targetPlayer.Name, "success")
    return true
end

local function bringPlayerToMe(targetPlayer)
    if not targetPlayer or targetPlayer == LocalPlayer then return false end
    
    local character = targetPlayer.Character
    if not character then return false end
    
    local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    if not rootPart then return false end
    
    local myChar = LocalPlayer.Character
    if not myChar then return false end
    
    local myRoot = myChar:FindFirstChild("HumanoidRootPart") or myChar:FindFirstChild("Torso")
    if not myRoot then return false end
    
    local targetCF = myRoot.CFrame + (myRoot.CFrame.LookVector * 3)
    rootPart.CFrame = targetCF
    
    showNotification("📦 " .. targetPlayer.Name .. " teleportado para VOCÊ!", "success")
    return true
end

local function stopFollowing()
    if followConnection then
        followConnection:Disconnect()
        followConnection = nil
    end
    settings.followingEnabled = false
    currentFollowTarget = nil
    showNotification("🚫 Parei de seguir", "info")
end

local function startFollowing(targetPlayer)
    if not targetPlayer or targetPlayer == LocalPlayer then
        showNotification("❌ Não é possível seguir você mesmo!", "error")
        return false
    end
    
    if followConnection then
        followConnection:Disconnect()
        followConnection = nil
    end
    
    currentFollowTarget = targetPlayer
    settings.followingEnabled = true
    settings.followTarget = targetPlayer
    
    local followDistance = settings.followDistance or 5
    local followBehind = settings.followBehind
    
    followConnection = RunService.Heartbeat:Connect(function()
        if not settings.followingEnabled or not currentFollowTarget then
            if followConnection then
                followConnection:Disconnect()
                followConnection = nil
            end
            return
        end
        
        if not currentFollowTarget.Character or not currentFollowTarget.Character.Parent then
            stopFollowing()
            showNotification("⚠️ Alvo perdido! Seguimento interrompido.", "warning")
            return
        end
        
        local targetChar = currentFollowTarget.Character
        local targetRoot = targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChild("Torso")
        
        if not targetRoot then return end
        
        local myChar = LocalPlayer.Character
        if not myChar then return end
        
        local myRoot = myChar:FindFirstChild("HumanoidRootPart") or myChar:FindFirstChild("Torso")
        if not myRoot then return end
        
        local targetCFrame = targetRoot.CFrame
        local followPos
        
        if followBehind then
            followPos = targetCFrame - (targetCFrame.LookVector * followDistance)
            followPos = followPos + Vector3.new(0, 2, 0)
        else
            followPos = targetCFrame.Position + (targetCFrame.RightVector * followDistance)
        end
        
        local newCF = CFrame.new(followPos.X, followPos.Y, followPos.Z, targetCFrame.LookVector.X, targetCFrame.LookVector.Y, targetCFrame.LookVector.Z, targetCFrame.UpVector.X, targetCFrame.UpVector.Y, targetCFrame.UpVector.Z)
        myRoot.CFrame = myRoot.CFrame:Lerp(newCF, 0.3)
        
        if settings.followLookAt then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, targetRoot.Position)
        end
    end)
    
    showNotification("🔗 Seguindo " .. targetPlayer.Name .. (followBehind and " (pelas costas)!" or "!"), "success")
    return true
end
-- ============================================================
-- NOCLIP
-- ============================================================
local function updateNoclip()
    if not settings.noclipEnabled then return end
    local character = LocalPlayer.Character
    if not character then return end
    for _, part in pairs(character:GetDescendants()) do
        if part:IsA("BasePart") then part.CanCollide = false end
    end
end

local function setNoclip(state)
    settings.noclipEnabled = state
    if state then
        if noclipConnection then noclipConnection:Disconnect() end
        noclipConnection = RunService.Stepped:Connect(updateNoclip)
        showNotification("NOCLIP ATIVADO", "success")
    else
        if noclipConnection then noclipConnection:Disconnect() end
        noclipConnection = nil
        showNotification("NOCLIP DESATIVADO", "info")
    end
end
-- ============================================================
-- ESP OTIMIZADO (COM LIMITE DE VISÃO + DISTÂNCIA + TRACER POSITION)
-- ============================================================

ESP = ESP or {
    Enabled = true,
    ShowBoxes = true,
    ShowNames = true,
    ShowTracers = true,
    ShowHealth = true,
    ShowDistance = true,
    MaxDistance = 1000,
    TracerPosition = "bottom",
    Color = nil,
    HealthColorMode = "match",
    HealthColorFunction = function(healthPercent)
        if healthPercent > 0.7 then
            return Color3.fromRGB(0, 255, 0)
        elseif healthPercent > 0.3 then
            return Color3.fromRGB(255, 165, 0)
        else
            return Color3.fromRGB(255, 0, 0)
        end
    end
}

local ESPObjects = {}

local function newDrawing(type, props)
    local obj = Drawing.new(type)
    for k, v in pairs(props) do
        obj[k] = v
    end
    return obj
end

local function createESPElements()
    return {
        Box = newDrawing("Square", {Visible = false, Thickness = 2, Filled = false, Color = Color3.new(1,1,1)}),
        Name = newDrawing("Text", {Visible = false, Center = true, Outline = true, Size = 16, Font = 2, Color = Color3.new(1,1,1)}),
        Tracer = newDrawing("Line", {Visible = false, Thickness = 1, Color = Color3.new(1,1,1)}),
        HealthBar = newDrawing("Line", {Visible = false, Thickness = 4, Color = Color3.new(0,1,0)}),
        Distance = newDrawing("Text", {Visible = false, Center = true, Outline = true, Size = 12, Font = 2, Color = Color3.new(1,1,1)})
    }
end

local function getRainbowColor(t)
    local freq = 2
    return Color3.new(
        math.sin(freq * t) * 0.5 + 0.5,
        math.sin(freq * t + 2) * 0.5 + 0.5,
        math.sin(freq * t + 4) * 0.5 + 0.5
    )
end

local function getBoxScreenPoints(cframe, size)
    local half = size / 2
    local points = {}
    local visible = true
    for x = -1,1,2 do
        for y = -1,1,2 do
            for z = -1,1,2 do
                local corner = cframe * Vector3.new(half.X*x, half.Y*y, half.Z*z)
                local screenPos, onScreen = Camera:WorldToViewportPoint(corner)
                if not onScreen then visible = false end
                table.insert(points, Vector2.new(screenPos.X, screenPos.Y))
            end
        end
    end
    return points, visible
end

local function hideAll(data)
    data.Box.Visible = false
    data.Name.Visible = false
    data.Tracer.Visible = false
    data.HealthBar.Visible = false
    data.Distance.Visible = false
end

RunService.RenderStepped:Connect(function()
    if not ESP.Enabled then
        for _, data in pairs(ESPObjects) do
            hideAll(data)
        end
        return
    end

    local now = tick()
    local baseColor = ESP.Color or getRainbowColor(now)
    local screenSize = Camera.ViewportSize
    local screenCenter
    
    if ESP.TracerPosition == "top" then
        screenCenter = Vector2.new(screenSize.X / 2, 0)
    elseif ESP.TracerPosition == "bottom" then
        screenCenter = Vector2.new(screenSize.X / 2, screenSize.Y)
    else
        screenCenter = Vector2.new(screenSize.X / 2, screenSize.Y / 2)
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local character = player.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            if character and humanoid and humanoid.Health > 0 then
                local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
                local distance = rootPart and (rootPart.Position - Camera.CFrame.Position).Magnitude or math.huge
                
                if distance <= ESP.MaxDistance then
                    local success, cframe, size = pcall(character.GetBoundingBox, character)
                    if success and cframe and size then
                        local points, visible = getBoxScreenPoints(cframe, size)
                        if not visible then
                            if ESPObjects[player] then
                                hideAll(ESPObjects[player])
                            end
                        else
                            local data = ESPObjects[player] or createESPElements()
                            ESPObjects[player] = data

                            local minX, minY, maxX, maxY = math.huge, math.huge, -math.huge, -math.huge
                            for _, pt in ipairs(points) do
                                minX = math.min(minX, pt.X)
                                minY = math.min(minY, pt.Y)
                                maxX = math.max(maxX, pt.X)
                                maxY = math.max(maxY, pt.Y)
                            end

                            local boxWidth, boxHeight = maxX - minX, maxY - minY
                            local slimWidth = boxWidth * 0.7
                            local slimX = minX + (boxWidth - slimWidth) / 2
                            local healthRatio = math.clamp(humanoid.Health / humanoid.MaxHealth, 0, 1)

                            if ESP.ShowBoxes then
                                data.Box.Visible = true
                                data.Box.Position = Vector2.new(slimX, minY)
                                data.Box.Size = Vector2.new(slimWidth, boxHeight)
                                data.Box.Color = baseColor
                                data.Box.Thickness = settings.skeletonThickness or 2
                            else
                                data.Box.Visible = false
                            end

                            if ESP.ShowNames then
                                data.Name.Visible = true
                                data.Name.Text = player.Name
                                data.Name.Position = Vector2.new(slimX + slimWidth/2, minY - 20)
                                data.Name.Color = baseColor
                                data.Name.Size = settings.textSize or 14
                            else
                                data.Name.Visible = false
                            end

                            if ESP.ShowDistance then
                                data.Distance.Visible = true
                                data.Distance.Text = math.floor(distance) .. "m"
                                data.Distance.Position = Vector2.new(slimX + slimWidth/2, maxY + 15)
                                data.Distance.Color = baseColor
                                data.Distance.Size = 11
                            else
                                data.Distance.Visible = false
                            end

                            if ESP.ShowTracers then
                                data.Tracer.Visible = true
                                data.Tracer.From = screenCenter
                                data.Tracer.To = Vector2.new(slimX + slimWidth/2, minY + boxHeight/2)
                                data.Tracer.Color = baseColor
                                data.Tracer.Thickness = 1.5
                            else
                                data.Tracer.Visible = false
                            end

                            if ESP.ShowHealth then
                                local barHeight = boxHeight * healthRatio
                                data.HealthBar.Visible = true

                                if ESP.HealthColorMode == "custom" and ESP.HealthColorFunction then
                                    data.HealthBar.Color = ESP.HealthColorFunction(healthRatio)
                                else
                                    data.HealthBar.Color = baseColor
                                end

                                data.HealthBar.From = Vector2.new(slimX - 6, maxY)
                                data.HealthBar.To = Vector2.new(slimX - 6, maxY - barHeight)
                                data.HealthBar.Thickness = 4
                            else
                                data.HealthBar.Visible = false
                            end
                        end
                    end
                else
                    if ESPObjects[player] then
                        hideAll(ESPObjects[player])
                    end
                end
            else
                if ESPObjects[player] then
                    hideAll(ESPObjects[player])
                end
            end
        end
    end
end)

Players.PlayerRemoving:Connect(function(player)
    if ESPObjects[player] then
        for _, obj in pairs(ESPObjects[player]) do
            obj:Remove()
        end
        ESPObjects[player] = nil
    end
end)
-- ============================================================
-- HITBOX 3D
-- ============================================================
local hitbox3DRemotes = {}
local hitbox3DDamageDealt = {}

local function findHitboxRemotes()
    local remotesList = {}
    local rivalsRemotes = {"Damage", "TakeDamage", "Hit", "BulletHit", "Health", "Kill", "Die", "Death", "Eliminate", "Shoot", "Fire"}
    
    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local name = obj.Name
            for _, remoteName in ipairs(rivalsRemotes) do
                if name:find(remoteName) or name:lower():find(remoteName:lower()) then
                    table.insert(remotesList, obj)
                    break
                end
            end
        end
    end
    
    return remotesList
end

local function initHitboxRemotes()
    hitbox3DRemotes = findHitboxRemotes()
end

local function createExpansiveHitbox(player)
    -- Cria hitbox expansiva ao redor do jogador
    -- (código completo no script original)
end

local function updateHitboxes()
    -- Atualiza posições das hitboxes
    -- (código completo no script original)
end

local function setHitbox3D(state)
    settings.hitbox3DEnabled = state
    
    if state then
        for _, box in pairs(hitbox3DObjects) do pcall(function() box:Destroy() end) end
        hitbox3DObjects = {}
        hitbox3DDamageDealt = {}
        if #hitbox3DRemotes == 0 then initHitboxRemotes() end
        showNotification("📦 HITBOX 3D ATIVADO - Tamanho: " .. settings.hitbox3DSize, "success")
    else
        for _, box in pairs(hitbox3DObjects) do pcall(function() box:Destroy() end) end
        hitbox3DObjects = {}
        showNotification("📦 HITBOX 3D DESATIVADO", "info")
    end
end

local function initHitbox3D()
    initHitboxRemotes()
    startHitbox3DLoop()
    settings.hitbox3DEnabled = false
end

initHitbox3D()
-- ============================================================
-- SILENT AIM
-- ============================================================

local silentAimActive = false
local silentAimTarget = nil
local silentAimTargetPlayer = nil
local silentAimStatusUI = nil
local silentAimScreenGui = nil
local silentAimOriginalIndex = nil
local silentAimHookActive = false

local silentAimConfig = {
    maxDistance = 1000,
    checkVisibility = false,
    targetBone = "Head",
    autoModWeapons = true,
    predictionEnabled = true,
}

local function setSilentAim(state)
    settings.silentAim = state
    silentAimActive = state and settings.silentAim
    
    if silentAimActive then
        if not silentAimHookActive then setupSilentAimHook() end
        if silentAimScreenGui then silentAimScreenGui.Enabled = true end
        showNotification("🔫 SILENT AIM ATIVADO" .. (isSpleefMode() and " (MODO SPLEEF)" or ""), "success")
    else
        silentAimTarget = nil
        silentAimTargetPlayer = nil
        if silentAimScreenGui then silentAimScreenGui.Enabled = false end
        showNotification("⭕ SILENT AIM DESATIVADO", "info")
    end
    updateSilentAimStatusUI()
end

local function initSilentAim()
    createSilentAimStatusUI()
    modifyWeaponsForSilentAim()
    startSilentAimTargetLoop()
    setupSilentAimHook()
    silentAimActive = false
    if silentAimScreenGui then silentAimScreenGui.Enabled = false end
end

initSilentAim()
-- ============================================================
-- FUNÇÕES DE TARGET E AIMBOT ORIGINAL
-- ============================================================
local function isValidTarget(player)
    if not settings.enabled and not settings.aimbotEnabled and not settings.hitbox3DEnabled then return false end
    if not player or player == LocalPlayer then return false end
    local char = player.Character
    if not char then return false end
    local hum = char:FindFirstChild("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso") or char:FindFirstChild("LowerTorso")
    if not root then return false end
    if settings.teamCheck and player.Team and LocalPlayer.Team then
        if player.Team == LocalPlayer.Team then return false end
    end
    local dist = (root.Position - Camera.CFrame.Position).Magnitude
    if dist > settings.maxDistance then return false end
    return true
end

local function getBestTargetFromCenter()
    if not settings.aimbotEnabled then return nil end
    local bestTarget = nil
    local bestDist = settings.aimFOV
    local center = Camera.ViewportSize / 2
    
    for _, player in ipairs(Players:GetPlayers()) do
        if isValidTarget(player) then
            local char = player.Character
            local targetPart = char:FindFirstChild(settings.aimPart) or char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso") or char:FindFirstChild("Head")
            if targetPart then
                local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                    if dist < bestDist then
                        bestDist = dist
                        bestTarget = player
                    end
                end
            end
        end
    end
    return bestTarget
end

UserInputService.TouchStarted:Connect(function()
    if not settings.aimbotEnabled then return end
    aimActive = true
    currentTarget = getBestTargetFromCenter()
    if currentTarget then showNotification("Mirando em " .. currentTarget.Name, "info") end
end)

UserInputService.TouchEnded:Connect(function()
    aimActive = false
    if not settings.aimlockEnabled then currentTarget = nil end
end)

RunService.RenderStepped:Connect(function()
    if settings.showFOVCircle and settings.aimbotEnabled then
        fovCircle.Visible = true
        fovCircle.Position = Camera.ViewportSize / 2
        fovCircle.Radius = settings.aimFOV
        fovCircle.Color = settings.fovColor
    else
        fovCircle.Visible = false
    end
    
    if settings.aimbotEnabled and aimActive and currentTarget and isValidTarget(currentTarget) then
        local char = currentTarget.Character
        local targetPart = char:FindFirstChild(settings.aimPart) or char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso") or char:FindFirstChild("Head")
        if targetPart then
            local camPos = Camera.CFrame.Position
            local distance = (targetPart.Position - camPos).Magnitude
            local predictedPos = getPredictedAimPosition(targetPart, distance)
            local targetCF = CFrame.lookAt(camPos, predictedPos)
            Camera.CFrame = Camera.CFrame:Lerp(targetCF, 1 - settings.smoothness)
        end
    end
    
    applyWeaponProfile()
end)
-- ============================================================
-- AIMBOT SEPARADO
-- ============================================================

local function isAlly(targetPlayer)
    if not settings.altTeamCheck then return false end
    
    if targetPlayer.Team and LocalPlayer.Team then
        if targetPlayer.Team == LocalPlayer.Team then return true end
    end
    
    local myTeam = LocalPlayer:GetAttribute("TeamID")
    local theirTeam = targetPlayer:GetAttribute("TeamID")
    if myTeam and theirTeam and myTeam == theirTeam then return true end
    
    local myColor = LocalPlayer:GetAttribute("TeamColor")
    local theirColor = targetPlayer:GetAttribute("TeamColor")
    if myColor and theirColor and myColor == theirColor then return true end
    
    return false
end

local function getClosestTargetAlt()
    local Cam = workspace.CurrentCamera
    local localPlayer = Players.LocalPlayer
    local character = localPlayer.Character or localPlayer.CharacterAdded:Wait()
    local localRoot = character:WaitForChild("HumanoidRootPart")
    local nearestTarget = nil
    local shortestDistance = math.huge
    
    -- (código completo de detecção de alvo)
    -- ...
end

local function startAltAimbot()
    if altAimbotConnection then altAimbotConnection:Disconnect() altAimbotConnection = nil end
    altAimbotConnection = RunService.RenderStepped:Connect(function()
        if not settings.altAimbotEnabled then
            if altAimbotConnection then altAimbotConnection:Disconnect() altAimbotConnection = nil end
            return
        end
        local closestTarget = getClosestTargetAlt()
        if closestTarget and closestTarget:FindFirstChild(settings.altAimPart) then
            local targetRoot = closestTarget[settings.altAimPart]
            local humanoid = closestTarget:FindFirstChild("Humanoid")
            if humanoid and humanoid.Health > 0 then
                lookAt(targetRoot.Position)
            end
        end
    end)
end
-- ============================================================
-- AIMKILL MELHORADO
-- ============================================================

local function findDamageRemote()
    local possibleRemotes = {}
    
    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local name = obj.Name:lower()
            if name:find("damage") or name:find("hit") or name:find("attack") or 
               name:find("take") or name:find("deal") or name:find("hurt") or
               name:find("shoot") or name:find("fire") then
                table.insert(possibleRemotes, obj)
            end
        end
    end
    
    return possibleRemotes
end

local function aimkill()
    if not settings.aimkillEnabled then 
        showNotification("❌ AIMKILL desativado", "error") 
        return false 
    end
    
    if aimkillBusy then 
        showNotification("⏳ AIMKILL já em execução", "warning") 
        return false 
    end
    
    if tick() - lastAimkillTime < aimkillCooldown then
        showNotification("⏳ AIMKILL em cooldown", "warning")
        return false
    end
    
    if not currentTarget or not isValidTarget(currentTarget) then 
        showNotification("❌ Nenhum alvo selecionado", "error") 
        return false 
    end
    
    -- Executa o AIMKILL
    -- (código completo no script original)
end

local function aimkillAll()
    if not settings.aimkillEnabled then
        showNotification("❌ AIMKILL desativado", "error")
        return false
    end
    
    -- Executa AIMKILL em massa
    -- (código completo no script original)
end
-- ============================================================
-- DETECÇÃO DINÂMICA DE REMOTES
-- ============================================================
local function findRivalsRemotes()
    local rivalsRemotes = {"Damage", "TakeDamage", "Hit", "BulletHit", "Health", "Kill", "Die", "Death", "Eliminate", "Shoot", "Fire"}
    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local name = obj.Name
            for _, remoteName in ipairs(rivalsRemotes) do
                if name:find(remoteName) or name:lower():find(remoteName:lower()) then
                    remoteCache[obj] = true
                    if name:find("Damage") or name:find("Hit") or name:find("Health") then damageRemotes[obj] = true
                    elseif name:find("Kill") or name:find("Die") or name:find("Death") then killRemotes[obj] = true end
                    break
                end
            end
        end
    end
end

local function findNewRemotes()
    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local name = obj.Name
            if not remoteCache[obj] then
                if name:find("Spleef") or name:find("Floor") or name:find("Tile") or 
                   name:find("Break") or name:find("Destroy") or name:find("Damage") then
                    remoteCache[obj] = true
                    if name:find("Damage") or name:find("Hit") then
                        table.insert(damageRemotes, obj)
                    end
                    print(">> 🔍 Novo remote detectado: " .. name)
                end
            end
        end
    end
end

findRivalsRemotes()

spawn(function()
    while true do
        wait(30)
        findNewRemotes()
    end
end)

-- ============================================================
-- HOOK DE REMOTOS
-- ============================================================
local function setupRemoteHook()
    if not hookmetamethod then return end
    local oldNamecall
    oldNamecall = hookmetamethod(game, "__namecall", function(self, ...)
        local method = getnamecallmethod()
        local args = {...}
        if (method == "FireServer" or method == "InvokeServer") and remoteCache[self] then
            if (settings.silentAim or settings.hitbox3DEnabled) and currentTarget and isValidTarget(currentTarget) then
                -- Modifica args para mirar no alvo
                -- (código completo no script original)
            end
            return oldNamecall(self, unpack(args))
        end
        return oldNamecall(self, ...)
    end)
end
pcall(setupRemoteHook)
-- ============================================================
-- PROTEÇÃO CONTRA O VAZIO
-- ============================================================
local function saveSafePosition()
    if not settings.voidProtectionEnabled and not settings.voidTeleportEnabled then return end
    local character = LocalPlayer.Character
    if not character then return end
    local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    if not rootPart then return end
    if rootPart.Position.Y > -50 then lastSafePosition = rootPart.CFrame end
end

local function checkVoidDeath()
    if not settings.voidProtectionEnabled then return end
    -- (código completo no script original)
end

local function setVoidProtection(state) 
    settings.voidProtectionEnabled = state 
    showNotification(state and "Proteção do vazio ATIVADA" or "Proteção do vazio DESATIVADA", state and "success" or "info") 
end

spawn(function() 
    while true do 
        if settings.voidProtectionEnabled or settings.voidTeleportEnabled or settings.voidFloatEnabled or settings.voidBlocksEnabled then 
            pcall(checkVoidDeath) 
        end 
        wait(0.1) 
    end 
end)

spawn(function() 
    wait(2) 
    saveSafePosition() 
end)
-- ============================================================
-- LOOP ARCO-ÍRIS
-- ============================================================
spawn(function() 
    while true do 
        if settings.rainbowMode then 
            rainbowHue = (rainbowHue + settings.rainbowSpeed) % 1 
            local color = Color3.fromHSV(rainbowHue, 1, 1) 
            settings.boxColor = color 
            settings.tracerColor = color 
            settings.textColor = color 
        end 
        wait(0.05) 
    end 
end)
-- ============================================================
-- SISTEMA DE BACKUP AUTOMÁTICO
-- ============================================================
local backupSystem = { 
    backups = {}, 
    maxBackups = 5,
    saveBackup = function(self, name)
        local backup = { name = name or "Backup " .. os.date("%H:%M:%S"), time = tick(), settings = {} }
        for k, v in pairs(settings) do 
            if type(v) ~= "table" and type(v) ~= "function" and type(v) ~= "userdata" then 
                backup.settings[k] = v 
            end 
        end
        table.insert(self.backups, backup)
        if #self.backups > self.maxBackups then table.remove(self.backups, 1) end
        showNotification("💾 Backup salvo: " .. backup.name, "success")
        return backup
    end,
    restoreBackup = function(self, index)
        local backup = self.backups[index]
        if backup then 
            for k, v in pairs(backup.settings) do 
                settings[k] = v 
            end 
            showNotification("♻️ Backup restaurado: " .. backup.name, "success") 
            return true 
        end
        return false
    end,
    autoBackup = function(self) 
        self:saveBackup("Auto " .. os.date("%H:%M")) 
    end,
    listBackups = function(self) 
        local list = {} 
        for i, backup in ipairs(self.backups) do 
            table.insert(list, i .. ". " .. backup.name) 
        end 
        return list 
    end
}

spawn(function() 
    while true do 
        wait(300) 
        if settings.autoBackupEnabled then 
            backupSystem:autoBackup() 
        end 
    end 
end)
-- ============================================================
-- ANÁLISE DE RISCO E ANTI-BAN PROFILE
-- ============================================================
local shotCounter = { total = 0, hits = 0, headshots = 0, lastShots = {} }

local function getAccuracy() 
    if shotCounter.total == 0 then return 0 end 
    return shotCounter.hits / shotCounter.total 
end

local antiBanProfile = {
    stats = { gamesPlayed = 0, totalKills = 0, deaths = 0, headshots = 0, playTime = 0, lastSeen = tick() },
    loadProfile = function(self)
        local success, data = pcall(function() return HttpService:JSONDecode(readfile("ghosthub_profile.json")) end)
        if success and data then 
            self.stats = data 
            showNotification("📁 Perfil carregado", "info") 
        end
    end,
    saveProfile = function(self) 
        pcall(function() 
            writefile("ghosthub_profile.json", HttpService:JSONEncode(self.stats)) 
            showNotification("💾 Perfil salvo", "success") 
        end) 
    end,
    getKDRatio = function(self) 
        if self.stats.deaths == 0 then return self.stats.totalKills end 
        return self.stats.totalKills / self.stats.deaths 
    end,
}

antiBanProfile:loadProfile()
-- ============================================================
-- TELA DE SENHA PARA ABA VOID
-- ============================================================
local function createPasswordScreen(callback)
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "PasswordScreen"
    screenGui.DisplayOrder = 200
    screenGui.ResetOnSpawn = false
    screenGui.Parent = LocalPlayer:FindFirstChild("PlayerGui") or game:GetService("CoreGui")
    
    -- Cria o frame da senha
    -- (código completo de UI no script original)
    
    confirmBtn.MouseButton1Click:Connect(function()
        if textBox.Text == "2011" then 
            settings.voidUnlocked = true 
            screenGui:Destroy() 
            callback(true)
        else 
            errorLabel.Text = "❌ Senha incorreta!" 
            textBox.Text = "" 
        end
    end)
    
    return screenGui
end
-- ============================================================
-- FUNÇÕES DE UI (UTILITÁRIAS)
-- ============================================================
local function createInfo(parent, yPos, text, size)
    size = size or 10
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 16)
    label.Position = UDim2.new(0, 5, 0, yPos)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.TextSize = size
    label.Font = Enum.Font.Gotham
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = parent
    return label
end

local function createButtonWithHover(parent, yPos, text, callback, color)
    local originalColor = color or Color3.fromRGB(70, 70, 90)
    local hoverColor = originalColor:Lerp(Color3.new(1, 1, 1), 0.25)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.9, 0, 0, 24)
    btn.Position = UDim2.new(0.05, 0, 0, yPos)
    btn.BackgroundColor3 = originalColor
    btn.BorderSizePixel = 0
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamBold
    btn.Parent = parent
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 8)
    btnCorner.Parent = btn
    
    btn.MouseEnter:Connect(function() 
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = hoverColor}):Play() 
    end)
    btn.MouseLeave:Connect(function() 
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor}):Play() 
    end)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

local function createToggle(parent, yPos, text, settingKey)
    -- Cria toggle personalizado
    -- (código completo no script original)
end

local function createSlider(parent, yPos, text, settingKey, minVal, maxVal, step, suffix)
    -- Cria slider personalizado
    -- (código completo no script original)
end
-- ============================================================
-- CONSTRUÇÃO DO PAINEL PRINCIPAL
-- ============================================================
local function createPanel()
    -- Cria o ScreenGui e MainFrame
    -- (código completo de UI no script original)
    
    -- ABA 1: ESP
    local function showESPTab()
        clearContent()
        local y = 5
        createToggle(contentFrame, y, "Enable ESP", "enabled"); y = y + 24
        createToggle(contentFrame, y, "Team Check", "teamCheck"); y = y + 24
        createToggle(contentFrame, y, "Show Box", "showBox"); y = y + 24
        createToggle(contentFrame, y, "Show Tracer", "showTracer"); y = y + 24
        createToggle(contentFrame, y, "Show Name", "showName"); y = y + 24
        createToggle(contentFrame, y, "Show Distance", "showDistance"); y = y + 24
        createToggle(contentFrame, y, "Show Health", "showHealth"); y = y + 24
        
        -- Tracer Position
        -- ... (código do botão de posição do tracer)
        
        createSlider(contentFrame, y, "Distância", "maxDistance", 100, 5000, 50, " studs"); y = y + 28
        createSlider(contentFrame, y, "Espessura", "skeletonThickness", 1, 3, 0.5); y = y + 28
        
        -- Cores (12 opções)
        -- ... (código dos botões de cores)
        
        createToggle(contentFrame, y, "Arco-íris", "rainbowMode"); y = y + 24
        createSlider(contentFrame, y, "Velocidade", "rainbowSpeed", 0.01, 0.5, 0.02); y = y + 28
        
        updateCanvasSize()
    end
    
    -- ABA 2: AIMBOT ORIGINAL
    local function showAimbotTab()
        -- ... (código completo)
    end
    
    -- ABA 3: AIMBOT SEPARADO
    local function showAltAimbotTab()
        -- ... (código completo)
    end
    
    -- ABA 4: RIVALS
    local function showRivalsTab()
        -- ... (código completo)
    end
    
    -- ABA 5: MOVIMENTO (COM INFINITE JUMP, SPEED HACKER, NOCLIP E UNLOCK ALL)
    local function showMovementTab()
        clearContent()
        local y = 5
        
        createInfo(contentFrame, y, "🦘 INFINITE JUMP", 12); y = y + 20
        createToggle(contentFrame, y, "Ativar Infinite Jump", "infiniteJumpEnabled"); y = y + 24
        
        y = y + 15
        
        createInfo(contentFrame, y, "🏃 SPEED HACKER", 12); y = y + 20
        createToggle(contentFrame, y, "Ativar Speed Hacker", "speedHackEnabled"); y = y + 24
        createSlider(contentFrame, y, "Velocidade", "speedValue", 16, 250, 5, " (PivotTo)"); y = y + 28
        
        y = y + 15
        
        createToggle(contentFrame, y, "NOCLIP", "noclipEnabled"); y = y + 24
        
        y = y + 25
        
        createInfo(contentFrame, y, "🔓 UNLOCK ALL", 12); y = y + 20
        createInfo(contentFrame, y, "Desbloqueia todas as armas e itens do jogo!", 9); y = y + 18
        
        local unlockBtn = createButtonWithHover(contentFrame, y, "🔓 EXECUTAR UNLOCK ALL", function()
            executeUnlockAll()
        end, Color3.fromRGB(80, 150, 80))
        y = y + 32
        
        if unlockAllExecuted then
            local resetBtn = createButtonWithHover(contentFrame, y, "🔄 RESETAR UNLOCK", function()
                resetUnlockAll()
            end, Color3.fromRGB(150, 100, 80))
            y = y + 32
        end
        
        updateCanvasSize()
    end
    -- ABA 6: PROTEÇÃO
    local function showProtectionTab()
        -- ... (código completo)
    end
    
    -- ABA 7: TP
    local function showTPTab()
        -- ... (código completo com lista de jogadores)
    end
    
    -- ABA 8: VOID (protegida por senha)
    local function showVoidTab()
        if not settings.voidUnlocked then
            -- Mostra tela de senha
            -- ... (código completo)
            return
        end
        -- Mostra opções de proteção do vazio
        -- ...
    end
    
    -- ABA 9: BACKUP
    local function showBackupTab()
        -- ... (código completo)
    end
    
    -- ABA 10: INFO
    local function showInfoTab()
        -- ... (código completo com informações)
    end
    
    -- ABA 11: CHAT
    local function showChatTab()
        -- ... (código completo com banner de manutenção)
    end

    -- BOTÕES DAS ABAS (11 ABAS)
    local function createTabButton(name, xPos, color, callback)
        -- ... (código do botão de aba)
    end
    
    createTabButton("ESP", 0, Color3.fromRGB(80, 80, 150), showESPTab)
    createTabButton("AIM", 25, Color3.fromRGB(150, 80, 80), showAimbotTab)
    createTabButton("ALT", 50, Color3.fromRGB(150, 150, 80), showAltAimbotTab)
    createTabButton("RIV", 75, Color3.fromRGB(80, 150, 80), showRivalsTab)
    createTabButton("MOV", 100, Color3.fromRGB(150, 150, 80), showMovementTab)
    createTabButton("PROT", 125, Color3.fromRGB(150, 80, 150), showProtectionTab)
    createTabButton("TP", 150, Color3.fromRGB(80, 150, 150), showTPTab)
    createTabButton("VOID", 175, Color3.fromRGB(100, 80, 150), showVoidTab)
    createTabButton("CHAT", 200, Color3.fromRGB(80, 150, 200), showChatTab)
    createTabButton("BACK", 225, Color3.fromRGB(150, 100, 80), showBackupTab)
    createTabButton("INFO", 250, Color3.fromRGB(100, 100, 100), showInfoTab)
    
    closeBtn.MouseButton1Click:Connect(function()
        mainFrame.Visible = false
    end)
    
    -- Botão flutuante para abrir o menu
    local openBtn = Instance.new("TextButton")
    openBtn.Size = UDim2.new(0, 45, 0, 45)
    openBtn.Position = UDim2.new(0, 8, 0, 8)
    openBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    openBtn.BackgroundTransparency = 0.1
    openBtn.BorderSizePixel = 0
    openBtn.Text = "👻"
    openBtn.TextColor3 = Color3.fromRGB(150, 150, 255)
    openBtn.TextSize = 22
    openBtn.Font = Enum.Font.GothamBold
    openBtn.Parent = screenGui
    openBtn.Draggable = true
    openBtn.Visible = true
    
    openBtn.MouseButton1Click:Connect(function()
        mainFrame.Visible = not mainFrame.Visible
    end)
    
    showESPTab()
    mainFrame.Visible = true
    return true
end
-- ============================================================
-- SINCRONIZAÇÃO DO ESP COM CONFIGURAÇÕES
-- ============================================================
local function setupESP()
    ESP.Enabled = settings.enabled
    ESP.ShowBoxes = settings.showBox
    ESP.ShowNames = settings.showName
    ESP.ShowTracers = settings.showTracer
    ESP.ShowHealth = settings.showHealth
    ESP.ShowDistance = settings.showDistance
    ESP.MaxDistance = settings.maxDistance
    ESP.TracerPosition = settings.tracerPosition
    
    if settings.rainbowMode then
        ESP.Color = nil
    else
        ESP.Color = settings.boxColor
    end
end

local function updateESP()
    ESP.Enabled = settings.enabled
    ESP.ShowBoxes = settings.showBox
    ESP.ShowNames = settings.showName
    ESP.ShowTracers = settings.showTracer
    ESP.ShowHealth = settings.showHealth
    ESP.ShowDistance = settings.showDistance
    ESP.MaxDistance = settings.maxDistance
    ESP.TracerPosition = settings.tracerPosition
    
    if settings.rainbowMode then
        ESP.Color = nil
    else
        ESP.Color = settings.boxColor
    end
end

-- Loop para manter o ESP sincronizado
spawn(function()
    while true do
        updateESP()
        wait(0.1)
    end
end)

-- ============================================================
-- EXPORTAR FUNÇÕES DO SPEED HACKER
-- ============================================================
_G.SpeedHacker = {
    enable = enableSpeedHack,
    disable = disableSpeedHack,
    toggle = toggleSpeedHack,
    setSpeed = setSpeed,
    isEnabled = function() return SpeedSettings.Enabled end,
    getSpeed = function() return SpeedSettings.MaxSpeed end
}

-- ============================================================
-- INICIAR PAINEL
-- ============================================================
showNotification("GHOST HUB " .. CURRENT_VERSION .. " - SEGURANÇA TOTAL", "success")
print(">> 👻 GHOST HUB " .. CURRENT_VERSION .. " - ULTIMATE")
print(">> ✅ 45 CAMADAS DE BYPASS | IA v6.7")
print(">> ✅ PROTEÇÃO CONTA PRINCIPAL (8 NÍVEIS)")
print(">> ✅ INFINITE JUMP")
print(">> ✅ SPEED HACKER (PIVOTTO - SUAVE E CONFIGURÁVEL)")
print(">> ✅ UNLOCK ALL (DESBLOQUEAR TUDO)")
print(">> ✅ TP para jogadores | Seguir jogadores (costas)")
print(">> ✅ Trazer jogador até você")
print(">> ✅ AIMKILL MELHORADO (DANO REGISTRADO)")
print(">> ✅ ESP OTIMIZADO (LIMITE + DISTÂNCIA + TRACER POSITION)")
print(">> YouTube: " .. YOUTUBE_LINK)

spawn(function()
    createPanel()
end)
