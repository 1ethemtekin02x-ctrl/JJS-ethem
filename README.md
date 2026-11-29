--========================================================
-- BLACKHAT HUB | THANOS SIMULATOR (1-25 SCALE + CLEAN CORE)
-- Author: blackhat
-- Part 1 (Core Logic, Movement, Player TP, Hitbox & ESP)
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

local Config = {
	Fly = false,
	FlySpeed = 3,          -- 1 - 25 arası (Infinite Yield tarzı seviye)
	SpeedHack = false,
	WalkSpeed = 3,         -- 1 - 25 arası
	InfiniteJump = false,
	Noclip = false,
	AutoHit = false,
	HitboxVisual = false,
	PlayerESP = false,
	AntiAFK = true
}

local State = {
	BodyGyro = nil,
	BodyVelocity = nil,
	ESPObjects = {},
	HitboxBoxes = {},
	TpIndex = 0,
	LastClick = 0
}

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
		task.wait(0.75)
		if imgObject.IsLoaded == false then
			imgObject.Image = "rbxthumb://type=Asset&id=" .. cleanId .. "&w=420&h=420"
		end
	end)
end

local function GetWalkSpeedValue()
	local lvl = math.clamp(tonumber(Config.WalkSpeed) or 1, 1, 25)
	return 16 + ((lvl - 1) * 10) -- 1: 16, 3: 36, 10: 106, 25: 256
end

local function GetFlySpeedValue()
	local lvl = math.clamp(tonumber(Config.FlySpeed) or 1, 1, 25)
	return lvl * 16 -- 1: 16, 3: 48, 10: 160, 25: 400
end

local function SafeClick()
	local now = os.clock()
	if now - State.LastClick < 0.08 then return end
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
	bg.Name = "BlackhatFlyGyro"
	bg.P = 9e4
	bg.maxTorque = Vector3.new(9e9, 9e9, 9e9)
	bg.cframe = hrp.CFrame
	bg.Parent = hrp

	local bv = Instance.new("BodyVelocity")
	bv.Name = "BlackhatFlyVel"
	bv.velocity = Vector3.zero
	bv.maxForce = Vector3.new(9e9, 9e9, 9e9)
	bv.Parent = hrp

	State.BodyGyro = bg
	State.BodyVelocity = bv
end

UserInputService.JumpRequest:Connect(function()
	if not Config.InfiniteJump then return end
	local _, _, hum = GetChar()
	if hum and hum.Health > 0 then
		pcall(function()
			hum:ChangeState(Enum.HumanoidStateType.Jumping)
		end)
	end
end)

local function TeleportToNextPlayer()
	local others = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
			local hum = plr.Character:FindFirstChildOfClass("Humanoid")
			if hrp and (not hum or hum.Health > 0) then
				table.insert(others, {Player = plr, HRP = hrp})
			end
		end
	end

	if #others == 0 then
		return false, "Oyuncu yok"
	end

	State.TpIndex += 1
	if State.TpIndex > #others then
		State.TpIndex = 1
	end

	local chosen = others[State.TpIndex]
	local char, hrp = GetChar()
	if not char or not hrp then return false, "Karakter yok" end

	local targetPos = chosen.HRP.Position - (chosen.HRP.CFrame.LookVector * 4) + Vector3.new(0, 1, 0)
	pcall(function()
		local wasFly = Config.Fly
		if wasFly then StopFly() end
		char:PivotTo(CFrame.new(targetPos, chosen.HRP.Position))
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
		if wasFly then
			task.wait(0.04)
			StartFly()
		end
	end)

	return true, chosen.Player.DisplayName
end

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
		local ws = GetWalkSpeedValue()
		if hum.WalkSpeed ~= ws then
			hum.WalkSpeed = ws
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
			local dir = Vector3.zero

			if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir += camCF.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir -= camCF.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir += camCF.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir -= camCF.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.new(0, 1, 0) end
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.new(0, 1, 0) end

			if dir.Magnitude == 0 and hum and hum.MoveDirection.Magnitude > 0 then
				local flatLook = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z)
				if flatLook.Magnitude > 0 then
					flatLook = flatLook.Unit
					local rightVec = flatLook:Cross(Vector3.new(0, 1, 0))
					local fAmt = hum.MoveDirection:Dot(flatLook)
					local rAmt = hum.MoveDirection:Dot(rightVec)
					dir = (flatLook * fAmt) + (rightVec * rAmt) + Vector3.new(0, camCF.LookVector.Y * fAmt, 0)
				end
			end

			if hum and hum.Jump then
				dir += Vector3.new(0, 1, 0)
			end

			if dir.Magnitude > 0 then
				dir = dir.Unit
			end

			State.BodyGyro.cframe = CFrame.new(hrp.Position, hrp.Position + camCF.LookVector)
			State.BodyVelocity.velocity = dir * GetFlySpeedValue()
		end
	elseif State.BodyGyro or State.BodyVelocity then
		StopFly()
	end
end)

local function ClearHitboxVisuals()
	for part, box in pairs(State.HitboxBoxes) do
		if box then pcall(function() box:Destroy() end) end
		State.HitboxBoxes[part] = nil
	end
end

local function IsHitboxPart(p)
	if not p or not p:IsA("BasePart") or not p.Parent then return false end
	local char = LocalPlayer.Character
	if char and p:IsDescendantOf(char) then return false end
	local n = string.lower(p.Name)
	local pn = string.lower(p.Parent.Name)
	if n == "humanoidrootpart" or string.find(n, "hitbox", 1, true)
		or string.find(n, "crystal", 1, true) or string.find(n, "stone", 1, true)
		or string.find(pn, "crystal", 1, true) or string.find(pn, "stone", 1, true) then
		return true
	end
	return false
end

local function UpdateHitboxVisuals()
	if not Config.HitboxVisual then
		ClearHitboxVisuals()
		return
	end

	local seen = {}
	for _, desc in ipairs(Workspace:GetDescendants()) do
		if IsHitboxPart(desc) then
			seen[desc] = true
			if not State.HitboxBoxes[desc] then
				local box = Instance.new("SelectionBox")
				box.Name = "BlackhatHitboxBox"
				box.Adornee = desc
				box.Color3 = Color3.fromRGB(0, 255, 170)
				box.LineThickness = 0.04
				box.SurfaceTransparency = 0.85
				box.SurfaceColor3 = Color3.fromRGB(0, 220, 140)
				box.Parent = desc
				State.HitboxBoxes[desc] = box
			end
		end
	end

	for part, box in pairs(State.HitboxBoxes) do
		if not seen[part] or not part.Parent then
			if box then pcall(function() box:Destroy() end) end
			State.HitboxBoxes[part] = nil
		end
	end
end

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

task.spawn(function()
	while task.wait(0.14) do
		if Config.AutoHit then
			local char = LocalPlayer.Character
			if char then
				local tool = char:FindFirstChildOfClass("Tool")
				if tool then pcall(function() tool:Activate() end) end
			end
			SafeClick()
		end
	end
end)

task.spawn(function()
	while task.wait(0.30) do
		if Config.PlayerESP then
			pcall(UpdatePlayerESP)
		elseif next(State.ESPObjects) ~= nil then
			pcall(ClearPlayerESP)
		end
		if Config.HitboxVisual then
			pcall(UpdateHitboxVisuals)
		elseif next(State.HitboxBoxes) ~= nil then
			pcall(ClearHitboxVisuals)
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
	ClearHitboxVisuals()
end)
--========================================================
-- BLACKHAT HUB | THANOS SIMULATOR (1-25 SCALE + CLEAN UI)
-- Author: blackhat
-- Part 2 (Left Sidebar Scrollable Menu)
--========================================================

local old = PlayerGui:FindFirstChild("BLACKHAT_THANOS_UI")
if old then old:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BLACKHAT_THANOS_UI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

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
TopSub.Text = "1-25 Speed/Fly • Player TP • Hitbox"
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

local function MakeActionButton(parent, text, onClick)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, 0, 0, 42)
	btn.BackgroundColor3 = Color3.fromRGB(42, 48, 66)
	btn.BorderSizePixel = 0
	btn.Text = text
	btn.TextColor3 = Color3.new(1, 1, 1)
	btn.TextSize = 12
	btn.Font = Enum.Font.GothamBold
	btn.Parent = parent
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

	btn.MouseButton1Click:Connect(function()
		onClick(btn)
	end)
	return btn
end

local function MakeStep1To25(parent, label, getVal, onChange)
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
	txt.Text = label .. ": " .. tostring(getVal()) .. " / 25"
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
		local nv = math.clamp(getVal() + 1, 1, 25)
		onChange(nv)
		txt.Text = label .. ": " .. tostring(nv) .. " / 25"
	end)

	minus.MouseButton1Click:Connect(function()
		local nv = math.clamp(getVal() - 1, 1, 25)
		onChange(nv)
		txt.Text = label .. ": " .. tostring(nv) .. " / 25"
	end)
end

local MoveTab = CreateSideTab("Move", "Move")
local TpTab = CreateSideTab("TP", "Player TP")
local VisualTab = CreateSideTab("Visual", "Visual")

MakeToggle(MoveTab, "Fly", Config.Fly, function(v)
	Config.Fly = v
	if v then StartFly() else StopFly() end
end)

MakeStep1To25(MoveTab, "Fly Speed", function() return Config.FlySpeed end, function(v)
	Config.FlySpeed = v
end)

MakeToggle(MoveTab, "Speed Hack", Config.SpeedHack, function(v)
	Config.SpeedHack = v
	local _, _, hum = GetChar()
	if hum then hum.WalkSpeed = v and GetWalkSpeedValue() or 16 end
end)

MakeStep1To25(MoveTab, "Walk Speed", function() return Config.WalkSpeed end, function(v)
	Config.WalkSpeed = v
	if Config.SpeedHack then
		local _, _, hum = GetChar()
		if hum then hum.WalkSpeed = GetWalkSpeedValue() end
	end
end)

MakeToggle(MoveTab, "Infinite Jump", Config.InfiniteJump, function(v)
	Config.InfiniteJump = v
end)

MakeToggle(MoveTab, "Noclip", Config.Noclip, function(v)
	Config.Noclip = v
end)

MakeActionButton(TpTab, "TP to Next Player", function(btn)
	local ok, info = TeleportToNextPlayer()
	btn.Text = ok and ("TP: " .. info) or info
	task.delay(1.2, function()
		if btn and btn.Parent then btn.Text = "TP to Next Player" end
	end)
end)

MakeToggle(VisualTab, "Hitbox Visualizer", Config.HitboxVisual, function(v)
	Config.HitboxVisual = v
	if v then UpdateHitboxVisuals() else ClearHitboxVisuals() end
end)

MakeToggle(VisualTab, "Player ESP", Config.PlayerESP, function(v)
	Config.PlayerESP = v
	if v then UpdatePlayerESP() else ClearPlayerESP() end
end)

MakeToggle(VisualTab, "Auto Click / Hit", Config.AutoHit, function(v)
	Config.AutoHit = v
end)

MakeToggle(VisualTab, "Anti AFK", Config.AntiAFK, function(v)
	Config.AntiAFK = v
end)

SelectTab("Move")
print("[Blackhat Hub] 1-25 Scale + Player TP + Hitbox Loaded!")
