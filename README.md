--========================================================
-- BLACKHAT HUB | THANOS SIMULATOR (LEFT SIDEBAR SCROLL UI)
-- Author: blackhat
-- Part 1 (Crystal Lock, World 5 Assist, Fly, ESP & Misc)
--========================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local ContentProvider = game:GetService("ContentProvider")
local Workspace = game:GetService("Workspace")

local VirtualInputManager = nil
pcall(function()
	VirtualInputManager = game:GetService("VirtualInputManager")
end)

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Camera = Workspace.CurrentCamera

local MASK_ASSET_ID = "139474306115384"
local ICON_ID = "rbxassetid://" .. MASK_ASSET_ID
local ADMIN_ICON_ID = "rbxassetid://" .. MASK_ASSET_ID

--========================================================
-- THANOS SIMULATOR AYARLARI
--========================================================

local Config = {
	CrystalAssist = false,
	CrystalAutoTP = true,
	CrystalHitboxExpand = true,
	CrystalAutoClick = true,
	World5Assist = false,
	Fly = false,
	FlySpeed = 75,
	SpeedHack = false,
	WalkSpeed = 48,
	Noclip = false,
	PlayerESP = false,
	AntiAFK = true
}

local State = {
	BodyGyro = nil,
	BodyVelocity = nil,
	ESPObjects = {},
	LockedTarget = nil,
	ExpandedParts = {},
	LastClick = 0
}

--========================================================
-- YARDIMCI FONKSİYONLAR
--========================================================

local function GetChar()
	local char = LocalPlayer.Character
	if not char then return nil, nil, nil end
	local hrp = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso")
	local hum = char:FindFirstChildOfClass("Humanoid")
	return char, hrp, hum
end

local function ApplyImage(imgObject, assetIdStr)
	if not imgObject then return end
	local cleanId = tostring(assetIdStr or MASK_ASSET_ID):gsub("%D", "")
	if cleanId == "" then cleanId = MASK_ASSET_ID end
	imgObject.Image = "rbxassetid://" .. cleanId
	task.spawn(function()
		pcall(function()
			ContentProvider:PreloadAsync({imgObject})
		end)
		task.wait(0.8)
		if imgObject.IsLoaded == false then
			imgObject.Image = "rbxthumb://type=Asset&id=" .. cleanId .. "&w=420&h=420"
		end
	end)
end

local function SafeClick()
	local now = os.clock()
	if now - State.LastClick < 0.06 then return end
	State.LastClick = now

	local vp = Camera.ViewportSize
	local px = vp.X * 0.68
	local py = vp.Y * 0.58

	if VirtualInputManager then
		pcall(function()
			VirtualInputManager:SendMouseButtonEvent(px, py, 0, true, game, 1)
			task.wait(0.02)
			VirtualInputManager:SendMouseButtonEvent(px, py, 0, false, game, 1)
		end)
	end

	pcall(function()
		VirtualUser:CaptureController()
		VirtualUser:ClickButton1(Vector2.new(px, py))
	end)
end

--========================================================
-- FLY SİSTEMİ
--========================================================

local function StopFly()
	if State.BodyGyro then pcall(function() State.BodyGyro:Destroy() end) State.BodyGyro = nil end
	if State.BodyVelocity then pcall(function() State.BodyVelocity:Destroy() end) State.BodyVelocity = nil end
	local _, _, hum = GetChar()
	if hum then pcall(function() hum.PlatformStand = false end) end
end

local function StartFly()
	StopFly()
	local _, hrp, hum = GetChar()
	if not hrp then return end
	if hum then pcall(function() hum.PlatformStand = true end) end

	local bg = Instance.new("BodyGyro")
	bg.Name = "BlackhatThanosGyro"
	bg.P = 9e4
	bg.maxTorque = Vector3.new(9e9, 9e9, 9e9)
	bg.cframe = hrp.CFrame
	bg.Parent = hrp

	local bv = Instance.new("BodyVelocity")
	bv.Name = "BlackhatThanosVel"
	bv.velocity = Vector3.zero
	bv.maxForce = Vector3.new(9e9, 9e9, 9e9)
	bv.Parent = hrp

	State.BodyGyro = bg
	State.BodyVelocity = bv
end

--========================================================
-- SPEED HACK, NOCLIP & FLY LOOP
--========================================================

RunService.Stepped:Connect(function()
	local char, _, hum = GetChar()
	if not char then return end

	if Config.Noclip then
		for _, v in ipairs(char:GetDescendants()) do
			if v:IsA("BasePart") then
				v.CanCollide = false
			end
		end
	end

	if Config.SpeedHack and hum and hum.Health > 0 then
		if hum.WalkSpeed ~= Config.WalkSpeed then
			hum.WalkSpeed = Config.WalkSpeed
		end
	end
end)

RunService.Heartbeat:Connect(function()
	local char, hrp, hum = GetChar()
	if not char or not hrp then return end

	if Config.Fly then
		if not State.BodyGyro or not State.BodyVelocity or State.BodyGyro.Parent ~= hrp then
			StartFly()
		end
		if State.BodyGyro and State.BodyVelocity then
			local camCF = Camera.CFrame
			local flyDir = Vector3.zero

			if UserInputService:IsKeyDown(Enum.KeyCode.W) then flyDir += camCF.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.S) then flyDir -= camCF.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.D) then flyDir += camCF.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.A) then flyDir -= camCF.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then flyDir += Vector3.new(0, 1, 0) end
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then flyDir -= Vector3.new(0, 1, 0) end

			if flyDir.Magnitude == 0 and hum and hum.MoveDirection.Magnitude > 0 then
				local flatLook = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z)
				if flatLook.Magnitude > 0 then
					flatLook = flatLook.Unit
					local rightVec = flatLook:Cross(Vector3.new(0, 1, 0))
					local forwardAmt = hum.MoveDirection:Dot(flatLook)
					local rightAmt = hum.MoveDirection:Dot(rightVec)
					flyDir = (flatLook * forwardAmt) + (rightVec * rightAmt) + Vector3.new(0, camCF.LookVector.Y * forwardAmt, 0)
				end
			end

			if hum and hum.Jump then
				flyDir += Vector3.new(0, 1, 0)
			end

			if flyDir.Magnitude > 0 then
				flyDir = flyDir.Unit
			end

			State.BodyGyro.cframe = CFrame.new(hrp.Position, hrp.Position + camCF.LookVector)
			State.BodyVelocity.velocity = flyDir * Config.FlySpeed
		end
	elseif State.BodyGyro or State.BodyVelocity then
		StopFly()
	end
end)

--========================================================
-- PLAYER ESP
--========================================================

local function ClearPlayerESP()
	for plr, data in pairs(State.ESPObjects) do
		if data.Highlight then pcall(function() data.Highlight:Destroy() end) end
		if data.Billboard then pcall(function() data.Billboard:Destroy() end) end
		State.ESPObjects[plr] = nil
	end
end

local function UpdatePlayerESP()
	if not Config.PlayerESP then
		ClearPlayerESP()
		return
	end

	local _, myHRP = GetChar()

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local char = plr.Character
			local hrp = char:FindFirstChild("HumanoidRootPart")
			local hum = char:FindFirstChildOfClass("Humanoid")

			if hrp and hum and hum.Health > 0 then
				local entry = State.ESPObjects[plr]
				if not entry then
					entry = {}
					State.ESPObjects[plr] = entry
				end

				if not entry.Highlight or entry.Highlight.Parent ~= char then
					if entry.Highlight then pcall(function() entry.Highlight:Destroy() end) end
					local hl = Instance.new("Highlight")
					hl.Name = "BlackhatThanosESP"
					hl.FillColor = Color3.fromRGB(0, 220, 255)
					hl.OutlineColor = Color3.fromRGB(255, 255, 255)
					hl.FillTransparency = 0.45
					hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
					hl.Adornee = char
					hl.Parent = char
					entry.Highlight = hl
				end

				if not entry.Billboard or entry.Billboard.Parent ~= hrp then
					if entry.Billboard then pcall(function() entry.Billboard:Destroy() end) end
					local bb = Instance.new("BillboardGui")
					bb.Name = "BlackhatThanosTag"
					bb.Adornee = hrp
					bb.Size = UDim2.new(0, 175, 0, 38)
					bb.StudsOffset = Vector3.new(0, 3.2, 0)
					bb.AlwaysOnTop = true

					local lbl = Instance.new("TextLabel")
					lbl.Name = "TagLabel"
					lbl.Size = UDim2.new(1, 0, 1, 0)
					lbl.BackgroundTransparency = 1
					lbl.TextColor3 = Color3.new(1, 1, 1)
					lbl.TextStrokeTransparency = 0
					lbl.TextSize = 11
					lbl.Font = Enum.Font.GothamBold
					lbl.RichText = true
					lbl.Parent = bb
					bb.Parent = hrp
					entry.Billboard = bb
				end

				local lbl = entry.Billboard:FindFirstChild("TagLabel")
				if lbl then
					local dist = myHRP and math.floor((hrp.Position - myHRP.Position).Magnitude) or 0
					lbl.Text = string.format("%s <font color=\"#00FFAA\">[%dm]</font>\n<font color=\"#80E5FF\">HP: %d</font>", plr.DisplayName, dist, math.floor(hum.Health))
				end
			end
		end
	end

	for plr, data in pairs(State.ESPObjects) do
		if not plr.Parent or not plr.Character or not plr.Character:FindFirstChild("HumanoidRootPart") then
			if data.Highlight then pcall(function() data.Highlight:Destroy() end) end
			if data.Billboard then pcall(function() data.Billboard:Destroy() end) end
			State.ESPObjects[plr] = nil
		end
	end
end

--========================================================
-- PARLAYAN TAŞ / KRİSTAL KİLİTLEME & VURMA SİSTEMİ
--========================================================

local CrystalKeywords = {
	"crystal", "stone", "gem", "shard", "core", "orb", "node",
	"rock", "relic", "frost", "ice", "heart", "ymir", "eye", "brain",
	"statue", "glow", "glowing", "boss", "target", "hp", "health", "break"
}

local function HasHealthOrDamageGui(obj)
	for _, desc in ipairs(obj:GetDescendants()) do
		if desc:IsA("TextLabel") or desc:IsA("TextButton") then
			local txt = string.lower(desc.Text or "")
			if tonumber(txt) or string.find(txt, "hp", 1, true) or string.find(txt, "/", 1, true) then
				return true
			end
		end
	end
	return false
end

local function IsPotentialCrystalTarget(obj)
	if not obj or not obj.Parent then return false end
	local lower = string.lower(obj.Name)

	if Players:GetPlayerFromCharacter(obj) or Players:GetPlayerFromCharacter(obj.Parent) then
		return false
	end

	if obj:IsA("BasePart") then
		if obj.Size.Magnitude > 220 or obj.Size.Magnitude < 1.2 then
			return false
		end

		local matchesName = false
		for _, kw in ipairs(CrystalKeywords) do
			if string.find(lower, kw, 1, true) then
				matchesName = true
				break
			end
		end

		local isGlowing = (
			obj.Material == Enum.Material.Neon or
			obj.Material == Enum.Material.Glass or
			obj.Material == Enum.Material.ForceField
		)
		local hasInteract = (
			obj:FindFirstChildOfClass("ClickDetector") or
			obj:FindFirstChildOfClass("ProximityPrompt") or
			obj:FindFirstChildOfClass("TouchTransmitter")
		)

		if matchesName or isGlowing or hasInteract or HasHealthOrDamageGui(obj) then
			return true
		end
	elseif obj:IsA("Model") then
		for _, kw in ipairs(CrystalKeywords) do
			if string.find(lower, kw, 1, true) then
				return true
			end
		end
		if HasHealthOrDamageGui(obj) then
			return true
		end
	end

	return false
end

local function GetTargetPart(obj)
	if not obj then return nil end
	if obj:IsA("BasePart") then return obj end
	if obj:IsA("Model") then
		local bestPart = obj.PrimaryPart
		local bestScore = -1
		for _, p in ipairs(obj:GetDescendants()) do
			if p:IsA("BasePart") then
				local score = p.Size.Magnitude
				if p.Material == Enum.Material.Neon then score += 25 end
				if p:FindFirstChildOfClass("TouchTransmitter") then score += 15 end
				if score > bestScore then
					bestScore = score
					bestPart = p
				end
			end
		end
		return bestPart or obj:FindFirstChildWhichIsA("BasePart", true)
	end
	return nil
end

local function RestoreExpandedParts()
	for part, orig in pairs(State.ExpandedParts) do
		if part and part.Parent then
			pcall(function()
				part.Size = orig.Size
				part.Transparency = orig.Transparency
			end)
		end
	end
	State.ExpandedParts = {}
end

local function ExpandPartHitbox(part)
	if not part or not part:IsA("BasePart") or State.ExpandedParts[part] then return end
	if part.Size.Magnitude > 65 then return end
	pcall(function()
		State.ExpandedParts[part] = {
			Size = part.Size,
			Transparency = part.Transparency
		}
		part.Size = Vector3.new(
			math.clamp(part.Size.X * 2.8, 10, 30),
			math.clamp(part.Size.Y * 2.8, 10, 30),
			math.clamp(part.Size.Z * 2.8, 10, 30)
		)
		part.Transparency = math.min(part.Transparency, 0.45)
	end)
end

local function FindCrystalTargets()
	local _, hrp = GetChar()
	local origin = hrp and hrp.Position or Camera.CFrame.Position
	local list = {}
	local seen = {}

	for _, desc in ipairs(Workspace:GetDescendants()) do
		if not seen[desc] and IsPotentialCrystalTarget(desc) then
			local part = GetTargetPart(desc)
			if part and part.Parent and not seen[part] then
				seen[desc] = true
				seen[part] = true
				local dist = (part.Position - origin).Magnitude
				if dist < 260 then
					table.insert(list, {Object = desc, Part = part, Dist = dist})
				end
			end
		end
	end

	table.sort(list, function(a, b)
		return a.Dist < b.Dist
	end)

	return list
end

local function TriggerTargetInteractions(obj, part, hrp)
	local cd = (obj and obj:FindFirstChildOfClass("ClickDetector")) or (part and part:FindFirstChildOfClass("ClickDetector"))
	if cd and fireclickdetector then
		pcall(function() fireclickdetector(cd) end)
	end

	local pp = (obj and obj:FindFirstChildOfClass("ProximityPrompt")) or (part and part:FindFirstChildOfClass("ProximityPrompt"))
	if pp and fireproximityprompt then
		pcall(function() fireproximityprompt(pp) end)
	end

	if part and hrp and firetouchinterest then
		pcall(function()
			firetouchinterest(hrp, part, 0)
			task.wait(0.02)
			firetouchinterest(hrp, part, 1)
		end)
	end

	local char = LocalPlayer.Character
	if char then
		for _, item in ipairs(char:GetChildren()) do
			if item:IsA("Tool") then
				pcall(function() item:Activate() end)
			end
		end
		local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
		if backpack and not char:FindFirstChildOfClass("Tool") then
			local firstTool = backpack:FindFirstChildOfClass("Tool")
			if firstTool then
				pcall(function() firstTool.Parent = char end)
			end
		end
	end

	if Config.CrystalAutoClick then
		SafeClick()
	end
end

local function StepCrystalAssist()
	if not Config.CrystalAssist then
		State.LockedTarget = nil
		RestoreExpandedParts()
		return
	end

	local targets = FindCrystalTargets()
	if #targets == 0 then
		State.LockedTarget = nil
		return
	end

	local chosen = nil
	if State.LockedTarget and State.LockedTarget.Part and State.LockedTarget.Part.Parent then
		for _, item in ipairs(targets) do
			if item.Part == State.LockedTarget.Part and item.Dist < 140 then
				chosen = item
				break
			end
		end
	end

	if not chosen then
		chosen = targets[1]
		State.LockedTarget = chosen
	end

	local part = chosen and chosen.Part
	if not part or not part.Parent then
		State.LockedTarget = nil
		return
	end

	if Config.CrystalHitboxExpand then
		ExpandPartHitbox(part)
	end

	local char, hrp = GetChar()
	if char and hrp then
		if Config.CrystalAutoTP then
			local frontPos = part.Position + (part.CFrame.LookVector * 4.5) + Vector3.new(0, 1.0, 0)
			pcall(function()
				char:PivotTo(CFrame.new(frontPos, part.Position))
				hrp.AssemblyLinearVelocity = Vector3.zero
			end)
		end

		pcall(function()
			Camera.CFrame = CFrame.new(Camera.CFrame.Position, part.Position)
		end)
	end

	TriggerTargetInteractions(chosen.Object, part, hrp)
end

--========================================================
-- WORLD 5 / KARLI BÖLGE YARDIMCISI
--========================================================

local function StepWorld5Assist()
	if not Config.World5Assist then return end
	local char, hrp = GetChar()
	if not char or not hrp then return end

	local aiFolder = Workspace:FindFirstChild("AI") or Workspace
	local closestNPC = nil
	local bestDist = math.huge

	for _, model in ipairs(aiFolder:GetChildren()) do
		if model:IsA("Model") and not Players:GetPlayerFromCharacter(model) then
			local hum = model:FindFirstChildOfClass("Humanoid")
			local mHRP = model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart
			if hum and hum.Health > 0 and mHRP then
				local d = (mHRP.Position - hrp.Position).Magnitude
				if d < bestDist then
					bestDist = d
					closestNPC = {Model = model, HRP = mHRP, Hum = hum}
				end
			end
		end
	end

	if closestNPC and closestNPC.HRP then
		pcall(function()
			local targetCF = CFrame.new(closestNPC.HRP.Position - Vector3.new(0, 0, 5), closestNPC.HRP.Position)
			char:PivotTo(targetCF)
			hrp.AssemblyLinearVelocity = Vector3.zero
		end)
		local tool = char:FindFirstChildOfClass("Tool")
		if tool then pcall(function() tool:Activate() end) end
		SafeClick()
	end
end

--========================================================
-- ARKA PLAN DÖNGÜLERİ
--========================================================

task.spawn(function()
	while task.wait(0.25) do
		if Config.PlayerESP then
			pcall(UpdatePlayerESP)
		elseif next(State.ESPObjects) ~= nil then
			pcall(ClearPlayerESP)
		end
	end
end)

task.spawn(function()
	while task.wait(0.12) do
		if Config.CrystalAssist then
			pcall(StepCrystalAssist)
		end
		if Config.World5Assist then
			pcall(StepWorld5Assist)
		end
	end
end)

task.spawn(function()
	while task.wait(15) do
		if Config.AntiAFK then
			pcall(function()
				VirtualUser:CaptureController()
				VirtualUser:ClickButton2(Vector2.new())
			end)
		end
	end
end)

LocalPlayer.CharacterAdded:Connect(function()
	StopFly()
	State.LockedTarget = nil
	State.ExpandedParts = {}
end)
--========================================================
-- BLACKHAT HUB | THANOS SIMULATOR (LEFT SIDEBAR SCROLL UI)
-- Author: blackhat
-- Part 2 (Large Scrollable Menu, Tabs on Left)
--========================================================

local old = PlayerGui:FindFirstChild("BLACKHAT_THANOS_UI")
if old then old:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BLACKHAT_THANOS_UI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

-- Büyük Ana Pencere
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.fromOffset(470, 340)
MainFrame.Position = UDim2.new(0.5, -235, 0.5, -170)
MainFrame.BackgroundColor3 = Color3.fromRGB(18, 20, 27)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 14)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(0, 225, 145)
MainStroke.Thickness = 1.6
MainStroke.Transparency = 0.25
MainStroke.Parent = MainFrame

-- Üst Bar
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, 0, 0, 52)
TopBar.BackgroundColor3 = Color3.fromRGB(26, 29, 39)
TopBar.BorderSizePixel = 0
TopBar.Parent = MainFrame
Instance.new("UICorner", TopBar).CornerRadius = UDim.new(0, 14)

local LogoBox = Instance.new("ImageLabel")
LogoBox.Size = UDim2.fromOffset(38, 38)
LogoBox.Position = UDim2.fromOffset(11, 7)
LogoBox.BackgroundColor3 = Color3.fromRGB(36, 40, 52)
LogoBox.BorderSizePixel = 0
LogoBox.ScaleType = Enum.ScaleType.Crop
LogoBox.Parent = TopBar
Instance.new("UICorner", LogoBox).CornerRadius = UDim.new(0, 19)
ApplyImage(LogoBox, MASK_ASSET_ID)

local TopTitle = Instance.new("TextLabel")
TopTitle.Size = UDim2.new(1, -120, 0, 22)
TopTitle.Position = UDim2.fromOffset(57, 7)
TopTitle.BackgroundTransparency = 1
TopTitle.Text = "BLACKHAT HUB <font color=\"#00FFAA\">• THANOS SIM</font>"
TopTitle.RichText = true
TopTitle.TextColor3 = Color3.new(1, 1, 1)
TopTitle.TextSize = 15
TopTitle.Font = Enum.Font.GothamBlack
TopTitle.TextXAlignment = Enum.TextXAlignment.Left
TopTitle.Parent = TopBar

local TopSub = Instance.new("TextLabel")
TopSub.Size = UDim2.new(1, -120, 0, 14)
TopSub.Position = UDim2.fromOffset(57, 29)
TopSub.BackgroundTransparency = 1
TopSub.Text = "Crystal Lock • World 5 & Movement"
TopSub.TextColor3 = Color3.fromRGB(160, 168, 188)
TopSub.TextSize = 10
TopSub.Font = Enum.Font.GothamMedium
TopSub.TextXAlignment = Enum.TextXAlignment.Left
TopSub.Parent = TopBar

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Size = UDim2.fromOffset(42, 34)
MinimizeBtn.Position = UDim2.new(1, -52, 0.5, -17)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(45, 49, 64)
MinimizeBtn.Text = "—"
MinimizeBtn.TextColor3 = Color3.new(1, 1, 1)
MinimizeBtn.TextSize = 15
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.Parent = TopBar
Instance.new("UICorner", MinimizeBtn).CornerRadius = UDim.new(0, 8)

-- Tekrar Açma Butonu
local OpenBtn = Instance.new("ImageButton")
OpenBtn.Size = UDim2.fromOffset(56, 56)
OpenBtn.Position = UDim2.new(0, 14, 0.5, -28)
OpenBtn.BackgroundColor3 = Color3.fromRGB(20, 22, 30)
OpenBtn.BorderSizePixel = 0
OpenBtn.Visible = false
OpenBtn.ZIndex = 50
OpenBtn.Parent = ScreenGui
Instance.new("UICorner", OpenBtn).CornerRadius = UDim.new(0, 14)

local OpenStroke = Instance.new("UIStroke")
OpenStroke.Color = Color3.fromRGB(0, 225, 145)
OpenStroke.Thickness = 1.6
OpenStroke.Parent = OpenBtn

local OpenImg = Instance.new("ImageLabel")
OpenImg.Size = UDim2.fromOffset(40, 40)
OpenImg.Position = UDim2.fromOffset(8, 8)
OpenImg.BackgroundTransparency = 1
OpenImg.ScaleType = Enum.ScaleType.Crop
OpenImg.Parent = OpenBtn
ApplyImage(OpenImg, MASK_ASSET_ID)

MinimizeBtn.MouseButton1Click:Connect(function()
	MainFrame.Visible = false
	OpenBtn.Visible = true
end)

OpenBtn.MouseButton1Click:Connect(function()
	MainFrame.Visible = true
	OpenBtn.Visible = false
end)

-- Sürükleme Desteği
do
	local dragging, dragStart, startPos
	TopBar.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = MainFrame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then dragging = false end
			end)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
end

-- SOL MENÜ (Sekmeler Solda)
local LeftSidebar = Instance.new("Frame")
LeftSidebar.Name = "LeftSidebar"
LeftSidebar.Size = UDim2.new(0, 128, 1, -64)
LeftSidebar.Position = UDim2.fromOffset(10, 58)
LeftSidebar.BackgroundColor3 = Color3.fromRGB(23, 26, 35)
LeftSidebar.BorderSizePixel = 0
LeftSidebar.Parent = MainFrame
Instance.new("UICorner", LeftSidebar).CornerRadius = UDim.new(0, 10)

local SideList = Instance.new("UIListLayout")
SideList.Padding = UDim.new(0, 8)
SideList.HorizontalAlignment = Enum.HorizontalAlignment.Center
SideList.Parent = LeftSidebar

local SidePad = Instance.new("UIPadding")
SidePad.PaddingTop = UDim.new(0, 10)
SidePad.PaddingLeft = UDim.new(0, 8)
SidePad.PaddingRight = UDim.new(0, 8)
SidePad.Parent = LeftSidebar

-- SAĞ KAYDIRILABİLİR İÇERİK ALANI
local ContentHolder = Instance.new("Frame")
ContentHolder.Size = UDim2.new(1, -154, 1, -64)
ContentHolder.Position = UDim2.fromOffset(144, 58)
ContentHolder.BackgroundColor3 = Color3.fromRGB(21, 24, 32)
ContentHolder.BorderSizePixel = 0
ContentHolder.Parent = MainFrame
Instance.new("UICorner", ContentHolder).CornerRadius = UDim.new(0, 10)

local Tabs = {}
local ScrollPages = {}

local function SelectTab(name)
	for pName, page in pairs(ScrollPages) do
		page.Visible = (pName == name)
	end
	for tName, btn in pairs(Tabs) do
		local isActive = (tName == name)
		btn.BackgroundColor3 = isActive and Color3.fromRGB(0, 165, 105) or Color3.fromRGB(34, 38, 50)
		btn.TextColor3 = isActive and Color3.new(1, 1, 1) or Color3.fromRGB(175, 182, 202)
	end
end

local function CreateSideTab(name, label)
	local tabBtn = Instance.new("TextButton")
	tabBtn.Size = UDim2.new(1, 0, 0, 42)
	tabBtn.BackgroundColor3 = Color3.fromRGB(34, 38, 50)
	tabBtn.BorderSizePixel = 0
	tabBtn.Text = label
	tabBtn.TextColor3 = Color3.fromRGB(175, 182, 202)
	tabBtn.TextSize = 12
	tabBtn.Font = Enum.Font.GothamBold
	tabBtn.Parent = LeftSidebar
	Instance.new("UICorner", tabBtn).CornerRadius = UDim.new(0, 8)

	local scroll = Instance.new("ScrollingFrame")
	scroll.Name = name .. "Scroll"
	scroll.Size = UDim2.new(1, -10, 1, -10)
	scroll.Position = UDim2.fromOffset(5, 5)
	scroll.BackgroundTransparency = 1
	scroll.BorderSizePixel = 0
	scroll.ScrollBarThickness = 5
	scroll.ScrollBarImageColor3 = Color3.fromRGB(0, 225, 145)
	scroll.ScrollingDirection = Enum.ScrollingDirection.Y
	scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
	scroll.CanvasSize = UDim2.fromOffset(0, 0)
	scroll.Visible = false
	scroll.Parent = ContentHolder

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 8)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = scroll

	local pad = Instance.new("UIPadding")
	pad.PaddingTop = UDim.new(0, 4)
	pad.PaddingBottom = UDim.new(0, 12)
	pad.PaddingLeft = UDim.new(0, 4)
	pad.PaddingRight = UDim.new(0, 8)
	pad.Parent = scroll

	tabBtn.MouseButton1Click:Connect(function()
		SelectTab(name)
	end)

	Tabs[name] = tabBtn
	ScrollPages[name] = scroll
	return scroll
end

local function MakeToggle(parent, text, initialOn, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, 0, 0, 42)
	btn.BackgroundColor3 = initialOn and Color3.fromRGB(0, 160, 100) or Color3.fromRGB(36, 40, 52)
	btn.BorderSizePixel = 0
	btn.Text = text .. ": " .. (initialOn and "ON" or "OFF")
	btn.TextColor3 = Color3.new(1, 1, 1)
	btn.TextSize = 12
	btn.Font = Enum.Font.GothamBold
	btn.Parent = parent
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

	local state = initialOn
	btn.MouseButton1Click:Connect(function()
		state = not state
		btn.Text = text .. ": " .. (state and "ON" or "OFF")
		btn.BackgroundColor3 = state and Color3.fromRGB(0, 160, 100) or Color3.fromRGB(36, 40, 52)
		callback(state)
	end)
	return btn
end

local function MakeStep(parent, label, getVal, step, minV, maxV, onChange)
	local box = Instance.new("Frame")
	box.Size = UDim2.new(1, 0, 0, 42)
	box.BackgroundColor3 = Color3.fromRGB(30, 34, 45)
	box.BorderSizePixel = 0
	box.Parent = parent
	Instance.new("UICorner", box).CornerRadius = UDim.new(0, 8)

	local txt = Instance.new("TextLabel")
	txt.Size = UDim2.new(1, -96, 1, 0)
	txt.Position = UDim2.fromOffset(12, 0)
	txt.BackgroundTransparency = 1
	txt.Text = label .. ": " .. tostring(getVal())
	txt.TextColor3 = Color3.fromRGB(235, 238, 246)
	txt.TextSize = 12
	txt.Font = Enum.Font.GothamBold
	txt.TextXAlignment = Enum.TextXAlignment.Left
	txt.Parent = box

	local plus = Instance.new("TextButton")
	plus.Size = UDim2.fromOffset(38, 28)
	plus.Position = UDim2.new(1, -86, 0.5, -14)
	plus.BackgroundColor3 = Color3.fromRGB(45, 150, 95)
	plus.Text = "+"
	plus.TextColor3 = Color3.new(1, 1, 1)
	plus.TextSize = 15
	plus.Font = Enum.Font.GothamBlack
	plus.Parent = box
	Instance.new("UICorner", plus).CornerRadius = UDim.new(0, 6)

	local minus = Instance.new("TextButton")
	minus.Size = UDim2.fromOffset(38, 28)
	minus.Position = UDim2.new(1, -44, 0.5, -14)
	minus.BackgroundColor3 = Color3.fromRGB(175, 50, 65)
	minus.Text = "-"
	minus.TextColor3 = Color3.new(1, 1, 1)
	minus.TextSize = 15
	minus.Font = Enum.Font.GothamBlack
	minus.Parent = box
	Instance.new("UICorner", minus).CornerRadius = UDim.new(0, 6)

	plus.MouseButton1Click:Connect(function()
		local nv = math.clamp(getVal() + step, minV, maxV)
		onChange(nv)
		txt.Text = label .. ": " .. tostring(nv)
	end)

	minus.MouseButton1Click:Connect(function()
		local nv = math.clamp(getVal() - step, minV, maxV)
		onChange(nv)
		txt.Text = label .. ": " .. tostring(nv)
	end)
end

-- Sekmeler (Sol Tarafta)
local SnowTab = CreateSideTab("Snow", "Snow / Stone")
local MoveTab = CreateSideTab("Move", "Move")
local MiscTab = CreateSideTab("Misc", "ESP / Misc")

-- SNOW / STONE ÖZELLİKLERİ
MakeToggle(SnowTab, "Crystal Hit Assist", Config.CrystalAssist, function(v)
	Config.CrystalAssist = v
	if not v then
		State.LockedTarget = nil
		RestoreExpandedParts()
	end
end)

MakeToggle(SnowTab, "Crystal Auto TP", Config.CrystalAutoTP, function(v)
	Config.CrystalAutoTP = v
end)

MakeToggle(SnowTab, "Crystal Hitbox Expand", Config.CrystalHitboxExpand, function(v)
	Config.CrystalHitboxExpand = v
	if not v then RestoreExpandedParts() end
end)

MakeToggle(SnowTab, "Crystal Auto Click", Config.CrystalAutoClick, function(v)
	Config.CrystalAutoClick = v
end)

MakeToggle(SnowTab, "World 5 Auto Assist", Config.World5Assist, function(v)
	Config.World5Assist = v
end)

-- MOVE ÖZELLİKLERİ
MakeToggle(MoveTab, "Fly", Config.Fly, function(v)
	Config.Fly = v
	if v then StartFly() else StopFly() end
end)

MakeStep(MoveTab, "Fly Speed", function() return Config.FlySpeed end, 15, 15, 250, function(v)
	Config.FlySpeed = v
end)

MakeToggle(MoveTab, "Speed Hack", Config.SpeedHack, function(v)
	Config.SpeedHack = v
	local _, _, hum = GetChar()
	if hum then hum.WalkSpeed = v and Config.WalkSpeed or 16 end
end)

MakeStep(MoveTab, "Walk Speed", function() return Config.WalkSpeed end, 8, 16, 200, function(v)
	Config.WalkSpeed = v
end)

MakeToggle(MoveTab, "Noclip", Config.Noclip, function(v)
	Config.Noclip = v
end)

-- ESP / MISC ÖZELLİKLERİ
MakeToggle(MiscTab, "Player ESP", Config.PlayerESP, function(v)
	Config.PlayerESP = v
	if v then UpdatePlayerESP() else ClearPlayerESP() end
end)

MakeToggle(MiscTab, "Anti AFK", Config.AntiAFK, function(v)
	Config.AntiAFK = v
end)

SelectTab("Snow")
print("[Blackhat Hub] Thanos Simulator Left-Sidebar Scroll UI Loaded!")

