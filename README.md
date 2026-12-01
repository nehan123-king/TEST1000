-- ==========================================
-- NAH HUB + ANTI-KICK WRAPPER SCRIPT
-- ==========================================

-- OPTIONAL: Put a Roblox Decal/Image ID here (e.g. "rbxassetid://123456789")
-- Leave as "" to automatically generate a clean "NAH HUB" text badge instead
local CUSTOM_LOGO_ID = "" 

-- 1. Safely override clipboard globals (Crash-free on mobile)
local origSetClipboard = setclipboard or toclipboard or set_clipboard or (Clipboard and Clipboard.set)

local function safeSetClipboard(text)
    if type(text) == "string" and text:find("46JkThWjPB") then
        text = text:gsub("46JkThWjPB", "6j3PTmm4eH")
    end
    if origSetClipboard then
        origSetClipboard(text)
    end
end

if getgenv then
    getgenv().setclipboard = safeSetClipboard
    getgenv().toclipboard = safeSetClipboard
    getgenv().set_clipboard = safeSetClipboard
end
setclipboard = safeSetClipboard
toclipboard = safeSetClipboard

-- 2. Load the original hub script (Nah Hub loader)
task.spawn(function()
    local success, err = pcall(function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/ummarxfarooq/mystrix-hub/refs/heads/main/loader"))()
    end)
    if not success then
        warn("Failed to load hub: " .. tostring(err))
    end
end)

-- 3. UI Overrides (Name, Subtitle, Discord Link, Image Badge, and Copy Button)
local CoreGui = game:GetService("CoreGui")
local Players = game:GetService("Players")
local player = Players.LocalPlayer

local function replaceLogo(imgObj)
    if imgObj:GetAttribute("NahHubReplaced") then return end
    imgObj:SetAttribute("NahHubReplaced", true)

    if CUSTOM_LOGO_ID ~= "" then
        imgObj.Image = CUSTOM_LOGO_ID
    else
        imgObj.Image = ""
        imgObj.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
        imgObj.BackgroundTransparency = 0

        local badge = Instance.new("TextLabel")
        badge.Size = UDim2.new(1, 0, 1, 0)
        badge.BackgroundTransparency = 1
        badge.Text = "NAH\nHUB"
        badge.TextColor3 = Color3.fromRGB(220, 50, 50)
        badge.Font = Enum.Font.GothamBold
        badge.TextSize = 14
        badge.Parent = imgObj
    end
end

local function processObject(obj)
    if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
        local txt = obj.Text
        
        -- Replace main hub name
        if txt:lower():find("mystrix hub") then
            obj.Text = txt:gsub("Mystrix Hub", "Nah Hub"):gsub("mystrix hub", "nah hub")
        end
        
        -- Replace subtitle ("Czm" -> "nehan")
        if txt == "Czm" or txt == "czm" then
            obj.Text = "nehan"
        end
        
        -- Replace visible invite text
        if txt:find("46JkThWjPB") then
            obj.Text = obj.Text:gsub("46JkThWjPB", "6j3PTmm4eH")
        end

        -- Intercept Copy Invite button click
        if obj:IsA("TextButton") and txt:lower():find("copy invite") then
            obj.MouseButton1Click:Connect(function()
                task.wait(0.05)
                if origSetClipboard then
                    origSetClipboard("https://discord.gg/6j3PTmm4eH")
                end
            end)
        end

        -- Find logo next to Nah Hub title card
        if obj.Text == "Nah Hub" and obj.Parent then
            for _, sibling in ipairs(obj.Parent:GetDescendants()) do
                if sibling:IsA("ImageLabel") and sibling.AbsoluteSize.X >= 35 then
                    replaceLogo(sibling)
                end
            end
            if obj.Parent.Parent then
                for _, aunt in ipairs(obj.Parent.Parent:GetChildren()) do
                    if aunt:IsA("ImageLabel") and aunt.AbsoluteSize.X >= 35 then
                        replaceLogo(aunt)
                    end
                end
            end
        end
    end

    if obj:IsA("ImageLabel") then
        if obj.Name:lower():find("mystrix") or obj.Image:lower():find("mystrix") then
            replaceLogo(obj)
        end
    end
end

-- Scan existing UI elements
pcall(function()
    for _, descendant in ipairs(CoreGui:GetDescendants()) do
        processObject(descendant)
    end
    if player and player:FindFirstChild("PlayerGui") then
        for _, descendant in ipairs(player.PlayerGui:GetDescendants()) do
            processObject(descendant)
        end
    end
end)

-- Listen for newly created UI elements
CoreGui.DescendantAdded:Connect(processObject)
if player and player:FindFirstChild("PlayerGui") then
    player.PlayerGui.DescendantAdded:Connect(processObject)
end

-- ==========================================
-- ANTI-KICK MODULE
-- ==========================================
task.spawn(function()
    local getgenv_fn = getgenv
    local getnamecallmethod_fn = getnamecallmethod
    local hookmetamethod_fn = hookmetamethod
    local hookfunction_fn = hookfunction
    local newcclosure_fn = newcclosure
    local checkcaller_fn = checkcaller
    local gsub_fn = string.gsub
    local upper_fn = string.upper

    if getgenv_fn().ED_AntiKick then return end

    local cloneref_fn = cloneref or function(obj) return obj end
    local clonefunction_fn = clonefunction or function(fn) return fn end

    local PlayersService = cloneref_fn(game:GetService("Players"))
    local LocalPlayerRef = cloneref_fn(PlayersService.LocalPlayer)
    local StarterGuiRef = cloneref_fn(game:GetService("StarterGui"))

    local SetCore_fn = clonefunction_fn(StarterGuiRef.SetCore)
    local FindFirstChild_fn = clonefunction_fn(game.FindFirstChild)

    local function compareInstances(a, b)
        return typeof(a) == "Instance" and typeof(b) == "Instance" and a == b
    end

    local function canCastToSTDString(value)
        return pcall(FindFirstChild_fn, game, value)
    end

    local config = {
        Enabled = true,
        SendNotifications = true,
        CheckCaller = false,
    }
    getgenv_fn().ED_AntiKick = config

    local function notify(text, iconId, duration)
        if not config.SendNotifications then return end
        pcall(SetCore_fn, StarterGuiRef, "SendNotification", {
            Title = "Nah Hub - Anti-Kick",
            Text = text,
            Icon = iconId,
            Duration = duration,
        })
    end

    local function shouldBlockKick(target, message)
        if not config.Enabled then return false end
        if not compareInstances(target, LocalPlayerRef) then return false end
        if config.CheckCaller then
            local ok, fromCaller = pcall(checkcaller_fn)
            if ok and fromCaller then return false end
        end
        return canCastToSTDString(message)
    end

    local OldNamecall
    OldNamecall = hookmetamethod_fn(game, "__namecall", newcclosure_fn(function(...)
        local self, message = ...
        local method = getnamecallmethod_fn()

        if type(method) == "string" and gsub_fn(method, "^%l", upper_fn) == "Kick" then
            if shouldBlockKick(self, message) then
                notify("Successfully intercepted an attempted kick.", "rbxassetid://6238540373", 2)
                return
            end
        end

        return OldNamecall(...)
    end))

    local OldKick
    OldKick = hookfunction_fn(LocalPlayerRef.Kick, newcclosure_fn(function(...)
        local self, message = ...

        if shouldBlockKick(self, message) then
            notify("Successfully intercepted an attempted kick.", "rbxassetid://6238540373", 2)
            return
        end

        return OldKick(...)
    end))

    notify("Anti-Kick script loaded!", "rbxassetid://6238537240", 3)
end)
