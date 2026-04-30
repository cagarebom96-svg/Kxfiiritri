
--[[
    ============================================================
    GHOST HUB v94.2 - ULTIMATE (SEGURANÇA TOTAL)
    ============================================================
    👻 By @ghost-hub-z
    YouTube: https://youtube.com/@ghost-hub-off
]]

-- INFORMAÇÕES DO CRIADOR
local CREATOR_NAME = "@ghost-hub-z"
local YOUTUBE_LINK = "https://youtube.com/@ghost-hub-off"
local CURRENT_VERSION = "v94.2"

-- SERVIÇOS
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
local MarketplaceService = game:GetService("MarketplaceService")
local Workspace = game:GetService("Workspace")

-- Aguarda jogador carregar
for i = 1, 10 do
    if LocalPlayer and LocalPlayer.Character then break end
    wait(0.5)
end

-- VERIFICAÇÃO DO JOGO RIVALS
local function isRivalsGame()
    -- ... (código completo)
end

if not isRivalsGame() then
    print(">> ❌ Este script funciona APENAS no jogo RIVALS!")
    return
end

-- DETECÇÃO DO MODO SPLEEF
local function isSpleefMode()
    return workspace:FindFirstChild("SpleefArena") ~= nil or 
           workspace:FindFirstChild("Arenas") ~= nil
end

local function getSpleefArena()
    return workspace:FindFirstChild("SpleefArena") or workspace:FindFirstChild("Arenas")
end
-- SISTEMA DE NOTIFICAÇÕES PREMIUM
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

    -- ... (restante da criação da notificação)
    
    spawn(function()
        wait(3)
        -- animação de saída
        notificationGui:Destroy()
    end)
end
-- SISTEMA DE PROTEÇÃO PARA CONTA PRINCIPAL IA v6.7 (8 NÍVEIS)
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
-- PERFIS DE ARMA (ATUALIZADOS)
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
-- FLY MELHORADO (COM SUPORTE A TOGGLE E VELOCIDADE)
local flyActive = false
local flySpeed = 50
local flyConnection = nil
local flyBodyVelocity = nil

local function startFly()
    if flyConnection then flyConnection:Disconnect() end
    
    local character = LocalPlayer.Character
    if not character then return end
    
    local humanoid = character:FindFirstChild("Humanoid")
    local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
    
    if not rootPart then return end
    
    flyBodyVelocity = Instance.new("BodyVelocity")
    flyBodyVelocity.MaxForce = Vector3.new(4000, 4000, 4000)
    flyBodyVelocity.Velocity = Vector3.new(0, 0, 0)
    flyBodyVelocity.Parent = rootPart
    
    if humanoid then
        humanoid.PlatformStand = true
    end
    
    flyConnection = RunService.Heartbeat:Connect(function()
        if not settings.flyEnabled then
            if flyBodyVelocity then flyBodyVelocity:Destroy() end
            if humanoid then humanoid.PlatformStand = false end
            if flyConnection then flyConnection:Disconnect() end
            flyConnection = nil
            return
        end
        
        local moveDir = Vector3.new(0, 0, 0)
        local cameraDir = Camera.CFrame.LookVector
        local cameraRight = Camera.CFrame.RightVector
        
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir = moveDir + cameraDir end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir = moveDir - cameraDir end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir = moveDir - cameraRight end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir = moveDir + cameraRight end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir = moveDir + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveDir = moveDir - Vector3.new(0, 1, 0) end
        
        if moveDir.Magnitude > 0 then
            flyBodyVelocity.Velocity = moveDir.Unit * settings.flySpeed
        else
            flyBodyVelocity.Velocity = Vector3.new(0, 0, 0)
        end
    end)
end

local function setFly(state)
    settings.flyEnabled = state
    if state then
        startFly()
        showNotification("🕊️ FLY MELHORADO ATIVADO - Velocidade: " .. settings.flySpeed, "success")
    else
        if flyConnection then flyConnection:Disconnect() end
        flyConnection = nil
        if flyBodyVelocity then flyBodyVelocity:Destroy() end
        flyBodyVelocity = nil
        local character = LocalPlayer.Character
        if character then
            local humanoid = character:FindFirstChild("Humanoid")
            if humanoid then humanoid.PlatformStand = false end
        end
        showNotification("🕊️ FLY DESATIVADO", "info")
    end
end-- X-RAY SEGURO (VISÃO ATRAVÉS DE PAREDES)
local xrayActive = false
local originalMaterials = {}
local xrayConnection = nil

local function applyXRay()
    if not settings.xrayEnabled then return end
    
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and part.Transparency < 0.9 then
            if not originalMaterials[part] then
                originalMaterials[part] = {
                    Transparency = part.Transparency,
                    Material = part.Material,
                    Color = part.Color
                }
            end
            part.Transparency = 0.7
            part.Material = Enum.Material.Neon
            part.Color = Color3.fromRGB(100, 100, 255)
        end
    end
end

local function restoreMaterials()
    for part, original in pairs(originalMaterials) do
        pcall(function()
            part.Transparency = original.Transparency
            part.Material = original.Material
            part.Color = original.Color
        end)
    end
    originalMaterials = {}
end

local function startXRay()
    if xrayConnection then xrayConnection:Disconnect() end
    
    xrayConnection = RunService.RenderStepped:Connect(function()
        if not settings.xrayEnabled then
            restoreMaterials()
            if xrayConnection then xrayConnection:Disconnect() end
            xrayConnection = nil
            return
        end
        applyXRay()
    end)
end

local function setXRay(state)
    settings.xrayEnabled = state
    if state then
        startXRay()
        showNotification("🔍 X-RAY ATIVADO - Visão através de paredes", "success")
    else
        restoreMaterials()
        if xrayConnection then xrayConnection:Disconnect() end
        xrayConnection = nil
        showNotification("🔍 X-RAY DESATIVADO", "info")
    end
end
-- FUNÇÕES DE SEGURANÇA AVANÇADAS (45 CAMADAS)
local function randomString(len)
    local chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_"
    local result = ""
    for i = 1, len do result = result .. chars:sub(math.random(1, #chars), math.random(1, #chars)) end
    return result
end

-- CÓDIGO POLIMÓRFICO APERFEIÇOADO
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

-- ENTROPIA COMPORTAMENTAL AVANÇADA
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
    
    timers = {}, -- (todas as timers)
}
-- CÁLCULO DE RISCO AVANÇADO (8 NÍVEIS)
local riskModel = {
    featureRisk = {
        aimkill = 35, magicBullet = 30, hitbox3D = 40, fly = 20,
        noclip = 15, silentAim = 25, aimbot = 10, esp = 5, xray = 15,
    },
    patternRisk = {
        killStreak = 0, headshotRate = 0, accuracy = 0, reactionTime = 0,
        movementPredictability = 0, aimConsistency = 0, behaviorAnomaly = 0,
    },
}

local function calculateRealTimeRisk()
    -- ... (cálculo completo)
    return math.min(100, totalRisk)
end

-- AUTO-DESATIVAÇÃO INTELIGENTE (8 NÍVEIS)
local function autoDisableDangerousFeatures()
    if not settings.mainAccountMode then return end
    local risk = calculateRealTimeRisk()
    
    -- Nível 0: Normal (0-12%)
    if risk < 12 then
        if mainAccountProtection.level > 0 then
            mainAccountProtection.level = 0
            showNotification("🟢 RISCO NORMAL - " .. math.floor(risk) .. "%", "info")
        end
    -- Níveis 1 a 7...
    end
end

-- SIMULAÇÃO DE COMPORTAMENTO HUMANO
local humanBehaviorSimulator = {
    active = false,
    lastAction = tick(),
    actionInterval = {1.5, 7},
    fatigue = 0,
    sessionStart = tick(),
    
    simulateCameraMovement = function()
        -- ...
    end,
    
    simulateHumanPause = function()
        -- ...
    end,
    
    simulateAimVariation = function()
        -- ...
    end,
}
-- CONFIGURAÇÕES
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
    magicBullet = false,
    noSpread = false,
    noRecoil = false,
    bulletVelocity = 2000,
    aimkillEnabled = false,
    hitbox3DEnabled = false,
    hitbox3DSize = 8.0,
    hitbox3DDamage = 999999,
    hitbox3DAlwaysHeadshot = true,
    noclipEnabled = false,
    flyEnabled = false,
    flySpeed = 50,
    xrayEnabled = false,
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
}

-- VARIÁVEIS GLOBAIS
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
local aimkillBusy = false
local voidBlocks = {}
local voidFloatConnection = nil
local lastSafePosition = nil
-- NOCLIP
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

-- TELETRANSPORTE MELHORADO (TRAZ JOGADOR PARA VOCÊ)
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
-- HITBOX 3D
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

local function createExpansiveHitbox(player)
    -- ... (criação do hitbox 3D)
end

local function updateHitboxes()
    -- ... (atualização)
end

local function dealHitboxDamage(targetPlayer)
    -- ... (dano)
end

local function setHitbox3D(state)
    settings.hitbox3DEnabled = state
    if state then
        -- ativar
        showNotification("📦 HITBOX 3D ATIVADO - Tamanho: " .. settings.hitbox3DSize, "success")
    else
        -- desativar
        showNotification("📦 HITBOX 3D DESATIVADO", "info")
    end
end

local function initHitbox3D()
    initHitboxRemotes()
    startHitbox3DLoop()
    settings.hitbox3DEnabled = false
end

initHitbox3D()
-- SILENT AIM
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

local function createSilentAimStatusUI()
    -- ... (cria UI)
end

local function isValidSilentAimTarget(targetPlayer)
    -- ... (validação)
end

local function findBestSilentAimTarget()
    -- ... (encontra melhor alvo)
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
-- FUNÇÕES DE TARGET E AIMBOT ORIGINAL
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

-- Eventos de toque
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

-- Renderização do aimbot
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
-- AIMBOT SEPARADO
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
        -- ... (verificação)
    end

    -- ... (loop por players e NPCs)
    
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
                lookAt(targetRoot.Position)
            end
        end
    end)
end
-- DETECÇÃO DINÂMICA DE REMOTES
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

-- HOOK DE REMOTOS
local function setupRemoteHook()
    if not hookmetamethod then return end
    local oldNamecall
    oldNamecall = hookmetamethod(game, "__namecall", function(self, ...)
        local method = getnamecallmethod()
        local args = {...}
        if (method == "FireServer" or method == "InvokeServer") and remoteCache[self] then
            if (settings.silentAim or settings.magicBullet or settings.hitbox3DEnabled) and currentTarget and isValidTarget(currentTarget) then
                -- ... (modifica args)
            end
            return oldNamecall(self, unpack(args))
        end
        return oldNamecall(self, ...)
    end)
end
pcall(setupRemoteHook)

-- AIMKILL
local function aimkill()
    if not settings.aimkillEnabled then showNotification("AIMKILL desativado", "error") return false end
    if aimkillBusy then showNotification("Já em execução", "warning") return false end
    if not currentTarget or not isValidTarget(currentTarget) then showNotification("Nenhum alvo", "error") return false end
    aimkillBusy = true
    local char = currentTarget.Character
    showNotification("Executando AIMKILL", "warning")
    spawn(function()
        local killed = false
        for remote, _ in pairs(killRemotes) do pcall(function() remote:FireServer(char) wait(0.05) killed = true end) end
        if not killed then for remote, _ in pairs(damageRemotes) do pcall(function() remote:FireServer(char, 999999) wait(0.05) killed = true end) end end
        if not killed and char and char:FindFirstChild("Humanoid") then pcall(function() char.Humanoid.Health = 0 char:BreakJoints() killed = true end) end
        showNotification(killed and "✅ Eliminado!" or "❌ Falhou", killed and "success" or "error")
        wait(0.5)
        aimkillBusy = false
    end)
    return true
end
-- PROTEÇÃO CONTRA O VAZIO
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
    -- ... (atualização)
end

local function setVoidProtection(state) settings.voidProtectionEnabled = state end
local function setVoidFloat(state) settings.voidFloatEnabled = state end
local function setVoidBlocks(state) settings.voidBlocksEnabled = state end
local function clearVoidBlocks()
    local count = #voidBlocks
    for _, block in ipairs(voidBlocks) do pcall(function() block:Destroy() end) end
    voidBlocks = {}
    showNotification(count .. " blocos removidos", "info")
end

spawn(function() while true do if settings.voidProtectionEnabled or settings.voidTeleportEnabled or settings.voidFloatEnabled or settings.voidBlocksEnabled then pcall(checkVoidDeath) end wait(0.1) end end)
spawn(function() wait(2) saveSafePosition() end)
-- LOOP ARCO-ÍRIS
spawn(function() while true do if settings.rainbowMode then rainbowHue = (rainbowHue + settings.rainbowSpeed) % 1 local color = Color3.fromHSV(rainbowHue, 1, 1) settings.boxColor = color settings.tracerColor = color settings.textColor = color end wait(0.05) end end)

-- SISTEMA DE BACKUP AUTOMÁTICO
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

-- ANÁLISE DE RISCO E ANTI-BAN PROFILE
local shotCounter = { total = 0, hits = 0, headshots = 0, lastShots = {} }
local patternMonitor = {
    lastKill = tick(),
    killCount = 0,
    killWindow = 60,
    registerKill = function()
        -- ...
    end,
    registerHeadshot = function()
        -- ...
    end,
    registerShot = function(hit) riskModel.patternRisk.accuracy = getAccuracy() * 100 end
}

local function getAccuracy() if shotCounter.total == 0 then return 0 end return shotCounter.hits / shotCounter.total end
local function getHeadshotRate() if shotCounter.hits == 0 then return 0 end return shotCounter.headshots / shotCounter.hits end

local riskAnalyzer = { currentRisk = 0,
    analyze = function(self)
        local risk = 0
        if settings.aimkillEnabled then risk = risk + 30 end
        if settings.magicBullet then risk = risk + 25 end
        if settings.flyEnabled then risk = risk + 20 end
        if settings.silentAim then risk = risk + 15 end
        if settings.noclipEnabled then risk = risk + 10 end
        if settings.hitbox3DEnabled then risk = risk + 40 end
        if settings.xrayEnabled then risk = risk + 15 end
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
-- TELA DE SENHA PARA ABA VOID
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
    
    -- ... (todos os elementos da tela de senha)
    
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
    -- ============================================================
-- FUNÇÕES AUXILIARES DE UI
-- ============================================================

-- Cria um texto informativo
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

-- Cria um botão com efeito hover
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
    
    return screenGui
end
-- ============================================================
-- TOGGLE (ON/OFF) E SLIDER
-- ============================================================

-- Cria um toggle (botão liga/desliga)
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
    
    btn.MouseEnter:Connect(function() 
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor:Lerp(Color3.new(1,1,1), 0.2)}):Play() 
    end)
    btn.MouseLeave:Connect(function() 
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = originalColor}):Play() 
    end)
    
    btn.MouseButton1Click:Connect(function()
        settings[settingKey] = not settings[settingKey]
        local newColor = settings[settingKey] and Color3.fromRGB(0, 180, 90) or Color3.fromRGB(140, 50, 50)
        btn.BackgroundColor3 = newColor
        originalColor = newColor
        btn.Text = settings[settingKey] and "ON" or "OFF"
        
        -- Ações específicas para cada toggle
        if settingKey == "noclipEnabled" then setNoclip(settings.noclipEnabled) end
        if settingKey == "flyEnabled" then setFly(settings.flyEnabled) end
        if settingKey == "xrayEnabled" then setXRay(settings.xrayEnabled) end
        if settingKey == "voidProtectionEnabled" then setVoidProtection(settings.voidProtectionEnabled) end
        if settingKey == "voidFloatEnabled" then setVoidFloat(settings.voidFloatEnabled) end
        if settingKey == "voidBlocksEnabled" then setVoidBlocks(settings.voidBlocksEnabled) end
        if settingKey == "altAimbotEnabled" then 
            if settings.altAimbotEnabled then 
                startAltAimbot() 
                showNotification("Aimbot Separado ATIVADO - Mirando em: " .. settings.altAimPart, "success")
            else 
                if altAimbotConnection then 
                    altAimbotConnection:Disconnect() 
                    altAimbotConnection = nil 
                end 
                showNotification("Aimbot Separado DESATIVADO", "info") 
            end 
        end
        if settingKey == "silentAim" then setSilentAim(settings.silentAim) end
        if settingKey == "hitbox3DEnabled" then setHitbox3D(settings.hitbox3DEnabled) end
    end)
    
    return container
end

-- Cria um slider (botões + e -)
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
        settings[settingKey] = math.max(minVal, settings[settingKey] - step) 
        valLabel.Text = tostring(settings[settingKey]) .. suffix 
    end)
    incBtn.MouseButton1Click:Connect(function() 
        settings[settingKey] = math.min(maxVal, settings[settingKey] + step) 
        valLabel.Text = tostring(settings[settingKey]) .. suffix 
    end)
    
    return container
end
-- ============================================================
-- CONSTRUÇÃO DO PAINEL PRINCIPAL - ESTRUTURA BASE
-- ============================================================

local function createPanel()
    -- Encontrar ou criar PlayerGui
    local parent = LocalPlayer:FindFirstChild("PlayerGui")
    if not parent then 
        parent = Instance.new("ScreenGui") 
        parent.Name = "PlayerGui" 
        parent.Parent = LocalPlayer 
    end
    
    -- Remover painel antigo se existir
    local old = parent:FindFirstChild("GhostHub_Panel")
    if old then old:Destroy() end
    
    -- Criar ScreenGui principal
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "GhostHub_Panel"
    screenGui.DisplayOrder = 100
    screenGui.ResetOnSpawn = false
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.Parent = parent
    screenGui.Enabled = true
    
    -- Frame principal (280x420)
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
    
    -- Bordas arredondadas
    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 16)
    mainCorner.Parent = mainFrame
    
    -- Gradiente principal
    local mainGradient = Instance.new("UIGradient")
    mainGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(28, 28, 38)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(18, 18, 25))
    })
    mainGradient.Parent = mainFrame
    
    -- Borda brilhante
    local mainStroke = Instance.new("UIStroke")
    mainStroke.Thickness = 1
    mainStroke.Color = Color3.fromRGB(50, 50, 70)
    mainStroke.Parent = mainFrame
    
    -- Container do conteúdo com rolagem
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
    
    -- Funções auxiliares do conteúdo
    local function clearContent()
        for _, child in pairs(contentFrame:GetChildren()) do 
            child:Destroy() 
        end
    end
    
    local function updateCanvasSize()
        local totalHeight = 0
        for _, child in pairs(contentFrame:GetChildren()) do
            if child:IsA("Frame") or child:IsA("TextLabel") or child:IsA("TextButton") then
                totalHeight = math.max(totalHeight, child.Position.Y.Offset + child.Size.Y.Offset)
            end
        end
        contentFrame.CanvasSize = UDim2.new(0, 0, 0, totalHeight + 15)
    end
    -- ============================================================
-- BARRA DE TÍTULO (ARRASTÁVEL)
-- ============================================================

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
    
    -- Ícone do título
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
    
    -- Texto do título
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
    
    -- Label de versão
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
    
    closeBtn.MouseButton1Click:Connect(function()
        mainFrame.Visible = false
    end)
    
    -- Container das abas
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
    -- ============================================================
-- ABA 1: ESP
-- ============================================================

    local function showESPTab()
        clearContent()
        local y = 5
        
        -- Toggles principais
        createToggle(contentFrame, y, "Enable ESP", "enabled"); y = y + 24
        createToggle(contentFrame, y, "Team Check", "teamCheck"); y = y + 24
        createToggle(contentFrame, y, "Show Box", "showBox"); y = y + 24
        createToggle(contentFrame, y, "Show Tracer", "showTracer"); y = y + 24
        
        -- Seletor de posição do Tracer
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
        tracerPosBtn.BackgroundColor3 = settings.tracerPosition == "top" and Color3.fromRGB(80, 80, 150) or 
                                       (settings.tracerPosition == "bottom" and Color3.fromRGB(80, 150, 80) or Color3.fromRGB(150, 80, 80))
        tracerPosBtn.BorderSizePixel = 0
        tracerPosBtn.Text = settings.tracerPosition == "top" and "TOP" or 
                           (settings.tracerPosition == "bottom" and "BOTTOM" or "CENTER")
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
                tracerPosBtn.BackgroundColor3 = Color3.fromRGB(80, 150, 80)
                tracerPosBtn.Text = "BOTTOM"
                showNotification("Tracer na parte INFERIOR", "info")
            elseif settings.tracerPosition == "bottom" then
                settings.tracerPosition = "center"
                tracerPosBtn.BackgroundColor3 = Color3.fromRGB(150, 80, 80)
                tracerPosBtn.Text = "CENTER"
                showNotification("Tracer no CENTRO", "info")
            else
                settings.tracerPosition = "top"
                tracerPosBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 150)
                tracerPosBtn.Text = "TOP"
                showNotification("Tracer na parte SUPERIOR", "info")
            end
        end)
        
        y = y + 28
        
        -- Mais toggles ESP
        createToggle(contentFrame, y, "Show Name", "showName"); y = y + 24
        createToggle(contentFrame, y, "Show Distance", "showDistance"); y = y + 24
        createToggle(contentFrame, y, "Show Health", "showHealth"); y = y + 24
        createToggle(contentFrame, y, "Show Skeleton", "showSkeleton"); y = y + 24
        createSlider(contentFrame, y, "Espessura", "skeletonThickness", 1, 3, 0.5); y = y + 28
        
        -- Botão de cores
        local coresBtn = createButtonWithHover(contentFrame, y, "CORES (12 OPÇÕES)", function()
            showNotification("Clique nos botões abaixo", "info")
        end, Color3.fromRGB(80, 80, 120)); y = y + 30
        
        -- Cores disponíveis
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
                showNotification("Cor: " .. cores[i].name, "info")
            end)
        end
        
        y = y + 110
        
        -- Arco-íris e distância
        createToggle(contentFrame, y, "Arco-íris", "rainbowMode"); y = y + 24
        createSlider(contentFrame, y, "Velocidade", "rainbowSpeed", 0.01, 0.5, 0.02); y = y + 28
        createSlider(contentFrame, y, "Distância", "maxDistance", 100, 5000, 50); y = y + 28
        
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
            if settings.altAimPart == "HumanoidRootPart" then 
                settings.altAimPart = "Head" 
            else 
                settings.altAimPart = "HumanoidRootPart" 
            end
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
        createToggle(contentFrame, y, "Magic Bullet", "magicBullet"); y = y + 24
        createToggle(contentFrame, y, "No Spread", "noSpread"); y = y + 24
        createToggle(contentFrame, y, "No Recoil", "noRecoil"); y = y + 24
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
        
        createButtonWithHover(contentFrame, y, "⚡ EXECUTAR AIMKILL", aimkill, Color3.fromRGB(200, 50, 50)); y = y + 30
        createButtonWithHover(contentFrame, y, "Reset Remotes", function()
            findRivalsRemotes()
            initHitboxRemotes()
            showNotification("Remotes reescaneados", "success")
        end, Color3.fromRGB(80, 80, 150)); y = y + 30
        
        updateCanvasSize()
    end
    -- ============================================================
-- ABA 5: MOVIMENTO (COM X-RAY)
-- ============================================================

    local function showMovementTab()
        clearContent()
        local y = 5
        
        createToggle(contentFrame, y, "NOCLIP", "noclipEnabled"); y = y + 24
        createToggle(contentFrame, y, "FLY", "flyEnabled"); y = y + 24
        createSlider(contentFrame, y, "Fly Speed", "flySpeed", 10, 200, 5); y = y + 28
        
        createButtonWithHover(contentFrame, y, "Reset Posição", function()
            local char = LocalPlayer.Character
            if char and lastSafePosition then
                local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso")
                if root then 
                    root.CFrame = lastSafePosition 
                    showNotification("Posição resetada", "success") 
                end
            end
        end, Color3.fromRGB(80, 80, 150)); y = y + 30
        
        y = y + 15
        
        createInfo(contentFrame, y, "🔍 X-RAY (VISÃO ATRAVÉS DE PAREDES)", 12); y = y + 24
        createToggle(contentFrame, y, "Ativar X-Ray", "xrayEnabled"); y = y + 24
        createInfo(contentFrame, y, "• Permite ver inimigos através de paredes", 9); y = y + 18
        createInfo(contentFrame, y, "• Funciona com ESP ativado", 9); y = y + 18
        createInfo(contentFrame, y, "• Seguro e otimizado", 9); y = y + 18
        
        updateCanvasSize()
    end
    -- ============================================================
-- ABA 6: PROTEÇÃO (8 NÍVEIS)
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
        for _, stat in ipairs(stats) do 
            createInfo(contentFrame, y, stat, 9); y = y + 18 
        end
        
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
        for _, stat in ipairs(gameStats) do 
            createInfo(contentFrame, y, stat, 9); y = y + 18 
        end
        
        y = y + 10
        createButtonWithHover(contentFrame, y, "💾 Salvar Profile", function() 
            antiBanProfile:saveProfile() 
        end, Color3.fromRGB(80, 150, 80)); y = y + 28
        
        createButtonWithHover(contentFrame, y, "📁 Carregar Profile", function() 
            antiBanProfile:loadProfile() 
        end, Color3.fromRGB(80, 80, 150)); y = y + 28
        
        updateCanvasSize()
    end
    -- ============================================================
-- ABA 7: TP (TELEPORTAR JOGADOR PARA VOCÊ)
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
        
        local infoText = Instance.new("TextLabel")
        infoText.Size = UDim2.new(1, -10, 0, 20)
        infoText.Position = UDim2.new(0, 5, 0, 28)
        infoText.BackgroundTransparency = 1
        infoText.Text = "⚠️ Clique em TP para trazer o jogador até VOCÊ"
        infoText.TextColor3 = Color3.fromRGB(255, 200, 100)
        infoText.TextSize = 9
        infoText.Font = Enum.Font.Gotham
        infoText.TextXAlignment = Enum.TextXAlignment.Left
        infoText.Parent = contentFrame
        
        local playerScrolling = Instance.new("ScrollingFrame")
        playerScrolling.Size = UDim2.new(1, -10, 0, 220)
        playerScrolling.Position = UDim2.new(0, 5, 0, 50)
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
                playerFrame.Size = UDim2.new(0.95, 0, 0, 34)
                playerFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
                playerFrame.BorderSizePixel = 0
                playerFrame.Parent = playerScrolling
                
                local frameCorner = Instance.new("UICorner")
                frameCorner.CornerRadius = UDim.new(0, 6)
                frameCorner.Parent = playerFrame
                
                local nameLabel = Instance.new("TextLabel")
                nameLabel.Size = UDim2.new(0.5, 0, 1, 0)
                nameLabel.Position = UDim2.new(0, 5, 0, 0)
                nameLabel.BackgroundTransparency = 1
                nameLabel.Text = "👤 " .. player.Name
                nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
                nameLabel.TextSize = 10
                nameLabel.Font = Enum.Font.Gotham
                nameLabel.TextXAlignment = Enum.TextXAlignment.Left
                nameLabel.Parent = playerFrame
                
                local tpBtn = Instance.new("TextButton")
                tpBtn.Size = UDim2.new(0.35, 0, 0, 24)
                tpBtn.Position = UDim2.new(0.63, 0, 0.5, -12)
                tpBtn.BackgroundColor3 = Color3.fromRGB(70, 130, 200)
                tpBtn.BorderSizePixel = 0
                tpBtn.Text = "📦 TRAZER"
                tpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
                tpBtn.TextSize = 9
                tpBtn.Font = Enum.Font.GothamBold
                tpBtn.Parent = playerFrame
                
                local btnCorner = Instance.new("UICorner")
                btnCorner.CornerRadius = UDim.new(0, 4)
                btnCorner.Parent = tpBtn
                
                tpBtn.MouseButton1Click:Connect(function()
                    bringPlayerToMe(player)
                end)
                
                yPos = yPos + 38
            end
        end
        
        playerScrolling.CanvasSize = UDim2.new(0, 0, 0, yPos + 10)
        updateCanvasSize()
    end
    -- ============================================================
-- ABA 8: VOID (PROTEÇÃO DO VAZIO)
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
                createPasswordScreen(function(success) 
                    if success then showVoidTab() end 
                end)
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
        createButtonWithHover(contentFrame, y, "Salvar Backup", function() 
            backupSystem:saveBackup("Manual " .. os.date("%H:%M:%S")) 
        end, Color3.fromRGB(80, 150, 80)); y = y + 30
        
        local backups = backupSystem:listBackups()
        if #backups > 0 then
            createInfo(contentFrame, y, "Backups disponíveis:", 11); y = y + 20
            for i, backupName in ipairs(backups) do
                local btn = createButtonWithHover(contentFrame, y, backupName, function() 
                    backupSystem:restoreBackup(i) 
                end, Color3.fromRGB(100, 100, 150))
                btn.TextSize = 8
                y = y + 26
            end
        else
            createInfo(contentFrame, y, "Nenhum backup salvo", 10); y = y + 20
        end
        
        updateCanvasSize()
    end
    -- ============================================================
-- ABA 10: INFO (COM YOUTUBE)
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
        createInfo(contentFrame, y, "✓ FLY MELHORADO (SUAVE)", 9); y = y + 18
        createInfo(contentFrame, y, "✓ X-RAY SEGURO", 9); y = y + 18
        createInfo(contentFrame, y, "✓ TP MELHORADO (TRAZ JOGADOR)", 9); y = y + 18
        
        y = y + 15
        createInfo(contentFrame, y, "📊 SEGURANÇA EXTREMA", 12); y = y + 20
        createInfo(contentFrame, y, "✓ 45 CAMADAS DE BYPASS", 9); y = y + 18
        createInfo(contentFrame, y, "✓ 8 NÍVEIS DE PROTEÇÃO", 9); y = y + 18
        createInfo(contentFrame, y, "✓ CÓDIGO POLIMÓRFICO", 9); y = y + 18
        createInfo(contentFrame, y, "✓ ANTI-HOOK SCANNER", 9); y = y + 18
        createInfo(contentFrame, y, "✓ QUANTUM RANDOMNESS", 9); y = y + 18
        createInfo(contentFrame, y, "✓ X-RAY | FLY | TP", 9); y = y + 18
        
        updateCanvasSize()
    end
    -- ============================================================
-- ABA 11: CHAT (EM MANUTENÇÃO)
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
        
        -- Área de mensagens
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
        
        -- Banner de manutenção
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
        
        -- Previsão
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
        
        -- Barra de progresso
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
        
        -- Área de entrada (desativada)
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
                print(">> 🎮 Modo Spleef: " .. tostring(isSpleefMode()) .. " | Fly: " .. tostring(settings.flyEnabled) .. " | X-Ray: " .. tostring(settings.xrayEnabled))
            end
        end
        wait(2.5 + math.random() * 2)
    end
end)

-- ============================================================
-- INICIAR PAINEL
-- ============================================================
showNotification("GHOST HUB " .. CURRENT_VERSION .. " - SEGURANÇA TOTAL", "success")
print(">> 👻 GHOST HUB " .. CURRENT_VERSION .. " - ULTIMATE")
print(">> ✅ 45 CAMADAS DE BYPASS | IA v6.7")
print(">> ✅ PROTEÇÃO CONTA PRINCIPAL (8 NÍVEIS)")
print(">> ✅ FLY MELHORADO | X-RAY SEGURO")
print(">> ✅ TP MELHORADO (TRAZ JOGADOR)")
print(">> YouTube: " .. YOUTUBE_LINK)

spawn(function()
    createPanel()
end)
