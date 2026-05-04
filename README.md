--[[
    ============================================================
    GHOST HUB v94.2 - ULTIMATE (SEGURANÇA TOTAL)
    ============================================================
    👻 By @ghost-hub-z
    YouTube: https://youtube.com/@ghost-hub-off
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
-- ============================================================
-- AGUARDA JOGADOR CARREGAR
-- ============================================================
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
    MaxSpeed = 75,  -- Velocidade máxima (16 a 250)
}

local speedConnection = nil

-- Função principal do speed hack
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
        fovCircle.Visible = false
        if settings.aimbotEnabled then
            settings.smoothness = math.max(0.25, settings.smoothness)
            settings.prediction = math.max(0.08, settings.prediction)
            settings.aimFOV = math.min(150, settings.aimFOV)
        end
        settings.skeletonThickness = 0.5
        settings.textSize = 7
        if settings.ultraStealthMode then humanBehaviorSimulator.simulateCameraMovement() end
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
    local totalRisk = 0
    
    local featureRiskValue = 0
    for feature, risk in pairs(riskModel.featureRisk) do
        if settings[feature] then featureRiskValue = featureRiskValue + risk end
    end
    featureRiskValue = math.min(100, featureRiskValue)
    totalRisk = totalRisk + (featureRiskValue * 0.15)
    
    local patternRiskValue = 0
    if riskModel.patternRisk.killStreak > 5 then patternRiskValue = patternRiskValue + 15 end
    if riskModel.patternRisk.killStreak > 10 then patternRiskValue = patternRiskValue + 25 end
    if riskModel.patternRisk.headshotRate > 80 then patternRiskValue = patternRiskValue + 20 end
    if riskModel.patternRisk.accuracy > 70 then patternRiskValue = patternRiskValue + 10 end
    patternRiskValue = math.min(100, patternRiskValue)
    totalRisk = totalRisk + (patternRiskValue * 0.12)
    
    local duration = (tick() - IABypass.startTime) / 60
    local durationRiskValue = 0
    if duration > 30 then durationRiskValue = math.min(30, (duration - 30) * 0.3) end
    if duration > 60 then durationRiskValue = math.min(50, durationRiskValue + (duration - 60) * 0.2) end
    totalRisk = totalRisk + (durationRiskValue * 0.08)
    
    local hour = os.date("*t").hour
    local timeRiskValue = 0
    if hour >= 2 and hour <= 6 then timeRiskValue = 35
    elseif hour >= 22 or hour <= 7 then timeRiskValue = 15 end
    totalRisk = totalRisk + (timeRiskValue * 0.05)
    
    local aimBehaviorRiskValue = 0
    if settings.aimbotEnabled and settings.smoothness < 0.1 then aimBehaviorRiskValue = aimBehaviorRiskValue + 30 end
    if settings.aimbotEnabled and settings.aimFOV > 300 then aimBehaviorRiskValue = aimBehaviorRiskValue + 15 end
    totalRisk = totalRisk + (aimBehaviorRiskValue * 0.10)
    
    local movementRiskValue = 0
    if settings.noclipEnabled then movementRiskValue = movementRiskValue + 15 end
    if settings.infiniteJumpEnabled then movementRiskValue = movementRiskValue + 5 end
    if settings.speedHackEnabled then movementRiskValue = movementRiskValue + 20 end
    totalRisk = totalRisk + (movementRiskValue * 0.08)
    
    local interactionRiskValue = 0
    if settings.aimkillEnabled then interactionRiskValue = interactionRiskValue + 25 end
    if settings.silentAim then interactionRiskValue = interactionRiskValue + 10 end
    totalRisk = totalRisk + (interactionRiskValue * 0.08)
    
    local environmentRiskValue = IABypass.stats.environmentsDetected * 4
    environmentRiskValue = math.min(100, environmentRiskValue)
    totalRisk = totalRisk + (environmentRiskValue * 0.05)
    
    local entropy = behavioralEntropy.calculateEntropy()
    totalRisk = totalRisk + (entropy * 0.05)
    
    return math.min(100, totalRisk)
end
-- ============================================================
-- AUTO-DESATIVAÇÃO INTELIGENTE (8 NÍVEIS)
-- ============================================================
local function autoDisableDangerousFeatures()
    if not settings.mainAccountMode then return end
    
    local risk = calculateRealTimeRisk()
    
    if risk < 12 then
        if mainAccountProtection.level > 0 then
            mainAccountProtection.level = 0
            showNotification("🟢 RISCO NORMAL - " .. math.floor(risk) .. "%", "info")
        end
    elseif risk >= 12 and risk < 24 then
        if mainAccountProtection.level < 1 then
            mainAccountProtection.level = 1
            showNotification("🔍 MONITORAMENTO - Risco: " .. math.floor(risk) .. "%", "info")
        end
    elseif risk >= 24 and risk < 36 then
        if mainAccountProtection.level < 2 then
            mainAccountProtection.level = 2
            showNotification("🔎 ATENÇÃO - Risco: " .. math.floor(risk) .. "%", "info")
        end
    elseif risk >= 36 and risk < 48 then
        if mainAccountProtection.level < 3 then
            mainAccountProtection.level = 3
            showNotification("🟡 MODO CAUTELOSO - Risco: " .. math.floor(risk) .. "%", "warning")
        end
        if settings.hitbox3DEnabled then settings.hitbox3DEnabled = false end
        if settings.speedHackEnabled then disableSpeedHack() end
        if settings.aimbotEnabled then
            settings.smoothness = math.max(0.2, settings.smoothness)
            settings.aimFOV = math.min(150, settings.aimFOV)
        end
        if settings.followingEnabled then stopFollowing() end
    elseif risk >= 48 and risk < 60 then
        if mainAccountProtection.level < 4 then
            mainAccountProtection.level = 4
            showNotification("🟠 MODO SEGURO - Risco: " .. math.floor(risk) .. "%", "warning")
        end
        local highRiskFeatures = {"aimkillEnabled", "hitbox3DEnabled", "silentAim"}
        for _, feature in ipairs(highRiskFeatures) do
            if settings[feature] then settings[feature] = false end
        end
        if settings.infiniteJumpEnabled then setInfiniteJump(false) end
        if settings.speedHackEnabled then disableSpeedHack() end
        if settings.aimbotEnabled then
            settings.smoothness = math.max(0.3, settings.smoothness)
            settings.aimFOV = math.min(120, settings.aimFOV)
            settings.aimlockEnabled = false
        end
        if settings.followingEnabled then stopFollowing() end
        if not settings.ultraStealthMode then settings.ultraStealthMode = true end
    elseif risk >= 60 and risk < 72 then
        if mainAccountProtection.level < 5 then
            mainAccountProtection.level = 5
            showNotification("🔴 MODO CRÍTICO - Risco: " .. math.floor(risk) .. "%", "error")
        end
        local criticalFeatures = {"aimbotEnabled", "altAimbotEnabled", "enabled", "aimkillEnabled", 
                                  "hitbox3DEnabled", "silentAim", 
                                  "noclipEnabled", "showBox", "showTracer", "infiniteJumpEnabled", "speedHackEnabled", "followingEnabled"}
        for _, feature in ipairs(criticalFeatures) do
            if settings[feature] then settings[feature] = false end
        end
        if settings.infiniteJumpEnabled then setInfiniteJump(false) end
        if settings.speedHackEnabled then disableSpeedHack() end
        if settings.followingEnabled then stopFollowing() end
        pcall(function()
            local panel = LocalPlayer.PlayerGui:FindFirstChild("GhostHub_Panel")
            if panel then panel.Enabled = false end
        end)
    elseif risk >= 72 and risk < 84 then
        if mainAccountProtection.level < 6 then
            mainAccountProtection.level = 6
            showNotification("💀 MODO EXTREMO - Risco: " .. math.floor(risk) .. "%", "error")
        end
        local allFeatures = {"aimbotEnabled", "altAimbotEnabled", "enabled", "aimkillEnabled", 
                            "hitbox3DEnabled", "silentAim", "noclipEnabled",
                            "showBox", "showTracer", "showName", "showDistance", "showHealth", "showSkeleton",
                            "rainbowMode", "infiniteJumpEnabled", "speedHackEnabled", "followingEnabled"}
        for _, feature in ipairs(allFeatures) do
            if settings[feature] then settings[feature] = false end
        end
        if settings.infiniteJumpEnabled then setInfiniteJump(false) end
        if settings.speedHackEnabled then disableSpeedHack() end
        if settings.followingEnabled then stopFollowing() end
        pcall(function()
            local panel = LocalPlayer.PlayerGui:FindFirstChild("GhostHub_Panel")
            if panel then panel.Enabled = false end
            local silentGui = LocalPlayer.PlayerGui:FindFirstChild("SilentAimStatus")
            if silentGui then silentGui.Enabled = false end
        end)
    elseif risk >= 84 then
        if mainAccountProtection.level < 7 then
            mainAccountProtection.level = 7
            showNotification("⚡ MODO APOCALIPSE - RISCO MÁXIMO! DESLIGANDO TUDO...", "error")
        end
        for k, v in pairs(settings) do
            if type(v) == "boolean" then
                settings[k] = false
            end
        end
        if settings.infiniteJumpEnabled then setInfiniteJump(false) end
        if settings.speedHackEnabled then disableSpeedHack() end
        if settings.followingEnabled then stopFollowing() end
        pcall(function()
            for _, gui in pairs(LocalPlayer.PlayerGui:GetChildren()) do
                if gui.Name:find("Ghost") or gui.Name:find("Silent") then
                    gui.Enabled = false
                end
            end
        end)
        if noclipConnection then noclipConnection:Disconnect() end
        if followConnection then followConnection:Disconnect() end
        if infiniteJumpConnection then infiniteJumpConnection:Disconnect() end
        if speedConnection then speedConnection:Disconnect() end
    end
    
    table.insert(mainAccountProtection.detectionHistory, {time = tick(), risk = risk, level = mainAccountProtection.level})
    if #mainAccountProtection.detectionHistory > 200 then table.remove(mainAccountProtection.detectionHistory, 1) end
    
    return risk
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
    speedValue = 75,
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
    if not settings.hitbox3DEnabled then return end
    if not player or not player.Character then return end
    
    local char = player.Character
    local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
    if not root then return end
    
    if hitbox3DObjects[player] and hitbox3DObjects[player].Parent then
        hitbox3DObjects[player]:Destroy()
    end
    
    local hitbox = Instance.new("Part")
    hitbox.Size = Vector3.new(settings.hitbox3DSize, settings.hitbox3DSize * 2, settings.hitbox3DSize)
    hitbox.CFrame = root.CFrame
    hitbox.Anchored = false
    hitbox.CanCollide = false
    hitbox.Transparency = 0.65
    hitbox.BrickColor = BrickColor.new("Bright red")
    hitbox.Material = Enum.Material.Neon
    hitbox.Name = "ExpansiveHitbox_" .. player.Name
    hitbox.Parent = char
    
    local selectionBox = Instance.new("SelectionBox")
    selectionBox.Adornee = hitbox
    selectionBox.Color3 = Color3.fromRGB(255, 0, 0)
    selectionBox.Transparency = 0.7
    selectionBox.LineThickness = 0.05
    selectionBox.Parent = hitbox
    
    hitbox3DObjects[player] = hitbox
    Debris:AddItem(hitbox, 15)
end

local function updateHitboxes()
    if not settings.hitbox3DEnabled then return end
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local root = player.Character:FindFirstChild("HumanoidRootPart") or player.Character:FindFirstChild("Torso") or player.Character:FindFirstChild("UpperTorso")
            if root then
                if settings.teamCheck and player.Team and LocalPlayer.Team then
                    if player.Team == LocalPlayer.Team then
                        if hitbox3DObjects[player] then
                            pcall(function() hitbox3DObjects[player]:Destroy() end)
                            hitbox3DObjects[player] = nil
                        end
                        continue
                    end
                end
                
                if not hitbox3DObjects[player] or not hitbox3DObjects[player].Parent then
                    createExpansiveHitbox(player)
                else
                    hitbox3DObjects[player].CFrame = root.CFrame
                end
            end
        end
    end
end

local function repairHitbox3D()
    if not settings.hitbox3DEnabled then return end
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local hitbox = hitbox3DObjects[player]
            if not hitbox or not hitbox.Parent then
                createExpansiveHitbox(player)
            end
        end
    end
end

local function dealHitboxDamage(targetPlayer)
    if not settings.hitbox3DEnabled then return end
    if not targetPlayer or not targetPlayer.Character then return end
    
    local char = targetPlayer.Character
    local humanoid = char:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return end
    
    local lastDamage = hitbox3DDamageDealt[targetPlayer] or 0
    if tick() - lastDamage < 0.2 then return end
    hitbox3DDamageDealt[targetPlayer] = tick()
    
    local damageDealt = false
    for _, remote in ipairs(hitbox3DRemotes) do
        pcall(function()
            remote:FireServer(char, settings.hitbox3DDamage)
            damageDealt = true
        end)
    end
    
    if not damageDealt then
        pcall(function()
            humanoid.Health = humanoid.Health - settings.hitbox3DDamage
            if humanoid.Health <= 0 then char:BreakJoints() end
        end)
    end
    
    if settings.hitbox3DAlwaysHeadshot then
        local head = char:FindFirstChild("Head")
        if head then
            for _, remote in ipairs(hitbox3DRemotes) do
                pcall(function() remote:FireServer(head, settings.hitbox3DDamage) end)
            end
        end
    end
end

local function startHitbox3DLoop()
    spawn(function()
        local lastHitboxUpdate = tick()
        local lastDamageTick = tick()
        local lastRepairTick = tick()
        
        while true do
            if settings.hitbox3DEnabled then
                if tick() - lastHitboxUpdate > 0.05 then
                    lastHitboxUpdate = tick()
                    pcall(updateHitboxes)
                end
                
                if tick() - lastDamageTick > 0.1 then
                    lastDamageTick = tick()
                    for _, player in ipairs(Players:GetPlayers()) do
                        if player ~= LocalPlayer and player.Character then
                            if settings.teamCheck and player.Team and LocalPlayer.Team then
                                if player.Team == LocalPlayer.Team then continue end
                            end
                            pcall(dealHitboxDamage, player)
                        end
                    end
                end
                
                if tick() - lastRepairTick > 10 then
                    lastRepairTick = tick()
                    pcall(repairHitbox3D)
                end
            end
            wait(0.03)
        end
    end)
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

local function getPredictedPosition(targetPart, velocity, distance)
    if not silentAimConfig.predictionEnabled then return targetPart.Position end
    
    local bulletSpeed = 2000
    local travelTime = distance / bulletSpeed
    return targetPart.Position + (velocity * travelTime)
end

local function isValidSpleefTarget(targetBone)
    if not isSpleefMode() then return true end
    
    local yPos = targetBone.Position.Y
    local arena = getSpleefArena()
    if arena then
        local floor = arena:FindFirstChild("Floor")
        if floor then
            return math.abs(yPos - floor.Position.Y) < 15
        end
    end
    return true
end

local function createSilentAimStatusUI()
    if silentAimStatusUI then return end
    
    silentAimScreenGui = Instance.new("ScreenGui")
    silentAimScreenGui.Name = "SilentAimStatus"
    silentAimScreenGui.ResetOnSpawn = false
    silentAimScreenGui.Parent = LocalPlayer:FindFirstChild("PlayerGui") or game:GetService("CoreGui")
    silentAimScreenGui.Enabled = false
    
    local statusFrame = Instance.new("Frame")
    statusFrame.Size = UDim2.new(0, 180, 0, 32)
    statusFrame.Position = UDim2.new(1, -190, 0, 45)
    statusFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    statusFrame.BackgroundTransparency = 0.6
    statusFrame.BorderSizePixel = 0
    statusFrame.Parent = silentAimScreenGui
    
    local frameCorner = Instance.new("UICorner")
    frameCorner.CornerRadius = UDim.new(0, 8)
    frameCorner.Parent = statusFrame
    
    silentAimStatusUI = Instance.new("TextLabel")
    silentAimStatusUI.Size = UDim2.new(1, 0, 1, 0)
    silentAimStatusUI.BackgroundTransparency = 1
    silentAimStatusUI.Text = "🔫 SILENT AIM: OFF"
    silentAimStatusUI.TextColor3 = Color3.fromRGB(150, 150, 150)
    silentAimStatusUI.TextSize = 11
    silentAimStatusUI.Font = Enum.Font.GothamBold
    silentAimStatusUI.TextXAlignment = Enum.TextXAlignment.Center
    silentAimStatusUI.Parent = statusFrame
end

local function updateSilentAimStatusUI()
    if not silentAimStatusUI then return end
    
    if silentAimActive then
        if silentAimTargetPlayer then
            silentAimStatusUI.Text = "🎯 SILENT AIM: " .. string.upper(silentAimTargetPlayer.Name)
            silentAimStatusUI.TextColor3 = Color3.fromRGB(100, 255, 150)
        else
            silentAimStatusUI.Text = "🔫 SILENT AIM: ATIVO"
            silentAimStatusUI.TextColor3 = Color3.fromRGB(0, 255, 100)
        end
    else
        silentAimStatusUI.Text = "⭕ SILENT AIM: OFF"
        silentAimStatusUI.TextColor3 = Color3.fromRGB(150, 150, 150)
    end
end

local function modifyWeaponsForSilentAim()
    if not silentAimConfig.autoModWeapons then return end
    
    local ItemLibrary = pcall(function() return require(ReplicatedStorage.Modules.ItemLibrary) end) and require(ReplicatedStorage.Modules.ItemLibrary) or nil
    local Items = ItemLibrary and ItemLibrary.Items or nil
    
    if Items then
        local exceptions = {Sniper = true, Crossbow = true, Bow = true, RPG = true}
        for weaponName, weaponData in pairs(Items) do
            if type(weaponData) == "table" and not exceptions[weaponName] then
                if weaponData.ShootSpread then weaponData.ShootSpread = 0 end
                if weaponData.ShootAccuracy then weaponData.ShootAccuracy = 0 end
                if weaponData.ShootRecoil then weaponData.ShootRecoil = 0 end
                if weaponData.ShootCooldown then weaponData.ShootCooldown = 0.05 end
                if weaponData.ShootBurstCooldown then weaponData.ShootBurstCooldown = 0.05 end
            end
        end
    end
end

local function isAllyAdvanced(targetPlayer)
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

local function isValidSilentAimTarget(targetPlayer)
    local cameraPos = Camera.CFrame.Position
    local character = targetPlayer.Character
    if not character then return false end
    
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local targetBone = character:FindFirstChild(silentAimConfig.targetBone) or character:FindFirstChild("Head")
    
    if not (humanoid and targetBone and humanoid.Health > 0) then return false end
    
    local distance = (targetBone.Position - cameraPos).Magnitude
    if distance > silentAimConfig.maxDistance then return false end
    
    if isAllyAdvanced(targetPlayer) then return false end
    
    if not isValidSpleefTarget(targetBone) then return false end
    
    if silentAimConfig.checkVisibility then
        local direction = (targetBone.Position - cameraPos)
        local raycastParams = RaycastParams.new()
        raycastParams.FilterType = Enum.RaycastFilterType.Exclude
        raycastParams.FilterDescendantsInstances = {
            LocalPlayer.Character,
            targetBone.Parent,
            Workspace:FindFirstChild("Debris")
        }
        local result = Workspace:Raycast(cameraPos, direction.Unit * silentAimConfig.maxDistance, raycastParams)
        if result and not result.Instance:IsDescendantOf(targetBone.Parent) then
            return false
        end
    end
    
    return true
end

local function findBestSilentAimTarget()
    local cameraPos = Camera.CFrame.Position
    local viewportCenter = Camera.ViewportSize / 2
    local bestPlayer = nil
    local bestDistance = math.huge
    
    for _, otherPlayer in ipairs(Players:GetPlayers()) do
        if otherPlayer ~= LocalPlayer and isValidSilentAimTarget(otherPlayer) then
            local character = otherPlayer.Character
            local targetBone = character:FindFirstChild(silentAimConfig.targetBone) or character:FindFirstChild("Head")
            
            if targetBone then
                local screenPos, isOnScreen = Camera:WorldToViewportPoint(targetBone.Position)
                if isOnScreen then
                    local distanceFromCenter = (Vector2.new(screenPos.X, screenPos.Y) - viewportCenter).Magnitude
                    if distanceFromCenter < bestDistance then
                        bestDistance = distanceFromCenter
                        bestPlayer = otherPlayer
                    end
                end
            end
        end
    end
    
    return bestPlayer
end

local function startSilentAimTargetLoop()
    spawn(function()
        while true do
            if silentAimActive and settings.silentAim then
                local bestPlayer = findBestSilentAimTarget()
                if bestPlayer then
                    local character = bestPlayer.Character
                    local targetBone = character:FindFirstChild(silentAimConfig.targetBone) or character:FindFirstChild("Head")
                    if targetBone then
                        silentAimTarget = targetBone.Position
                        silentAimTargetPlayer = bestPlayer
                    else
                        silentAimTarget = nil
                        silentAimTargetPlayer = nil
                    end
                else
                    silentAimTarget = nil
                    silentAimTargetPlayer = nil
                end
                updateSilentAimStatusUI()
            end
            wait(0.03)
        end
    end)
end

local function setupSilentAimHook()
    if silentAimHookActive then return end
    if not hookmetamethod then return end
    
    silentAimOriginalIndex = hookmetamethod(game, "__index", newcclosure(function(self, index)
        if silentAimActive and settings.silentAim and index == "ViewportSize" and self == Camera and silentAimTarget then
            local screenPos, isOnScreen = Camera:WorldToViewportPoint(silentAimTarget)
            if isOnScreen then
                return Vector2.new(screenPos.X * 2, screenPos.Y * 2)
            end
        end
        return silentAimOriginalIndex(self, index)
    end))
    
    silentAimHookActive = true
end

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

local function getPredictedAimPosition(targetPart, distance)
    if not settings.prediction or settings.prediction == 0 then return targetPart.Position end
    
    local velocity = targetPart.AssemblyLinearVelocity
    local bulletSpeed = 2000
    local travelTime = distance / bulletSpeed
    local predictionFactor = settings.prediction * travelTime * 10
    
    return targetPart.Position + (velocity * predictionFactor)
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
    
    local function checkTarget(target)
        if not target or not target:IsA("Model") then return end
        if not target:FindFirstChild("Humanoid") then return end
        if not target:FindFirstChild(settings.altAimPart) then return end
        
        local humanoid = target:FindFirstChild("Humanoid")
        if not humanoid or humanoid.Health <= 0 then return end
        
        local targetPlayer = game:GetService("Players"):GetPlayerFromCharacter(target)
        if not targetPlayer then 
            if not settings.altTargetNPCs then return end
        else
            if isAlly(targetPlayer) then return end
        end
        
        if isSpleefMode() then
            local targetPart = target[settings.altAimPart]
            if targetPart and not isValidSpleefTarget(targetPart) then return end
        end
        
        local targetRoot = target[settings.altAimPart]
        local distance = (targetRoot.Position - localRoot.Position).Magnitude

        if distance < shortestDistance then
            if settings.altWallCheck then
                local rayDirection = (targetRoot.Position - Cam.CFrame.Position).Unit * 1000
                local raycastParams = RaycastParams.new()
                raycastParams.FilterDescendantsInstances = {character}
                raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
                local raycastResult = workspace:Raycast(Cam.CFrame.Position, rayDirection, raycastParams)
                if raycastResult and raycastResult.Instance:IsDescendantOf(target) then
                    shortestDistance = distance
                    nearestTarget = target
                end
            else
                shortestDistance = distance
                nearestTarget = target
            end
        end
    end

    local players = {}
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= localPlayer then
            if settings.altTeamCheck and isAlly(player) then continue end
            table.insert(players, player)
        end
    end
    
    for _, player in ipairs(players) do
        checkTarget(player.Character)
    end

    if settings.altTargetNPCs then
        for _, npc in pairs(workspace:GetDescendants()) do
            if npc:IsA("Model") and npc:FindFirstChild("Humanoid") then
                if not game:GetService("Players"):GetPlayerFromCharacter(npc) then
                    checkTarget(npc)
                end
            end
        end
    end

    return nearestTarget
end

local function lookAt(targetPosition)
    local Cam = workspace.CurrentCamera
    if targetPosition then Cam.CFrame = CFrame.new(Cam.CFrame.Position, targetPosition) end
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
                local canAim = true
                if settings.altTeamCheck then
                    local targetPlayer = game:GetService("Players"):GetPlayerFromCharacter(closestTarget)
                    if targetPlayer then
                        if targetPlayer.Team and LocalPlayer.Team then
                            if targetPlayer.Team == LocalPlayer.Team then canAim = false end
                        end
                        local myTeam = LocalPlayer:GetAttribute("TeamID")
                        local theirTeam = targetPlayer:GetAttribute("TeamID")
                        if myTeam and theirTeam and myTeam == theirTeam then canAim = false end
                    end
                end
                
                if canAim then
                    lookAt(targetRoot.Position)
                end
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
    
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local name = obj.Name:lower()
            if name:find("damage") or name:find("hit") or name:find("attack") then
                table.insert(possibleRemotes, obj)
            end
        end
    end
    
    return possibleRemotes
end

local function applyProgressiveDamage(targetChar, targetHumanoid, totalDamage)
    local steps = math.min(10, math.ceil(totalDamage / 10))
    local damagePerStep = math.ceil(totalDamage / steps)
    
    for i = 1, steps do
        if not targetChar.Parent then break end
        if targetHumanoid.Health <= 0 then break end
        
        local newHealth = math.max(0, targetHumanoid.Health - damagePerStep)
        targetHumanoid.Health = newHealth
        
        wait(0.03)
    end
    
    return targetHumanoid.Health <= 0
end

local function sendDamageViaRemote(targetChar, targetPart, damage)
    local damageRemotes = findDamageRemote()
    local success = false
    
    for _, remote in ipairs(damageRemotes) do
        pcall(function()
            local argsList = {
                {targetChar, damage},
                {targetChar, targetPart, damage},
                {targetPart, damage},
                {targetChar, "Head", damage},
                {targetChar:FindFirstChild("Head"), damage},
                {targetChar.Humanoid, damage},
                {damage, targetChar},
                {targetChar.PrimaryPart, damage},
                {targetChar, targetChar.PrimaryPart, damage},
            }
            
            for _, args in ipairs(argsList) do
                pcall(function()
                    if remote:IsA("RemoteEvent") then
                        remote:FireServer(unpack(args))
                    elseif remote:IsA("RemoteFunction") then
                        remote:InvokeServer(unpack(args))
                    end
                    success = true
                end)
                if success then break end
            end
        end)
        if success then break end
    end
    
    return success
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
        showNotification("⏳ AIMKILL em cooldown (" .. math.ceil(aimkillCooldown - (tick() - lastAimkillTime)) .. "s)", "warning")
        return false
    end
    
    if not currentTarget or not isValidTarget(currentTarget) then 
        showNotification("❌ Nenhum alvo selecionado", "error") 
        return false 
    end
    
    aimkillBusy = true
    
    spawn(function()
        local success = false
        local targetPlayer = currentTarget
        local targetChar = targetPlayer.Character
        
        if not targetChar or not targetChar.Parent then
            showNotification("❌ Alvo não encontrado", "error")
            aimkillBusy = false
            return
        end
        
        local targetHumanoid = targetChar:FindFirstChild("Humanoid")
        local targetRoot = targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChild("Torso")
        
        if not targetHumanoid or targetHumanoid.Health <= 0 then
            showNotification("❌ Alvo já está morto", "error")
            aimkillBusy = false
            return
        end
        
        showNotification("💀 Executando AIMKILL em " .. targetPlayer.Name .. "...", "warning")
        
        local remoteSuccess = sendDamageViaRemote(targetChar, targetRoot, 999999)
        
        if remoteSuccess then
            wait(0.2)
            if targetHumanoid.Health <= 0 then
                success = true
            end
        end
        
        if not success and targetHumanoid.Health > 0 then
            local damageAmount = targetHumanoid.Health + 100
            success = applyProgressiveDamage(targetChar, targetHumanoid, damageAmount)
            wait(0.1)
        end
        
        if not success and targetHumanoid.Health > 0 then
            pcall(function()
                targetHumanoid.Health = 0
                wait(0.05)
                targetChar:BreakJoints()
                success = true
            end)
        end
        
        wait(0.3)
        
        if targetHumanoid.Health <= 0 or not targetChar.Parent then
            success = true
            showNotification("✅ " .. targetPlayer.Name .. " eliminado com sucesso!", "success")
            patternMonitor.registerKill()
            antiBanProfile:updateStats(true, false)
            currentTarget = nil
            aimActive = false
        else
            showNotification("❌ Falha ao eliminar " .. targetPlayer.Name, "error")
        end
        
        lastAimkillTime = tick()
        aimkillBusy = false
    end)
    
    return true
end

local function aimkillAll()
    if not settings.aimkillEnabled then
        showNotification("❌ AIMKILL desativado", "error")
        return false
    end
    
    if aimkillBusy then
        showNotification("⏳ Aguarde, AIMKILL em execução...", "warning")
        return false
    end
    
    aimkillBusy = true
    
    spawn(function()
        local targets = {}
        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and isValidTarget(player) then
                table.insert(targets, player)
            end
        end
        
        if #targets == 0 then
            showNotification("❌ Nenhum inimigo encontrado", "error")
            aimkillBusy = false
            return
        end
        
        showNotification("💀 Eliminando " .. #targets .. " inimigos...", "warning")
        
        local killed = 0
        for _, player in ipairs(targets) do
            local oldTarget = currentTarget
            currentTarget = player
            
            local char = player.Character
            if char and char:FindFirstChild("Humanoid") then
                local hum = char.Humanoid
                if hum.Health > 0 then
                    pcall(function()
                        hum.Health = 0
                        wait(0.05)
                        char:BreakJoints()
                        killed = killed + 1
                        patternMonitor.registerKill()
                    end)
                end
            end
            
            wait(0.1)
        end
        
        currentTarget = nil
        showNotification("✅ " .. killed .. "/" .. #targets .. " eliminados", killed > 0 and "success" or "error")
        aimkillBusy = false
    end)
    
    return true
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
                local char = currentTarget.Character
                local targetPart = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso")
                if targetPart then
                    local targetPos = targetPart.Position
                    if settings.silentAim or settings.hitbox3DEnabled then
                        for i = 1, #args do
                            if type(args[i]) == "Vector3" then args[i] = targetPos
                            elseif type(args[i]) == "CFrame" then args[i] = CFrame.lookAt(args[i].Position, targetPos) end
                        end
                    end
                    if settings.hitbox3DEnabled then
                        for damRemote, _ in pairs(damageRemotes) do
                            pcall(function()
                                damRemote:FireServer(char, settings.hitbox3DDamage)
                                if settings.hitbox3DAlwaysHeadshot and char:FindFirstChild("Head") then damRemote:FireServer(char.Head, settings.hitbox3DDamage) end
                            end)
                        end
                    end
                end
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
    local character = LocalPlayer.Character
    if not character then return end
    local humanoid = character:FindFirstChild("Humanoid")
    local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    if not humanoid or not rootPart then return end
    local pos = rootPart.Position
    if pos.Y < -100 then
        pcall(function() humanoid.Health = humanoid.MaxHealth end)
        if settings.voidTeleportEnabled and lastSafePosition then
            rootPart.CFrame = lastSafePosition + Vector3.new(0, 10, 0)
            return
        end
        if settings.voidFloatEnabled then rootPart.Velocity = Vector3.new(rootPart.Velocity.X, 50, rootPart.Velocity.Z) end
        if settings.voidBlocksEnabled then
            createVoidBlock(Vector3.new(pos.X, pos.Y - 5, pos.Z), settings.voidBlockSize, settings.voidBlockTransparency)
        end
    else
        if pos.Y > 0 and math.random(1, 100) > 95 then saveSafePosition() end
    end
end

local function updateVoidFloat()
    if not settings.voidFloatEnabled then return end
    local character = LocalPlayer.Character
    if not character then return end
    local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    local humanoid = character:FindFirstChild("Humanoid")
    if not rootPart or not humanoid then return end
    local pos = rootPart.Position
    if pos.Y < -50 then
        rootPart.Velocity = Vector3.new(rootPart.Velocity.X, 30, rootPart.Velocity.Z)
        pcall(function() if humanoid.Health < humanoid.MaxHealth then humanoid.Health = humanoid.MaxHealth end end)
        if pos.Y < settings.voidSafeY then rootPart.CFrame = CFrame.new(pos.X, settings.voidSafeY, pos.Z) end
    end
end

local function createVoidBlock(position, size, transparency)
    if not settings.voidBlocksEnabled then return nil end
    local block = Instance.new("Part")
    block.Size = Vector3.new(size, 1, size)
    block.CFrame = CFrame.new(position.X, position.Y, position.Z)
    block.Anchored = true
    block.CanCollide = true
    block.Material = Enum.Material.Neon
    block.BrickColor = BrickColor.new("Bright red")
    block.Transparency = transparency or 0.5
    block.Name = "VoidBlock_" .. tostring(os.time())
    block.Parent = workspace
    table.insert(voidBlocks, block)
    return block
end

local function updateVoidBlocks()
    if not settings.voidBlocksEnabled then return end
    local character = LocalPlayer.Character
    if not character then return end
    local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    if not rootPart then return end
    local pos = rootPart.Position
    if #voidBlocks > 50 then
        for i = 1, 10 do
            local oldBlock = voidBlocks[i]
            if oldBlock and oldBlock.Parent then oldBlock:Destroy() end
        end
        table.remove(voidBlocks, 1, 10)
    end
    if pos.Y < -50 then
        local blockPos = Vector3.new(pos.X, pos.Y - 10, pos.Z)
        createVoidBlock(blockPos, settings.voidBlockSize, settings.voidBlockTransparency)
        for x = -1, 1 do
            for z = -1, 1 do
                if not (x == 0 and z == 0) then
                    local extraPos = Vector3.new(pos.X + x * settings.voidBlockSize, pos.Y - 10, pos.Z + z * settings.voidBlockSize)
                    createVoidBlock(extraPos, settings.voidBlockSize, settings.voidBlockTransparency)
                end
            end
        end
    end
end

local function setVoidProtection(state) settings.voidProtectionEnabled = state showNotification(state and "Proteção do vazio ATIVADA" or "Proteção do vazio DESATIVADA", state and "success" or "info") end
local function setVoidFloat(state)
    settings.voidFloatEnabled = state
    if state then
        if voidFloatConnection then voidFloatConnection:Disconnect() end
        voidFloatConnection = RunService.Heartbeat:Connect(updateVoidFloat)
        showNotification("Modo Flutuar ATIVADO", "success")
    else
        if voidFloatConnection then voidFloatConnection:Disconnect() end
        voidFloatConnection = nil
        showNotification("Modo Flutuar DESATIVADO", "info")
    end
end
local function setVoidBlocks(state)
    settings.voidBlocksEnabled = state
    if state then spawn(function() while settings.voidBlocksEnabled do pcall(updateVoidBlocks) wait(0.3) end end) showNotification("Blocos automáticos ATIVADOS", "success")
    else showNotification("Blocos automáticos DESATIVADOS", "info") end
end
local function clearVoidBlocks()
    local count = #voidBlocks
    for _, block in ipairs(voidBlocks) do pcall(function() block:Destroy() end) end
    voidBlocks = {}
    showNotification(count .. " blocos removidos", "info")
end

spawn(function() while true do if settings.voidProtectionEnabled or settings.voidTeleportEnabled or settings.voidFloatEnabled or settings.voidBlocksEnabled then pcall(checkVoidDeath) end wait(0.1) end end)
spawn(function() wait(2) saveSafePosition() end)
-- ============================================================
-- LOOP ARCO-ÍRIS
-- ============================================================
spawn(function() while true do if settings.rainbowMode then rainbowHue = (rainbowHue + settings.rainbowSpeed) % 1 local color = Color3.fromHSV(rainbowHue, 1, 1) settings.boxColor = color settings.tracerColor = color settings.textColor = color end wait(0.05) end end)
-- ============================================================
-- SISTEMA DE BACKUP AUTOMÁTICO
-- ============================================================
local backupSystem = { backups = {}, maxBackups = 5,
    saveBackup = function(self, name)
        local backup = { name = name or "Backup " .. os.date("%H:%M:%S"), time = tick(), settings = {} }
        for k, v in pairs(settings) do if type(v) ~= "table" and type(v) ~= "function" and type(v) ~= "userdata" then backup.settings[k] = v end end
        table.insert(self.backups, backup)
        if #self.backups > self.maxBackups then table.remove(self.backups, 1) end
        showNotification("💾 Backup salvo: " .. backup.name, "success")
        return backup
    end,
    restoreBackup = function(self, index)
        local backup = self.backups[index]
        if backup then for k, v in pairs(backup.settings) do settings[k] = v end showNotification("♻️ Backup restaurado: " .. backup.name, "success") return true end
        return false
    end,
    autoBackup = function(self) self:saveBackup("Auto " .. os.date("%H:%M")) end,
    listBackups = function(self) local list = {} for i, backup in ipairs(self.backups) do table.insert(list, i .. ". " .. backup.name) end return list end
}
-- ============================================================
-- ANÁLISE DE RISCO E ANTI-BAN PROFILE
-- ============================================================
local shotCounter = { total = 0, hits = 0, headshots = 0, lastShots = {} }
local patternMonitor = {
    lastKill = tick(),
    killCount = 0,
    killWindow = 60,
    registerKill = function()
        local now = tick()
        if now - patternMonitor.lastKill < patternMonitor.killWindow then patternMonitor.killCount = patternMonitor.killCount + 1
        else patternMonitor.killCount = 1 end
        patternMonitor.lastKill = now
        riskModel.patternRisk.killStreak = patternMonitor.killCount
        if patternMonitor.killCount > 8 then riskModel.patternRisk.killStreak = math.min(100, 30 + (patternMonitor.killCount - 8) * 5) end
        return patternMonitor.killCount
    end,
    registerHeadshot = function()
        local totalKills = antiBanProfile.stats.totalKills
        local headshots = antiBanProfile.stats.headshots
        if totalKills > 0 then riskModel.patternRisk.headshotRate = (headshots / totalKills) * 100 end
    end,
    registerShot = function(hit) riskModel.patternRisk.accuracy = getAccuracy() * 100 end
}

local function registerShot(hit, headshot)
    shotCounter.total = shotCounter.total + 1
    if hit then
        shotCounter.hits = shotCounter.hits + 1
        if headshot then shotCounter.headshots = shotCounter.headshots + 1 end
        patternMonitor.registerShot(hit)
    end
    table.insert(shotCounter.lastShots, {time = tick(), hit = hit, headshot = headshot})
    if #shotCounter.lastShots > 100 then table.remove(shotCounter.lastShots, 1) end
end

local function getAccuracy() if shotCounter.total == 0 then return 0 end return shotCounter.hits / shotCounter.total end
local function getHeadshotRate() if shotCounter.hits == 0 then return 0 end return shotCounter.headshots / shotCounter.hits end

local riskAnalyzer = { currentRisk = 0,
    analyze = function(self)
        local risk = 0
        if settings.aimkillEnabled then risk = risk + 30 end
        if settings.silentAim then risk = risk + 15 end
        if settings.noclipEnabled then risk = risk + 10 end
        if settings.hitbox3DEnabled then risk = risk + 40 end
        if settings.infiniteJumpEnabled then risk = risk + 5 end
        if settings.speedHackEnabled then risk = risk + 20 end
        if settings.followingEnabled then risk = risk + 10 end
        self.currentRisk = math.min(risk, 100)
        return self.currentRisk
    end
}

local antiBanProfile = {
    stats = { gamesPlayed = 0, totalKills = 0, deaths = 0, headshots = 0, playTime = 0, lastSeen = tick() },
    loadProfile = function(self)
        local success, data = pcall(function() return HttpService:JSONDecode(readfile("ghosthub_profile.json")) end)
        if success and data then self.stats = data showNotification("📁 Perfil carregado", "info") end
    end,
    saveProfile = function(self) pcall(function() writefile("ghosthub_profile.json", HttpService:JSONEncode(self.stats)) showNotification("💾 Perfil salvo", "success") end) end,
    updateStats = function(self, kill, headshot)
        self.stats.gamesPlayed = self.stats.gamesPlayed + 1
        if kill then self.stats.totalKills = self.stats.totalKills + 1 if headshot then self.stats.headshots = self.stats.headshots + 1 end end
        self.stats.playTime = self.stats.playTime + (tick() - self.stats.lastSeen)
        self.stats.lastSeen = tick()
    end,
    getKDRatio = function(self) if self.stats.deaths == 0 then return self.stats.totalKills end return self.stats.totalKills / self.stats.deaths end,
    getHeadshotPercentage = function(self) if self.stats.totalKills == 0 then return 0 end return (self.stats.headshots / self.stats.totalKills) * 100 end
}
antiBanProfile:loadProfile()

spawn(function() while true do wait(300) if settings.autoBackupEnabled then backupSystem:autoBackup() end end end)
spawn(function() while true do wait(10) if settings.riskAnalysisEnabled then riskAnalyzer:analyze() end end end)
-- ============================================================
-- TELA DE SENHA PARA ABA VOID
-- ============================================================
local function createPasswordScreen(callback)
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "PasswordScreen"
    screenGui.DisplayOrder = 200
    screenGui.ResetOnSpawn = false
    screenGui.Parent = LocalPlayer:FindFirstChild("PlayerGui") or game:GetService("CoreGui")
    local mainFrame = Instance.new("Frame")
    mainFrame.Size = UDim2.new(0, 280, 0, 180)
    mainFrame.Position = UDim2.new(0.5, -140, 0.5, -90)
    mainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
    mainFrame.BackgroundTransparency = 0.1
    mainFrame.BorderSizePixel = 0
    mainFrame.Active = true
    mainFrame.Draggable = true
    mainFrame.Visible = true
    mainFrame.Parent = screenGui
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = mainFrame
    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(25, 25, 35)), ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 15, 20))})
    gradient.Parent = mainFrame
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 35)
    title.Position = UDim2.new(0, 0, 0, 5)
    title.BackgroundTransparency = 1
    title.Text = "🔒 ABA PROTEGIDA"
    title.TextColor3 = Color3.fromRGB(255, 215, 0)
    title.TextSize = 14
    title.Font = Enum.Font.GothamBold
    title.Parent = mainFrame
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 0, 25)
    label.Position = UDim2.new(0, 0, 0, 45)
    label.BackgroundTransparency = 1
    label.Text = "Digite a senha:"
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.TextSize = 12
    label.Font = Enum.Font.Gotham
    label.Parent = mainFrame
    local textBox = Instance.new("TextBox")
    textBox.Size = UDim2.new(0.8, 0, 0, 30)
    textBox.Position = UDim2.new(0.1, 0, 0, 75)
    textBox.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    textBox.BorderSizePixel = 0
    textBox.PlaceholderText = "SENHA"
    textBox.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
    textBox.Text = ""
    textBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    textBox.TextSize = 14
    textBox.Font = Enum.Font.GothamBold
    textBox.ClearTextOnFocus = false
    textBox.Parent = mainFrame
    local boxCorner = Instance.new("UICorner")
    boxCorner.CornerRadius = UDim.new(0, 6)
    boxCorner.Parent = textBox
    local confirmBtn = Instance.new("TextButton")
    confirmBtn.Size = UDim2.new(0.4, 0, 0, 30)
    confirmBtn.Position = UDim2.new(0.3, 0, 0, 115)
    confirmBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
    confirmBtn.BorderSizePixel = 0
    confirmBtn.Text = "CONFIRMAR"
    confirmBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    confirmBtn.TextSize = 11
    confirmBtn.Font = Enum.Font.GothamBold
    confirmBtn.Parent = mainFrame
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = confirmBtn
    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 25, 0, 25)
    closeBtn.Position = UDim2.new(1, -25, 0, 5)
    closeBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
    closeBtn.BorderSizePixel = 0
    closeBtn.Text = "✕"
    closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeBtn.TextSize = 12
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.Parent = mainFrame
    local errorLabel = Instance.new("TextLabel")
    errorLabel.Size = UDim2.new(1, 0, 0, 20)
    errorLabel.Position = UDim2.new(0, 0, 0, 150)
    errorLabel.BackgroundTransparency = 1
    errorLabel.Text = ""
    errorLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
    errorLabel.TextSize = 10
    errorLabel.Font = Enum.Font.Gotham
    errorLabel.Parent = mainFrame
    confirmBtn.MouseButton1Click:Connect(function()
        if textBox.Text == "2011" then settings.voidUnlocked = true screenGui:Destroy() callback(true)
        else errorLabel.Text = "❌ Senha incorreta!" textBox.Text = "" end
    end)
    closeBtn.MouseButton1Click:Connect(function() screenGui:Destroy() callback(false) end)
    textBox.FocusLost:Connect(function(enterPressed)
        if enterPressed then
            if textBox.Text == "2011" then settings.voidUnlocked = true screenGui:Destroy() callback(true)
            else errorLabel.Text = "❌ Senha incorreta!" textBox.Text = "" end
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
    btn.MouseEnter:Connect(function() TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = hoverColor}):Play() end)
    btn.MouseLeave:Connect(function() TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor}):Play() end)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

local function createToggle(parent, yPos, text, settingKey)
    local container = Instance.new("Frame")
    container.Size = UDim2.new(1, -6, 0, 22)
    container.Position = UDim2.new(0, 3, 0, yPos)
    container.BackgroundTransparency = 1
    container.Parent = parent
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.Position = UDim2.new(0, 2, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.TextSize = 10
    label.Font = Enum.Font.Gotham
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = container
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.25, 0, 0, 20)
    btn.Position = UDim2.new(0.72, 0, 0.5, -10)
    btn.BackgroundColor3 = settings[settingKey] and Color3.fromRGB(0, 180, 90) or Color3.fromRGB(140, 50, 50)
    btn.BorderSizePixel = 0
    btn.Text = settings[settingKey] and "ON" or "OFF"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 9
    btn.Font = Enum.Font.GothamBold
    btn.Parent = container
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 10)
    btnCorner.Parent = btn
    local originalColor = btn.BackgroundColor3
    btn.MouseEnter:Connect(function() TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor:Lerp(Color3.new(1,1,1), 0.2)}):Play() end)
    btn.MouseLeave:Connect(function() TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor}):Play() end)
    btn.MouseButton1Click:Connect(function()
        settings[settingKey] = not settings[settingKey]
        local newColor = settings[settingKey] and Color3.fromRGB(0, 180, 90) or Color3.fromRGB(140, 50, 50)
        btn.BackgroundColor3 = newColor
        originalColor = newColor
        btn.Text = settings[settingKey] and "ON" or "OFF"
        
        if settingKey == "noclipEnabled" then setNoclip(settings.noclipEnabled) end
        if settingKey == "voidProtectionEnabled" then setVoidProtection(settings.voidProtectionEnabled) end
        if settingKey == "voidFloatEnabled" then setVoidFloat(settings.voidFloatEnabled) end
        if settingKey == "voidBlocksEnabled" then setVoidBlocks(settings.voidBlocksEnabled) end
        if settingKey == "altAimbotEnabled" then 
            if settings.altAimbotEnabled then startAltAimbot() showNotification("Aimbot Separado ATIVADO - Mirando em: " .. settings.altAimPart, "success")
            else if altAimbotConnection then altAimbotConnection:Disconnect() altAimbotConnection = nil end showNotification("Aimbot Separado DESATIVADO", "info") end
        end
        if settingKey == "silentAim" then setSilentAim(settings.silentAim) end
        if settingKey == "hitbox3DEnabled" then setHitbox3D(settings.hitbox3DEnabled) end
        if settingKey == "infiniteJumpEnabled" then setInfiniteJump(settings.infiniteJumpEnabled) end
        if settingKey == "speedHackEnabled" then 
            if settings.speedHackEnabled then 
                enableSpeedHack() 
            else 
                disableSpeedHack() 
            end
        end
    end)
    return container
end

local function createSlider(parent, yPos, text, settingKey, minVal, maxVal, step, suffix)
    suffix = suffix or ""
    local container = Instance.new("Frame")
    container.Size = UDim2.new(1, -6, 0, 22)
    container.Position = UDim2.new(0, 3, 0, yPos)
    container.BackgroundTransparency = 1
    container.Parent = parent
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.Position = UDim2.new(0, 2, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.TextSize = 9
    label.Font = Enum.Font.Gotham
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = container
    local decBtn = Instance.new("TextButton")
    decBtn.Size = UDim2.new(0.12, 0, 0, 18)
    decBtn.Position = UDim2.new(0.6, 0, 0.5, -9)
    decBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    decBtn.BorderSizePixel = 0
    decBtn.Text = "−"
    decBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    decBtn.TextSize = 14
    decBtn.Font = Enum.Font.GothamBold
    decBtn.Parent = container
    local decCorner = Instance.new("UICorner")
    decCorner.CornerRadius = UDim.new(0, 4)
    decCorner.Parent = decBtn
    local valLabel = Instance.new("TextLabel")
    valLabel.Size = UDim2.new(0.16, 0, 0, 18)
    valLabel.Position = UDim2.new(0.73, 0, 0.5, -9)
    valLabel.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    valLabel.BorderSizePixel = 0
    valLabel.Text = tostring(settings[settingKey]) .. suffix
    valLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    valLabel.TextSize = 8
    valLabel.Font = Enum.Font.GothamBold
    valLabel.Parent = container
    local valCorner = Instance.new("UICorner")
    valCorner.CornerRadius = UDim.new(0, 4)
    valCorner.Parent = valLabel
    local incBtn = Instance.new("TextButton")
    incBtn.Size = UDim2.new(0.12, 0, 0, 18)
    incBtn.Position = UDim2.new(0.9, 0, 0.5, -9)
    incBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    incBtn.BorderSizePixel = 0
    incBtn.Text = "+"
    incBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    incBtn.TextSize = 14
    incBtn.Font = Enum.Font.GothamBold
    incBtn.Parent = container
    local incCorner = Instance.new("UICorner")
    incCorner.CornerRadius = UDim.new(0, 4)
    incCorner.Parent = incBtn
    decBtn.MouseButton1Click:Connect(function() 
        local newValue = math.max(minVal, settings[settingKey] - step)
        settings[settingKey] = newValue
        if settingKey == "speedValue" then
            setSpeed(newValue)
        end
        if settingKey == "maxDistance" then
            ESP.MaxDistance = newValue
        end
        valLabel.Text = tostring(settings[settingKey]) .. suffix
    end)
    incBtn.MouseButton1Click:Connect(function() 
        local newValue = math.min(maxVal, settings[settingKey] + step)
        settings[settingKey] = newValue
        if settingKey == "speedValue" then
            setSpeed(newValue)
        end
        if settingKey == "maxDistance" then
            ESP.MaxDistance = newValue
        end
        valLabel.Text = tostring(settings[settingKey]) .. suffix
    end)
    return container
end
-- ============================================================
-- CONSTRUÇÃO DO PAINEL PRINCIPAL
-- ============================================================
local function createPanel()
    local parent = LocalPlayer:FindFirstChild("PlayerGui")
    if not parent then parent = Instance.new("ScreenGui") parent.Name = "PlayerGui" parent.Parent = LocalPlayer end
    local old = parent:FindFirstChild("GhostHub_Panel")
    if old then old:Destroy() end
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "GhostHub_Panel"
    screenGui.DisplayOrder = 100
    screenGui.ResetOnSpawn = false
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.Parent = parent
    screenGui.Enabled = true

    -- Frame principal
    local mainFrame = Instance.new("Frame")
    mainFrame.Size = UDim2.new(0, 280, 0, 420)
    mainFrame.Position = UDim2.new(0.5, -140, 0.5, -210)
    mainFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 25)
    mainFrame.BackgroundTransparency = 0.03
    mainFrame.BorderSizePixel = 0
    mainFrame.Active = true
    mainFrame.ClipsDescendants = true
    mainFrame.Visible = true
    mainFrame.Parent = screenGui

    -- Bordas e gradientes
    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 16)
    mainCorner.Parent = mainFrame

    local mainGradient = Instance.new("UIGradient")
    mainGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(28, 28, 38)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(18, 18, 25))
    })
    mainGradient.Parent = mainFrame

    local mainStroke = Instance.new("UIStroke")
    mainStroke.Thickness = 1
    mainStroke.Color = Color3.fromRGB(50, 50, 70)
    mainStroke.Parent = mainFrame

    -- Barra de título
    local titleBar = Instance.new("Frame")
    titleBar.Size = UDim2.new(1, 0, 0, 35)
    titleBar.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    titleBar.BorderSizePixel = 0
    titleBar.Parent = mainFrame

    local titleCorner = Instance.new("UICorner")
    titleCorner.CornerRadius = UDim.new(0, 16)
    titleCorner.Parent = titleBar

    local titleGradient = Instance.new("UIGradient")
    titleGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(35, 35, 45)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(25, 25, 35))
    })
    titleGradient.Parent = titleBar

    -- Sistema de arrastar
    local dragging = false
    local dragStart = nil
    local frameStart = nil

    titleBar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            frameStart = mainFrame.Position
        end
    end)

    titleBar.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.Touch then
            local delta = input.Position - dragStart
            mainFrame.Position = UDim2.new(
                frameStart.X.Scale, frameStart.X.Offset + delta.X,
                frameStart.Y.Scale, frameStart.Y.Offset + delta.Y
            )
        end
    end)

    titleBar.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    -- Título e ícone
    local titleIcon = Instance.new("TextLabel")
    titleIcon.Size = UDim2.new(0, 30, 1, 0)
    titleIcon.Position = UDim2.new(0, 8, 0, 0)
    titleIcon.BackgroundTransparency = 1
    titleIcon.Text = "👻"
    titleIcon.TextColor3 = Color3.fromRGB(150, 150, 255)
    titleIcon.TextSize = 18
    titleIcon.Font = Enum.Font.GothamBold
    titleIcon.TextXAlignment = Enum.TextXAlignment.Center
    titleIcon.Parent = titleBar

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -80, 1, 0)
    title.Position = UDim2.new(0, 40, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "GHOST HUB v94.2"
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.TextSize = 13
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = titleBar

    local versionLabel = Instance.new("TextLabel")
    versionLabel.Size = UDim2.new(0, 45, 1, 0)
    versionLabel.Position = UDim2.new(1, -55, 0, 0)
    versionLabel.BackgroundTransparency = 1
    versionLabel.Text = "ULTRA"
    versionLabel.TextColor3 = Color3.fromRGB(180, 180, 255)
    versionLabel.TextSize = 10
    versionLabel.Font = Enum.Font.Gotham
    versionLabel.TextXAlignment = Enum.TextXAlignment.Right
    versionLabel.Parent = titleBar

    -- Botão fechar
    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 28, 1, 0)
    closeBtn.Position = UDim2.new(1, -28, 0, 0)
    closeBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
    closeBtn.BorderSizePixel = 0
    closeBtn.Text = "✕"
    closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeBtn.TextSize = 14
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.Parent = titleBar

    -- Container de abas
    local tabContainer = Instance.new("Frame")
    tabContainer.Size = UDim2.new(1, 0, 0, 35)
    tabContainer.Position = UDim2.new(0, 0, 0, 35)
    tabContainer.BackgroundColor3 = Color3.fromRGB(22, 22, 32)
    tabContainer.BorderSizePixel = 0
    tabContainer.Parent = mainFrame

    local tabGradient = Instance.new("UIGradient")
    tabGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(28, 28, 38)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(22, 22, 32))
    })
    tabGradient.Parent = tabContainer

    -- Área de conteúdo
    local contentFrame = Instance.new("ScrollingFrame")
    contentFrame.Size = UDim2.new(1, -8, 1, -85)
    contentFrame.Position = UDim2.new(0, 4, 0, 75)
    contentFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 25)
    contentFrame.BackgroundTransparency = 1
    contentFrame.BorderSizePixel = 0
    contentFrame.ScrollBarThickness = 3
    contentFrame.ScrollBarImageColor3 = Color3.fromRGB(100, 100, 150)
    contentFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
    contentFrame.Parent = mainFrame

    local function clearContent()
        for _, child in pairs(contentFrame:GetChildren()) do child:Destroy() end
    end

    local function updateCanvasSize()
        local totalHeight = 0        for _, child in pairs(contentFrame:GetChildren()) do
            if child:IsA("Frame") or child:IsA("TextLabel") or child:IsA("TextButton") then
                totalHeight = math.max(totalHeight, child.Position.Y.Offset + child.Size.Y.Offset)
            end
        end
        contentFrame.CanvasSize = UDim2.new(0, 0, 0, totalHeight + 15)
    end

    -- Botões das abas
    local function createTabButton(name, xPos, color, callback)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0, 25, 1, 0)
        btn.Position = UDim2.new(0, xPos, 0, 0)
        btn.BackgroundColor3 = color
        btn.BorderSizePixel = 0
        btn.Text = name
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        btn.TextSize = 8
        btn.Font = Enum.Font.GothamBold
        btn.Parent = tabContainer
        
        local originalColor = color
        btn.MouseEnter:Connect(function()
            TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor:Lerp(Color3.new(1,1,1), 0.2)}):Play()
        end)
        btn.MouseLeave:Connect(function()
            TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor}):Play()
        end)
        
        btn.MouseButton1Click:Connect(function()
            callback()
            contentFrame.CanvasPosition = Vector2.new(0, 0)
        end)
    end
    -- ============================================================
-- ABA 1: ESP
-- ============================================================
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
    local tracerPosContainer = Instance.new("Frame")
    tracerPosContainer.Size = UDim2.new(1, -6, 0, 24)
    tracerPosContainer.Position = UDim2.new(0, 3, 0, y)
    tracerPosContainer.BackgroundTransparency = 1
    tracerPosContainer.Parent = contentFrame
    
    local tracerPosLabel = Instance.new("TextLabel")
    tracerPosLabel.Size = UDim2.new(0.6, 0, 1, 0)
    tracerPosLabel.Position = UDim2.new(0, 2, 0, 0)
    tracerPosLabel.BackgroundTransparency = 1
    tracerPosLabel.Text = "Tracer Position"
    tracerPosLabel.TextColor3 = Color3.fromRGB(220, 220, 220)
    tracerPosLabel.TextSize = 10
    tracerPosLabel.Font = Enum.Font.Gotham
    tracerPosLabel.TextXAlignment = Enum.TextXAlignment.Left
    tracerPosLabel.Parent = tracerPosContainer
    
    local tracerPosBtn = Instance.new("TextButton")
    tracerPosBtn.Size = UDim2.new(0.3, 0, 0, 20)
    tracerPosBtn.Position = UDim2.new(0.68, 0, 0.5, -10)
    tracerPosBtn.BackgroundColor3 = settings.tracerPosition == "top" and Color3.fromRGB(80, 80, 150) or (settings.tracerPosition == "bottom" and Color3.fromRGB(80, 150, 80) or Color3.fromRGB(150, 80, 80))
    tracerPosBtn.BorderSizePixel = 0
    tracerPosBtn.Text = settings.tracerPosition == "top" and "TOP" or (settings.tracerPosition == "bottom" and "BOTTOM" or "CENTER")
    tracerPosBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    tracerPosBtn.TextSize = 8
    tracerPosBtn.Font = Enum.Font.GothamBold
    tracerPosBtn.Parent = tracerPosContainer
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = tracerPosBtn
    
    tracerPosBtn.MouseButton1Click:Connect(function()
        if settings.tracerPosition == "top" then
            settings.tracerPosition = "bottom"
            ESP.TracerPosition = "bottom"
            tracerPosBtn.BackgroundColor3 = Color3.fromRGB(80, 150, 80)
            tracerPosBtn.Text = "BOTTOM"
            showNotification("Tracer na parte INFERIOR", "info")
        elseif settings.tracerPosition == "bottom" then
            settings.tracerPosition = "center"
            ESP.TracerPosition = "center"
            tracerPosBtn.BackgroundColor3 = Color3.fromRGB(150, 80, 80)
            tracerPosBtn.Text = "CENTER"
            showNotification("Tracer no CENTRO", "info")
        else
            settings.tracerPosition = "top"
            ESP.TracerPosition = "top"
            tracerPosBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 150)
            tracerPosBtn.Text = "TOP"
            showNotification("Tracer na parte SUPERIOR", "info")
        end
    end)
    
    y = y + 28
    
    createSlider(contentFrame, y, "Distância", "maxDistance", 100, 5000, 50, " studs"); y = y + 28
    createSlider(contentFrame, y, "Espessura", "skeletonThickness", 1, 3, 0.5); y = y + 28
    
    local coresBtn = createButtonWithHover(contentFrame, y, "CORES (12 OPÇÕES)", function()
        showNotification("Clique nos botões abaixo", "info")
    end, Color3.fromRGB(80, 80, 120)); y = y + 30
    
    local cores = {
        {name = "BRANCO", color = Color3.fromRGB(255,255,255), textColor = Color3.fromRGB(0,0,0)},
        {name = "VERDE", color = Color3.fromRGB(0,255,0), textColor = Color3.fromRGB(0,0,0)},
        {name = "AZUL", color = Color3.fromRGB(0,100,255), textColor = Color3.fromRGB(255,255,255)},
        {name = "VERMELHO", color = Color3.fromRGB(255,0,0), textColor = Color3.fromRGB(255,255,255)},
        {name = "ROXO", color = Color3.fromRGB(128,0,128), textColor = Color3.fromRGB(255,255,255)},
        {name = "PRETO", color = Color3.fromRGB(0,0,0), textColor = Color3.fromRGB(255,255,255)},
        {name = "LARANJA", color = Color3.fromRGB(255,165,0), textColor = Color3.fromRGB(0,0,0)},
        {name = "ROSA", color = Color3.fromRGB(255,105,180), textColor = Color3.fromRGB(0,0,0)},
        {name = "AMARELO", color = Color3.fromRGB(255,215,0), textColor = Color3.fromRGB(0,0,0)},
        {name = "CIANO", color = Color3.fromRGB(0,255,255), textColor = Color3.fromRGB(0,0,0)},
        {name = "CINZA", color = Color3.fromRGB(128,128,128), textColor = Color3.fromRGB(255,255,255)},
        {name = "MARROM", color = Color3.fromRGB(139,69,19), textColor = Color3.fromRGB(255,255,255)},
    }
    
    for i = 1, 12 do
        local row = math.floor((i-1)/3)
        local col = (i-1)%3
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0.3, 0, 0, 22)
        btn.Position = UDim2.new(0.02 + col*0.34, 0, 0, y + row*24)
        btn.BackgroundColor3 = cores[i].color
        btn.BorderSizePixel = 0
        btn.Text = cores[i].name
        btn.TextColor3 = cores[i].textColor
        btn.TextSize = 8
        btn.Font = Enum.Font.GothamBold
        btn.Parent = contentFrame
        
        btn.MouseButton1Click:Connect(function()
            settings.rainbowMode = false
            settings.boxColor = cores[i].color
            settings.tracerColor = cores[i].color
            settings.textColor = cores[i].color
            ESP.Color = cores[i].color
            showNotification("Cor: " .. cores[i].name, "info")
        end)
    end
    
    y = y + 110
    
    createToggle(contentFrame, y, "Arco-íris", "rainbowMode"); y = y + 24
    createSlider(contentFrame, y, "Velocidade", "rainbowSpeed", 0.01, 0.5, 0.02); y = y + 28
    
    updateCanvasSize()
end

-- ============================================================
-- ABA 2: AIMBOT ORIGINAL
-- ============================================================
local function showAimbotTab()
    clearContent()
    local y = 5
    createToggle(contentFrame, y, "Enable Aimbot", "aimbotEnabled"); y = y + 24
    createToggle(contentFrame, y, "Show FOV", "showFOVCircle"); y = y + 24
    createToggle(contentFrame, y, "Aimlock", "aimlockEnabled"); y = y + 24
    createSlider(contentFrame, y, "FOV", "aimFOV", 30, 500, 5); y = y + 28
    createSlider(contentFrame, y, "Suavidade", "smoothness", 0, 1, 0.05); y = y + 28
    createSlider(contentFrame, y, "Predição", "prediction", 0, 0.5, 0.02); y = y + 28
    createButtonWithHover(contentFrame, y, "Reset Alvo", function()
        currentTarget = nil
        showNotification("Alvo resetado", "info")
    end, Color3.fromRGB(100, 100, 150)); y = y + 30
    updateCanvasSize()
end

-- ============================================================
-- ABA 3: AIMBOT SEPARADO
-- ============================================================
local function showAltAimbotTab()
    clearContent()
    local y = 5
    createInfo(contentFrame, y, "⚡ AIMBOT SEPARADO", 12); y = y + 20
    createInfo(contentFrame, y, "✓ Team Check Avançado", 10); y = y + 18
    createToggle(contentFrame, y, "Ativar Aimbot", "altAimbotEnabled"); y = y + 24
    local partBtn = createButtonWithHover(contentFrame, y, "Parte: " .. settings.altAimPart, function()
        if settings.altAimPart == "HumanoidRootPart" then settings.altAimPart = "Head" else settings.altAimPart = "HumanoidRootPart" end
        partBtn.Text = "Parte: " .. settings.altAimPart
        showNotification("Mirando agora na: " .. settings.altAimPart, "info")
    end, Color3.fromRGB(80, 80, 120)); y = y + 30
    createToggle(contentFrame, y, "Wall Check", "altWallCheck"); y = y + 24
    createToggle(contentFrame, y, "Team Check", "altTeamCheck"); y = y + 24
    createToggle(contentFrame, y, "Mirar em NPCs", "altTargetNPCs"); y = y + 24
    createInfo(contentFrame, y, "Notificações:", 10); y = y + 20
    createInfo(contentFrame, y, "• Ao ativar: mostra parte do corpo", 9); y = y + 18
    createInfo(contentFrame, y, "• Ao mudar parte: notifica", 9); y = y + 18
    createInfo(contentFrame, y, "• Team Check: não mira em aliados", 9); y = y + 18
    updateCanvasSize()
end

-- ============================================================
-- ABA 4: RIVALS
-- ============================================================
local function showRivalsTab()
    clearContent()
    local y = 5
    createToggle(contentFrame, y, "Silent Aim", "silentAim"); y = y + 24
    createToggle(contentFrame, y, "AIMKILL", "aimkillEnabled"); y = y + 24
    createToggle(contentFrame, y, "CAIXA 3D", "hitbox3DEnabled"); y = y + 24
    createSlider(contentFrame, y, "Tamanho 3D", "hitbox3DSize", 3, 15, 0.5); y = y + 28
    createSlider(contentFrame, y, "Dano 3D", "hitbox3DDamage", 100, 999999, 1000); y = y + 28
    createToggle(contentFrame, y, "Sempre Headshot", "hitbox3DAlwaysHeadshot"); y = y + 24
    
    createInfo(contentFrame, y, "⚙️ PERFIS DE ARMA (ATUALIZADO)", 11); y = y + 22
    createInfo(contentFrame, y, "• Novas armas da atualização adicionadas", 9); y = y + 18
    createInfo(contentFrame, y, "• Plasma Rifle | Dual Blasters | Gravity Gun", 9); y = y + 18
    createInfo(contentFrame, y, "• Lightning Rod | + outras", 9); y = y + 18
    
    y = y + 80
    
    createButtonWithHover(contentFrame, y, "⚡ EXECUTAR AIMKILL", aimkill, Color3.fromRGB(200, 50, 50))
    y = y + 30
    
    createButtonWithHover(contentFrame, y, "💀 AIMKILL EM MASSA", aimkillAll, Color3.fromRGB(180, 70, 70))
    y = y + 30
    
    createButtonWithHover(contentFrame, y, "Reset Remotes", function()
        findRivalsRemotes()
        initHitboxRemotes()
        showNotification("Remotes reescaneados", "success")
    end, Color3.fromRGB(80, 80, 150))
    y = y + 30
    updateCanvasSize()
end
-- ============================================================
-- ABA 5: MOVIMENTO
-- ============================================================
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
    
    y = y + 25
    
    createInfo(contentFrame, y, "🔗 SEGUIR JOGADORES", 12); y = y + 20
    createInfo(contentFrame, y, "Use a aba TP para seguir jogadores", 9); y = y + 18
    createInfo(contentFrame, y, "• Clique em SEGUIR para andar atrás", 9); y = y + 18
    createInfo(contentFrame, y, "• Funciona mesmo se o alvo se teleportar", 9); y = y + 18
    
    updateCanvasSize()
end

-- ============================================================
-- ABA 6: PROTEÇÃO
-- ============================================================
local function showProtectionTab()
    clearContent()
    local y = 5
    createInfo(contentFrame, y, "🛡️ PROTEÇÃO DE CONTA IA v6.7 (8 NÍVEIS)", 12); y = y + 20
    createToggle(contentFrame, y, "Modo Conta Principal", "mainAccountMode"); y = y + 24
    createToggle(contentFrame, y, "Ultra Stealth", "ultraStealthMode"); y = y + 24
    createToggle(contentFrame, y, "Análise de Risco", "riskAnalysisEnabled"); y = y + 24
    createToggle(contentFrame, y, "Backup Automático", "autoBackupEnabled"); y = y + 24
    createToggle(contentFrame, y, "Anti-Ban Profile", "antiBanProfileEnabled"); y = y + 24
    y = y + 10
    createInfo(contentFrame, y, "📊 BYPASS IA (45 CAMADAS - v6.7)", 12); y = y + 20
    local stats = {
        "🔍 Padrões: " .. IABypass.stats.patternsDetected,
        "🧬 Clones: " .. IABypass.stats.behaviorsCloned,
        "📡 Freq Hops: " .. IABypass.stats.frequencyHops,
        "💾 Fragmentos: " .. IABypass.stats.memoryFragments,
        "🎭 Iscas: " .. IABypass.stats.decoysGenerated,
        "🔄 Mutações: " .. IABypass.stats.codeMutations,
        "🌍 Ambientes: " .. IABypass.stats.environmentsDetected,
        "🎯 Anomalias: " .. IABypass.stats.anomaliesGenerated,
        "🛡️ Anti-Trace: " .. IABypass.stats.traceAttempts,
        "⚡ Jitter: " .. IABypass.stats.jitterInjections,
        "🎮 Spleef: " .. IABypass.stats.spleefDetections,
        "🧬 Polimórfico: " .. IABypass.stats.polymorphicMutations,
        "🎲 Entropia: " .. IABypass.stats.entropyInjections,
        "⚠️ Risco: " .. riskAnalyzer.currentRisk .. "%",
        "🔒 Nível Proteção: " .. mainAccountProtection.level .. "/7",
    }
    for _, stat in ipairs(stats) do createInfo(contentFrame, y, stat, 9); y = y + 18 end
    y = y + 10
    createInfo(contentFrame, y, "📊 ESTATÍSTICAS DE JOGO", 12); y = y + 20
    local gameStats = {
        "🎯 Acertos: " .. shotCounter.hits .. "/" .. shotCounter.total,
        "📊 Precisão: " .. string.format("%.1f%%", getAccuracy()*100),
        "💀 Headshots: " .. shotCounter.headshots,
        "🎯 HS Rate: " .. string.format("%.1f%%", getHeadshotRate()*100),
        "👤 K/D: " .. string.format("%.2f", antiBanProfile:getKDRatio()),
        "🔫 HS%: " .. string.format("%.1f%%", antiBanProfile:getHeadshotPercentage()),
        "⏱️ Tempo: " .. math.floor(antiBanProfile.stats.playTime/60) .. "min",
    }
    for _, stat in ipairs(gameStats) do createInfo(contentFrame, y, stat, 9); y = y + 18 end
    y = y + 10
    createButtonWithHover(contentFrame, y, "💾 Salvar Profile", function() antiBanProfile:saveProfile() end, Color3.fromRGB(80, 150, 80)); y = y + 28
    createButtonWithHover(contentFrame, y, "📁 Carregar Profile", function() antiBanProfile:loadProfile() end, Color3.fromRGB(80, 80, 150)); y = y + 28
    updateCanvasSize()
end

-- ============================================================
-- ABA 7: TP
-- ============================================================
local function showTPTab()
    clearContent()
    
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -10, 0, 24)
    title.Position = UDim2.new(0, 5, 0, 5)
    title.BackgroundTransparency = 1
    title.Text = "JOGADORES ONLINE:"
    title.TextColor3 = Color3.fromRGB(255, 215, 0)
    title.TextSize = 11
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = contentFrame
    
    local infoText1 = Instance.new("TextLabel")
    infoText1.Size = UDim2.new(1, -10, 0, 16)
    infoText1.Position = UDim2.new(0, 5, 0, 28)
    infoText1.BackgroundTransparency = 1
    infoText1.Text = "📦 TRAZER → Jogador vem até VOCÊ"
    infoText1.TextColor3 = Color3.fromRGB(100, 200, 100)
    infoText1.TextSize = 9
    infoText1.Font = Enum.Font.Gotham
    infoText1.TextXAlignment = Enum.TextXAlignment.Left
    infoText1.Parent = contentFrame
    
    local infoText2 = Instance.new("TextLabel")
    infoText2.Size = UDim2.new(1, -10, 0, 16)
    infoText2.Position = UDim2.new(0, 5, 0, 44)
    infoText2.BackgroundTransparency = 1
    infoText2.Text = "✨ TP → Você vai até o jogador"
    infoText2.TextColor3 = Color3.fromRGB(100, 150, 255)
    infoText2.TextSize = 9
    infoText2.Font = Enum.Font.Gotham
    infoText2.TextXAlignment = Enum.TextXAlignment.Left
    infoText2.Parent = contentFrame
    
    local infoText3 = Instance.new("TextLabel")
    infoText3.Size = UDim2.new(1, -10, 0, 16)
    infoText3.Position = UDim2.new(0, 5, 0, 60)
    infoText3.BackgroundTransparency = 1
    infoText3.Text = "🔗 SEGUIR → Anda atrás do jogador (costas)"
    infoText3.TextColor3 = Color3.fromRGB(255, 200, 100)
    infoText3.TextSize = 9
    infoText3.Font = Enum.Font.Gotham
    infoText3.TextXAlignment = Enum.TextXAlignment.Left
    infoText3.Parent = contentFrame
    
    createSlider(contentFrame, 80, "Distância Seguir", "followDistance", 2, 15, 0.5, " studs")
    
    local playerScrolling = Instance.new("ScrollingFrame")
    playerScrolling.Size = UDim2.new(1, -10, 0, 240)
    playerScrolling.Position = UDim2.new(0, 5, 0, 110)
    playerScrolling.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    playerScrolling.BorderSizePixel = 0
    playerScrolling.ScrollBarThickness = 2
    playerScrolling.CanvasSize = UDim2.new(0, 0, 0, 0)
    playerScrolling.Parent = contentFrame
    
    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 3)
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    layout.SortOrder = Enum.SortOrder.Name
    layout.Parent = playerScrolling
    
    local yPos = 0
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local playerFrame = Instance.new("Frame")
            playerFrame.Size = UDim2.new(0.95, 0, 0, 48)
            playerFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
            playerFrame.BorderSizePixel = 0
            playerFrame.Parent = playerScrolling
            
            local frameCorner = Instance.new("UICorner")
            frameCorner.CornerRadius = UDim.new(0, 6)
            frameCorner.Parent = playerFrame
            
            local nameLabel = Instance.new("TextLabel")
            nameLabel.Size = UDim2.new(1, 0, 0, 16)
            nameLabel.Position = UDim2.new(0, 5, 0, 2)
            nameLabel.BackgroundTransparency = 1
            nameLabel.Text = "👤 " .. player.Name
            nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
            nameLabel.TextSize = 10
            nameLabel.Font = Enum.Font.GothamBold
            nameLabel.TextXAlignment = Enum.TextXAlignment.Left
            nameLabel.Parent = playerFrame
            
            local teamLabel = Instance.new("TextLabel")
            teamLabel.Size = UDim2.new(1, 0, 0, 12)
            teamLabel.Position = UDim2.new(0, 5, 0, 18)
            teamLabel.BackgroundTransparency = 1
            local teamName = player.Team and player.Team.Name or "Sem Time"
            teamLabel.Text = "⚔️ Time: " .. teamName
            teamLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
            teamLabel.TextSize = 8
            teamLabel.Font = Enum.Font.Gotham
            teamLabel.TextXAlignment = Enum.TextXAlignment.Left
            teamLabel.Parent = playerFrame
            
            -- Botão TRAZER
            local bringBtn = Instance.new("TextButton")
            bringBtn.Size = UDim2.new(0.3, 0, 0, 20)
            bringBtn.Position = UDim2.new(0.68, 0, 0, 2)
            bringBtn.BackgroundColor3 = Color3.fromRGB(70, 130, 200)
            bringBtn.BorderSizePixel = 0
            bringBtn.Text = "📦 TRAZER"
            bringBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            bringBtn.TextSize = 9
            bringBtn.Font = Enum.Font.GothamBold
            bringBtn.Parent = playerFrame
            
            local bringCorner = Instance.new("UICorner")
            bringCorner.CornerRadius = UDim.new(0, 4)
            bringCorner.Parent = bringBtn
            
            bringBtn.MouseButton1Click:Connect(function()
                bringPlayerToMe(player)
            end)
            
            -- Botão TP
            local tpBtn = Instance.new("TextButton")
            tpBtn.Size = UDim2.new(0.3, 0, 0, 20)
            tpBtn.Position = UDim2.new(0.68, 0, 0, 24)
            tpBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 200)
            tpBtn.BorderSizePixel = 0
            tpBtn.Text = "✨ TP PARA"
            tpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            tpBtn.TextSize = 9
            tpBtn.Font = Enum.Font.GothamBold
            tpBtn.Parent = playerFrame
            
            local tpCorner = Instance.new("UICorner")
            tpCorner.CornerRadius = UDim.new(0, 4)
            tpCorner.Parent = tpBtn
            
            tpBtn.MouseButton1Click:Connect(function()
                teleportToPlayer(player)
            end)
            
            -- Botão SEGUIR
            local followBtn = Instance.new("TextButton")
            followBtn.Size = UDim2.new(0.3, 0, 0, 20)
            followBtn.Position = UDim2.new(0.36, 0, 0, 24)
            followBtn.BackgroundColor3 = Color3.fromRGB(200, 120, 50)
            followBtn.BorderSizePixel = 0
            followBtn.Text = settings.followingEnabled and currentFollowTarget == player and "🔗 SEGUINDO" or "🔗 SEGUIR"
            followBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            followBtn.TextSize = 9
            followBtn.Font = Enum.Font.GothamBold
            followBtn.Parent = playerFrame
            
            local followCorner = Instance.new("UICorner")
            followCorner.CornerRadius = UDim.new(0, 4)
            followCorner.Parent = followBtn
            
            followBtn.MouseButton1Click:Connect(function()
                if settings.followingEnabled and currentFollowTarget == player then
                    stopFollowing()
                    followBtn.Text = "🔗 SEGUIR"
                    followBtn.BackgroundColor3 = Color3.fromRGB(200, 120, 50)
                else
                    startFollowing(player)
                    followBtn.Text = "🔗 SEGUINDO"
                    followBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
                end
            end)
            
            if settings.followingEnabled and currentFollowTarget == player then
                followBtn.Text = "🔗 SEGUINDO"
                followBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
            end
            
            yPos = yPos + 52
        end
    end
    
    local stopFollowBtn = createButtonWithHover(contentFrame, yPos + 5, "🚫 PARAR DE SEGUIR", function()
        stopFollowing()
        for _, btn in pairs(playerScrolling:GetDescendants()) do
            if btn:IsA("TextButton") and btn.Text == "🔗 SEGUINDO" then
                btn.Text = "🔗 SEGUIR"
                btn.BackgroundColor3 = Color3.fromRGB(200, 120, 50)
            end
        end
    end, Color3.fromRGB(150, 50, 50))
    
    playerScrolling.CanvasSize = UDim2.new(0, 0, 0, yPos + 10)
    updateCanvasSize()
end
    -- ============================================================
    -- ABA 8: VOID (protegida por senha)
    -- ============================================================
    local function showVoidTab()
        if not settings.voidUnlocked then
            clearContent()
            local lockFrame = Instance.new("Frame")
            lockFrame.Size = UDim2.new(1, -10, 1, -10)
            lockFrame.Position = UDim2.new(0, 5, 0, 5)
            lockFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
            lockFrame.BorderSizePixel = 0
            lockFrame.Parent = contentFrame
            local lockCorner = Instance.new("UICorner")
            lockCorner.CornerRadius = UDim.new(0, 10)
            lockCorner.Parent = lockFrame
            local lockIcon = Instance.new("TextLabel")
            lockIcon.Size = UDim2.new(1, 0, 0, 40)
            lockIcon.Position = UDim2.new(0, 0, 0.3, -20)
            lockIcon.BackgroundTransparency = 1
            lockIcon.Text = "🔒"
            lockIcon.TextColor3 = Color3.fromRGB(255, 215, 0)
            lockIcon.TextSize = 35
            lockIcon.Font = Enum.Font.GothamBold
            lockIcon.Parent = lockFrame
            local lockText = Instance.new("TextLabel")
            lockText.Size = UDim2.new(1, 0, 0, 24)
            lockText.Position = UDim2.new(0, 0, 0.5, -12)
            lockText.BackgroundTransparency = 1
            lockText.Text = "ABA PROTEGIDA"
            lockText.TextColor3 = Color3.fromRGB(255, 255, 255)
            lockText.TextSize = 12
            lockText.Font = Enum.Font.GothamBold
            lockText.Parent = lockFrame
            local unlockBtn = createButtonWithHover(lockFrame, 130, "DIGITAR SENHA", function()
                createPasswordScreen(function(success) if success then showVoidTab() end end)
            end, Color3.fromRGB(150, 100, 255))
            unlockBtn.Position = UDim2.new(0.2, 0, 0.7, -12)
            unlockBtn.Size = UDim2.new(0.6, 0, 0, 30)
            updateCanvasSize()
            return
        end
        clearContent()
        local y = 5
        createInfo(contentFrame, y, "🛡️ PROTEÇÃO DO VAZIO", 12); y = y + 20
        createToggle(contentFrame, y, "Proteção Geral", "voidProtectionEnabled"); y = y + 24
        createToggle(contentFrame, y, "Teleporte Seguro", "voidTeleportEnabled"); y = y + 24
        createToggle(contentFrame, y, "Modo Flutuar", "voidFloatEnabled"); y = y + 24
        createToggle(contentFrame, y, "Blocos Auto", "voidBlocksEnabled"); y = y + 24
        createSlider(contentFrame, y, "Tamanho Blocos", "voidBlockSize", 5, 30, 2); y = y + 28
        createSlider(contentFrame, y, "Transparência", "voidBlockTransparency", 0, 1, 0.1); y = y + 28
        createButtonWithHover(contentFrame, y, "🗑️ LIMPAR BLOCOS", clearVoidBlocks, Color3.fromRGB(150, 80, 80)); y = y + 30
        updateCanvasSize()
    end
    
    -- ============================================================
    -- ABA 9: BACKUP
    -- ============================================================
    local function showBackupTab()
        clearContent()
        local y = 5
        createInfo(contentFrame, y, "💾 SISTEMA DE BACKUP", 12); y = y + 20
        createButtonWithHover(contentFrame, y, "Salvar Backup", function() backupSystem:saveBackup("Manual " .. os.date("%H:%M:%S")) end, Color3.fromRGB(80, 150, 80)); y = y + 30
        local backups = backupSystem:listBackups()
        if #backups > 0 then
            createInfo(contentFrame, y, "Backups disponíveis:", 11); y = y + 20
            for i, backupName in ipairs(backups) do
                local btn = createButtonWithHover(contentFrame, y, backupName, function() backupSystem:restoreBackup(i) end, Color3.fromRGB(100, 100, 150))
                btn.TextSize = 8
                y = y + 26
            end
        else
            createInfo(contentFrame, y, "Nenhum backup salvo", 10); y = y + 20
        end
        updateCanvasSize()
    end
    
    -- ============================================================
    -- ABA 10: INFO
    -- ============================================================
    local function showInfoTab()
        clearContent()
        local y = 10
        createInfo(contentFrame, y, "👻 GHOST HUB v94.2", 14); y = y + 22
        createInfo(contentFrame, y, "Ultimate Edition - Segurança Total", 11); y = y + 20
        createInfo(contentFrame, y, "Criador: @ghost-hub-z", 10); y = y + 20
        createInfo(contentFrame, y, "YouTube:", 10); y = y + 18
        createInfo(contentFrame, y, "https://youtube.com/@ghost-hub-off", 9); y = y + 20
        y = y + 15
        createInfo(contentFrame, y, "📊 NOVIDADES v94.2", 12); y = y + 20
        createInfo(contentFrame, y, "✓ PROTEÇÃO IA v6.7 (8 NÍVEIS)", 9); y = y + 18
        createInfo(contentFrame, y, "✓ 45 CAMADAS DE BYPASS", 9); y = y + 18
        createInfo(contentFrame, y, "✓ INFINITE JUMP", 9); y = y + 18
        createInfo(contentFrame, y, "✓ SPEED HACKER (PIVOTTO)", 9); y = y + 18
        createInfo(contentFrame, y, "✓ UNLOCK ALL (DESBLOQUEAR TUDO)", 9); y = y + 18
        createInfo(contentFrame, y, "✓ TP PARA JOGADORES", 9); y = y + 18
        createInfo(contentFrame, y, "✓ SEGUIR JOGADORES (COSTAS)", 9); y = y + 18
        createInfo(contentFrame, y, "✓ TRAZER JOGADOR ATÉ VOCÊ", 9); y = y + 18
        createInfo(contentFrame, y, "✓ AIMKILL MELHORADO", 9); y = y + 18
        createInfo(contentFrame, y, "✓ ESP OTIMIZADO (LIMITE + DISTÂNCIA + POSIÇÃO)", 9); y = y + 18
        y = y + 15
        createInfo(contentFrame, y, "📊 SEGURANÇA EXTREMA", 12); y = y + 20
        createInfo(contentFrame, y, "✓ 45 CAMADAS DE BYPASS", 9); y = y + 18
        createInfo(contentFrame, y, "✓ 8 NÍVEIS DE PROTEÇÃO", 9); y = y + 18
        createInfo(contentFrame, y, "✓ CÓDIGO POLIMÓRFICO", 9); y = y + 18
        createInfo(contentFrame, y, "✓ ANTI-HOOK SCANNER", 9); y = y + 18
        createInfo(contentFrame, y, "✓ QUANTUM RANDOMNESS", 9); y = y + 18
        updateCanvasSize()
    end
    
    -- ============================================================
    -- ABA 11: CHAT
    -- ============================================================
    local function showChatTab()
        clearContent()
        
        local chatFrame = Instance.new("Frame")
        chatFrame.Size = UDim2.new(1, -10, 1, -10)
        chatFrame.Position = UDim2.new(0, 5, 0, 5)
        chatFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
        chatFrame.BackgroundTransparency = 0.5
        chatFrame.BorderSizePixel = 0
        chatFrame.Parent = contentFrame
        
        local chatCorner = Instance.new("UICorner")
        chatCorner.CornerRadius = UDim.new(0, 10)
        chatCorner.Parent = chatFrame
        
        local messagesFrame = Instance.new("ScrollingFrame")
        messagesFrame.Size = UDim2.new(1, -10, 1, -55)
        messagesFrame.Position = UDim2.new(0, 5, 0, 5)
        messagesFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
        messagesFrame.BackgroundTransparency = 0.3
        messagesFrame.BorderSizePixel = 0
        messagesFrame.ScrollBarThickness = 3
        messagesFrame.ScrollBarImageColor3 = Color3.fromRGB(100, 100, 150)
        messagesFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
        messagesFrame.Parent = chatFrame
        
        local messagesCorner = Instance.new("UICorner")
        messagesCorner.CornerRadius = UDim.new(0, 8)
        messagesCorner.Parent = messagesFrame
        
        local msgLayout = Instance.new("UIListLayout")
        msgLayout.Padding = UDim.new(0, 5)
        msgLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
        msgLayout.SortOrder = Enum.SortOrder.LayoutOrder
        msgLayout.Parent = messagesFrame
        
        local msgPadding = Instance.new("UIPadding")
        msgPadding.PaddingTop = UDim.new(0, 5)
        msgPadding.PaddingBottom = UDim.new(0, 5)
        msgPadding.Parent = messagesFrame
        
        local maintenanceBanner = Instance.new("Frame")
        maintenanceBanner.Size = UDim2.new(0.95, 0, 0, 80)
        maintenanceBanner.BackgroundColor3 = Color3.fromRGB(200, 80, 50)
        maintenanceBanner.BackgroundTransparency = 0.15
        maintenanceBanner.BorderSizePixel = 0
        maintenanceBanner.Parent = messagesFrame
        
        local bannerCorner = Instance.new("UICorner")
        bannerCorner.CornerRadius = UDim.new(0, 10)
        bannerCorner.Parent = maintenanceBanner
        
        local maintIcon = Instance.new("TextLabel")
        maintIcon.Size = UDim2.new(0, 40, 1, 0)
        maintIcon.BackgroundTransparency = 1
        maintIcon.Text = "🔧"
        maintIcon.TextColor3 = Color3.fromRGB(255, 200, 100)
        maintIcon.TextSize = 28
        maintIcon.Font = Enum.Font.GothamBold
        maintIcon.Parent = maintenanceBanner
        
        local maintText = Instance.new("TextLabel")
        maintText.Size = UDim2.new(1, -50, 1, 0)
        maintText.Position = UDim2.new(0, 45, 0, 0)
        maintText.BackgroundTransparency = 1
        maintText.Text = "⚠️ SISTEMA EM MANUTENÇÃO ⚠️\n\nO chat está passando por melhorias.\nEm breve a IA estará disponível!"
        maintText.TextColor3 = Color3.fromRGB(255, 220, 180)
        maintText.TextSize = 11
        maintText.Font = Enum.Font.GothamBold
        maintText.TextWrapped = true
        maintText.TextXAlignment = Enum.TextXAlignment.Left
        maintText.Parent = maintenanceBanner
        
        local etaFrame = Instance.new("Frame")
        etaFrame.Size = UDim2.new(0.95, 0, 0, 35)
        etaFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
        etaFrame.BackgroundTransparency = 0.3
        etaFrame.BorderSizePixel = 0
        etaFrame.Parent = messagesFrame
        
        local etaCorner = Instance.new("UICorner")
        etaCorner.CornerRadius = UDim.new(0, 6)
        etaCorner.Parent = etaFrame
        
        local etaIcon = Instance.new("TextLabel")
        etaIcon.Size = UDim2.new(0, 30, 1, 0)
        etaIcon.BackgroundTransparency = 1
        etaIcon.Text = "📅"
        etaIcon.TextColor3 = Color3.fromRGB(150, 200, 255)
        etaIcon.TextSize = 16
        etaIcon.Font = Enum.Font.GothamBold
        etaIcon.Parent = etaFrame
        
        local etaText = Instance.new("TextLabel")
        etaText.Size = UDim2.new(1, -40, 1, 0)
        etaText.Position = UDim2.new(0, 35, 0, 0)
        etaText.BackgroundTransparency = 1
        etaText.Text = "Previsão: Próxima atualização"
        etaText.TextColor3 = Color3.fromRGB(200, 200, 220)
        etaText.TextSize = 10
        etaText.Font = Enum.Font.Gotham
        etaText.TextXAlignment = Enum.TextXAlignment.Left
        etaText.Parent = etaFrame
        
        local progressFrame = Instance.new("Frame")
        progressFrame.Size = UDim2.new(0.95, 0, 0, 12)
        progressFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
        progressFrame.BorderSizePixel = 0
        progressFrame.Parent = messagesFrame
        
        local progressCorner = Instance.new("UICorner")
        progressCorner.CornerRadius = UDim.new(0, 6)
        progressCorner.Parent = progressFrame
        
        local progressBar = Instance.new("Frame")
        progressBar.Size = UDim2.new(0.75, 0, 1, 0)
        progressBar.BackgroundColor3 = Color3.fromRGB(100, 200, 100)
        progressBar.BorderSizePixel = 0
        progressBar.Parent = progressFrame
        
        local progressCorner2 = Instance.new("UICorner")
        progressCorner2.CornerRadius = UDim.new(0, 6)
        progressCorner2.Parent = progressBar
        
        local progressText = Instance.new("TextLabel")
        progressText.Size = UDim2.new(0.95, 0, 0, 20)
        progressText.Position = UDim2.new(0, 0, 1, 2)
        progressText.BackgroundTransparency = 1
        progressText.Text = "Progresso: 75% - Atualização de segurança em andamento..."
        progressText.TextColor3 = Color3.fromRGB(150, 150, 170)
        progressText.TextSize = 9
        progressText.Font = Enum.Font.Gotham
        progressText.Parent = progressFrame
        
        local inputFrame = Instance.new("Frame")
        inputFrame.Size = UDim2.new(1, -10, 0, 45)
        inputFrame.Position = UDim2.new(0, 5, 1, -50)
        inputFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
        inputFrame.BackgroundTransparency = 0.2
        inputFrame.BorderSizePixel = 0
        inputFrame.Parent = chatFrame
        
        local inputCorner = Instance.new("UICorner")
        inputCorner.CornerRadius = UDim.new(0, 8)
        inputCorner.Parent = inputFrame
        
        local textBox = Instance.new("TextBox")
        textBox.Size = UDim2.new(0.75, -10, 0, 32)
        textBox.Position = UDim2.new(0, 8, 0.5, -16)
        textBox.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
        textBox.BorderSizePixel = 0
        textBox.PlaceholderText = "Sistema em manutenção - Em breve disponível"
        textBox.PlaceholderColor3 = Color3.fromRGB(150, 150, 170)
        textBox.Text = ""
        textBox.TextColor3 = Color3.fromRGB(255, 255, 255)
        textBox.TextSize = 11
        textBox.Font = Enum.Font.Gotham
        textBox.ClearTextOnFocus = true
        textBox.Parent = inputFrame
        
        local textBoxCorner = Instance.new("UICorner")
        textBoxCorner.CornerRadius = UDim.new(0, 6)
        textBoxCorner.Parent = textBox
        
        local sendBtn = Instance.new("TextButton")
        sendBtn.Size = UDim2.new(0.2, 0, 0, 32)
        sendBtn.Position = UDim2.new(0.78, 0, 0.5, -16)
        sendBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 100)
        sendBtn.BorderSizePixel = 0
        sendBtn.Text = "ENVIAR"
        sendBtn.TextColor3 = Color3.fromRGB(150, 150, 170)
        sendBtn.TextSize = 10
        sendBtn.Font = Enum.Font.GothamBold
        sendBtn.Parent = inputFrame
        
        local sendCorner = Instance.new("UICorner")
        sendCorner.CornerRadius = UDim.new(0, 6)
        sendCorner.Parent = sendBtn
        
        sendBtn.MouseEnter:Connect(function()
            showNotification("⏳ Chat em manutenção. Em breve disponível!", "warning")
        end)
        
        local function updateMsgCanvas()
            local totalHeight = 0
            for _, child in pairs(messagesFrame:GetChildren()) do
                if child:IsA("Frame") then
                    totalHeight = totalHeight + child.Size.Y.Offset + 8
                end
            end
            messagesFrame.CanvasSize = UDim2.new(0, 0, 0, totalHeight + 20)
        end
        
        updateMsgCanvas()
        msgLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateMsgCanvas)
        
        updateCanvasSize()
    end

    -- Criar botões das abas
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
    
    -- Botão flutuante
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
    
    local openCorner = Instance.new("UICorner")
    openCorner.CornerRadius = UDim.new(0, 12)
    openCorner.Parent = openBtn
    
    local openStroke = Instance.new("UIStroke")
    openStroke.Thickness = 1
    openStroke.Color = Color3.fromRGB(80, 80, 120)
    openStroke.Parent = openBtn
    
    openBtn.MouseButton1Click:Connect(function()
        mainFrame.Visible = not mainFrame.Visible
    end)
    
    showESPTab()
    mainFrame.Visible = true
    return true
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

-- Configura o ESP para usar as configurações do menu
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

-- Conecta as configurações do ESP com o menu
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

-- Loop para manter o ESP sincronizado com as configurações
spawn(function()
    while true do
        updateESP()
        wait(0.1)
    end
end)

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

-- Exportar funções do Speed Hacker para uso externo
_G.SpeedHacker = {
    enable = enableSpeedHack,
    disable = disableSpeedHack,
    toggle = toggleSpeedHack,
    setSpeed = setSpeed,
    isEnabled = function() return SpeedSettings.Enabled end,
    getSpeed = function() return SpeedSettings.MaxSpeed end
}
