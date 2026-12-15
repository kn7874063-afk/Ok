# Ok
Kookokoowjiwiwi
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Thay số 0 bên dưới bằng Asset ID ảnh bạn đã tải lên Roblox
local MEME_ASSET_ID = "rbxassetid://0"

-- Khối hút chính và thanh chỉ hướng nhìn phía trước
local pullCore = Instance.new("Part")
pullCore.Name = "ClientPullCore"
pullCore.Shape = Enum.PartType.Ball
pullCore.Size = Vector3.new(2.4, 2.4, 2.4)
pullCore.Material = Enum.Material.Neon
pullCore.Color = Color3.fromRGB(239, 68, 68)
pullCore.Anchored = true
pullCore.CanCollide = false
pullCore.Parent = workspace

local aimPointer = Instance.new("Part")
aimPointer.Name = "CoreAimPointer"
aimPointer.Size = Vector3.new(0.45, 0.45, 3.2)
aimPointer.Material = Enum.Material.Neon
aimPointer.Color = Color3.fromRGB(250, 204, 21)
aimPointer.Anchored = true
aimPointer.CanCollide = false
aimPointer.Parent = workspace

local menuEnabled = true
local runInBackground = true
local pulling = false
local suctionAll = false
local orbitMode = true
local spinClockwise = true
local pushMode = false
local aimForwardMode = false
local clickMoveCore = false
local lookFollowCam = false
local trackCore = false
local wideRange = true
local superPower = true

local normalRadius = 50
local wideRadius = 100
local suctionAllRadius = 160
local orbitRadius = 10
local orbit360Speed = 135
local maxPartsPerStep = 260
local suctionAllMaxParts = 450
local basePullSpeed = 240
local superPullSpeed = 360
local moveSpeed = 30
local turnSpeed = 2.4
local clickRayDistance = 260
local clickAirDistance = 65
local clickHoverOffsetY = 1.5

-- Cấu hình góc nhìn thoải mái khi theo dõi khối hút
local trackBackDistance = 16
local trackHeightOffset = 6.5
local trackLookAhead = 4.5
local trackSmoothSpeed = 9

local coreYaw = 0
local corePitch = 0
local draggingTitle = false
local smoothCamCF = nil

local DirState = {
	Forward = false,
	Back = false,
	Left = false,
	Right = false,
	StrafeLeft = false,
	StrafeRight = false,
	TurnLeft = false,
	TurnRight = false,
	LookUp = false,
	LookDown = false
}

local function getCoreLookCF()
	local rot = CFrame.Angles(0, coreYaw, 0) * CFrame.Angles(corePitch, 0, 0)
	return CFrame.new(pullCore.Position) * rot
end

local function syncPointer()
	if not pullCore or not pullCore.Parent then
		aimPointer.Transparency = 1
		return
	end
	aimPointer.Transparency = 0
	aimPointer.CFrame = getCoreLookCF() * CFrame.new(0, 0, -2.4)
end

local function expandSimulationRadius()
	pcall(function()
		if typeof(setsimulationradius) == "function" then
			setsimulationradius(5000, 5000)
		end
	end)
	pcall(function()
		if typeof(sethiddenproperty) == "function" then
			sethiddenproperty(LocalPlayer, "SimulationRadius", 5000)
			sethiddenproperty(LocalPlayer, "MaxSimulationRadius", 5000)
		end
	end)
end

local function isPlayerCharacterPart(part)
	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		if char and part:IsDescendantOf(char) then
			return true
		end
	end
	return false
end

local function canPullPart(part)
	if not part or not part:IsA("BasePart") then return false end
	if part.Anchored then return false end
	if part == pullCore or part == aimPointer then return false end
	if isPlayerCharacterPart(part) then return false end
	return true
end

local function applyPartVelocity(part, vel)
	pcall(function()
		if part.AssemblyLinearVelocity ~= vel then
			part.AssemblyLinearVelocity = vel
		end
	end)
end

local function moveCoreToScreenPoint(screenPos)
	local unitRay = Camera:ViewportPointToRay(screenPos.X, screenPos.Y)
	local rayParams = RaycastParams.new()
	rayParams.FilterType = Enum.RaycastFilterType.Exclude
	local ignoreList = {pullCore, aimPointer}
	if LocalPlayer.Character then
		table.insert(ignoreList, LocalPlayer.Character)
	end
	rayParams.FilterDescendantsInstances = ignoreList

	local hit = workspace:Raycast(unitRay.Origin, unitRay.Direction * clickRayDistance, rayParams)
	if hit then
		pullCore.Position = hit.Position + Vector3.new(0, clickHoverOffsetY, 0)
	else
		pullCore.Position = unitRay.Origin + unitRay.Direction * clickAirDistance
	end
	aimForwardMode = false
end

local function getSafeGuiParent()
	if typeof(gethui) == "function" then
		local ok, res = pcall(gethui)
		if ok and typeof(res) == "Instance" then
			return res
		end
	end
	local okCore, coreGui = pcall(function()
		return game:GetService("CoreGui")
	end)
	if okCore and coreGui then
		local testGui = Instance.new("ScreenGui")
		local canUseCore = pcall(function()
			testGui.Parent = coreGui
		end)
		testGui:Destroy()
		if canUseCore then
			return coreGui
		end
	end
	return LocalPlayer:WaitForChild("PlayerGui")
end

local function restoreCamera()
	smoothCamCF = nil
	pcall(function()
		Camera.CameraType = Enum.CameraType.Custom
		local char = LocalPlayer.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if hum then
			Camera.CameraSubject = hum
		end
	end)
end

local parentTarget = getSafeGuiParent()
local oldGui = parentTarget:FindFirstChild("DeltaPullMenu_Clean")
if oldGui then
	oldGui:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "DeltaPullMenu_Clean"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 2147483647
gui.Enabled = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = parentTarget

local powerBtn = Instance.new("TextButton")
powerBtn.Name = "PowerToggleBtn"
powerBtn.Size = UDim2.new(0, 114, 0, 34)
powerBtn.Position = UDim2.new(0.03, 0, 0.14, 0)
powerBtn.BackgroundColor3 = Color3.fromRGB(22, 163, 74)
powerBtn.Text = "Menu: MỞ"
powerBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
powerBtn.Font = Enum.Font.GothamBold
powerBtn.TextSize = 12
powerBtn.ZIndex = 10
powerBtn.Parent = gui
Instance.new("UICorner", powerBtn).CornerRadius = UDim.new(0, 8)

local frame = Instance.new("Frame")
frame.Name = "MainPanel"
frame.Size = UDim2.new(0, 236, 0, 286)
frame.Position = UDim2.new(0.03, 0, 0.21, 0)
frame.BackgroundColor3 = Color3.fromRGB(18, 20, 28)
frame.BorderSizePixel = 0
frame.Visible = true
frame.ClipsDescendants = true
frame.ZIndex = 5
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 12)

local frameStroke = Instance.new("UIStroke")
frameStroke.Color = Color3.fromRGB(51, 65, 85)
frameStroke.Thickness = 1
frameStroke.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 32)
title.BackgroundColor3 = Color3.fromRGB(30, 35, 48)
title.BorderSizePixel = 0
title.Text = "  Pull Core Menu  •  Kéo / Vuốt"
title.TextColor3 = Color3.fromRGB(248, 250, 252)
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.TextSize = 12
title.ZIndex = 6
title.Parent = frame
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 12)

local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Name = "MenuScroll"
scrollFrame.Size = UDim2.new(1, -12, 1, -40)
scrollFrame.Position = UDim2.new(0, 6, 0, 36)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 0
scrollFrame.ScrollBarThickness = 4
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(100, 116, 139)
scrollFrame.ScrollingDirection = Enum.ScrollingDirection.Y
scrollFrame.ElasticBehavior = Enum.ElasticBehavior.Always
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 690)
scrollFrame.ZIndex = 6
scrollFrame.Parent = frame

local memeBox = Instance.new("ImageLabel")
memeBox.Name = "MemeBanner"
memeBox.Size = UDim2.new(0.98, 0, 0, 86)
memeBox.Position = UDim2.new(0, 0, 0, 2)
memeBox.BackgroundColor3 = Color3.fromRGB(30, 41, 59)
memeBox.BorderSizePixel = 0
memeBox.Image = MEME_ASSET_ID
memeBox.ScaleType = Enum.ScaleType.Crop
memeBox.ZIndex = 7
memeBox.Parent = scrollFrame
Instance.new("UICorner", memeBox).CornerRadius = UDim.new(0, 8)

local function resetStates()
	for k in pairs(DirState) do
		DirState[k] = false
	end
end

powerBtn.Activated:Connect(function()
	menuEnabled = not menuEnabled
	frame.Visible = menuEnabled
	powerBtn.Text = menuEnabled and "Menu: MỞ" or "Menu: TẮT (NGẦM)"
	powerBtn.BackgroundColor3 = menuEnabled and Color3.fromRGB(22, 163, 74) or Color3.fromRGB(100, 116, 139)
	if not menuEnabled then
		resetStates()
	end
end)

local function makeSectionLabel(text, yPos)
	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(0.98, 0, 0, 18)
	lbl.Position = UDim2.new(0, 0, 0, yPos)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = Color3.fromRGB(148, 163, 184)
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Font = Enum.Font.GothamBold
	lbl.TextSize = 10
	lbl.ZIndex = 7
	lbl.Parent = scrollFrame
end

local function makeHoldBtn(text, pos, size, key, bgColor)
	local btn = Instance.new("TextButton")
	btn.Size = size
	btn.Position = pos
	btn.BackgroundColor3 = bgColor or Color3.fromRGB(39, 46, 63)
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 11
	btn.ZIndex = 7
	btn.Parent = scrollFrame
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)

	btn.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			DirState[key] = true
			btn.BackgroundColor3 = Color3.fromRGB(37, 99, 235)
		end
	end)

	btn.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			DirState[key] = false
			btn.BackgroundColor3 = bgColor or Color3.fromRGB(39, 46, 63)
		end
	end)
end

local function makeToggleBtn(text, yPos, bgColor)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0.98, 0, 0, 30)
	btn.Position = UDim2.new(0, 0, 0, yPos)
	btn.BackgroundColor3 = bgColor
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 11
	btn.ZIndex = 7
	btn.Parent = scrollFrame
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)
	return btn
end

-- Nhóm 1: Di chuyển vị trí tâm hút
makeSectionLabel("DI CHUYỂN TÂM HÚT", 94)
makeHoldBtn("Tiến", UDim2.new(0.33, 0, 0, 114), UDim2.new(0.32, 0, 0, 28), "Forward")
makeHoldBtn("Trái", UDim2.new(0.0, 0, 0, 146), UDim2.new(0.32, 0, 0, 28), "Left")
makeHoldBtn("Lùi", UDim2.new(0.33, 0, 0, 146), UDim2.new(0.32, 0, 0, 28), "Back")
makeHoldBtn("Phải", UDim2.new(0.66, 0, 0, 146), UDim2.new(0.32, 0, 0, 28), "Right")
makeHoldBtn("Di Chuyển Trái", UDim2.new(0.0, 0, 0, 178), UDim2.new(0.48, 0, 0, 28), "StrafeLeft", Color3.fromRGB(15, 118, 110))
makeHoldBtn("Di Chuyển Phải", UDim2.new(0.50, 0, 0, 178), UDim2.new(0.48, 0, 0, 28), "StrafeRight", Color3.fromRGB(15, 118, 110))

-- Nhóm 2: Xoay hướng nhìn khối hút
makeSectionLabel("HƯỚNG NHÌN KHỐI HÚT", 212)
makeHoldBtn("Quay Trái", UDim2.new(0.0, 0, 0, 232), UDim2.new(0.48, 0, 0, 28), "TurnLeft", Color3.fromRGB(67, 56, 202))
makeHoldBtn("Quay Phải", UDim2.new(0.50, 0, 0, 232), UDim2.new(0.48, 0, 0, 28), "TurnRight", Color3.fromRGB(67, 56, 202))
makeHoldBtn("Ngước Lên", UDim2.new(0.0, 0, 0, 264), UDim2.new(0.48, 0, 0, 28), "LookUp", Color3.fromRGB(67, 56, 202))
makeHoldBtn("Cúi Xuống", UDim2.new(0.50, 0, 0, 264), UDim2.new(0.48, 0, 0, 28), "LookDown", Color3.fromRGB(67, 56, 202))

-- Nhóm 3: Điều khiển lực & camera
makeSectionLabel("CHẾ ĐỘ HÚT & CAMERA", 298)

local clickMoveBtn = makeToggleBtn("Click Dời Tâm: TẮT", 318, Color3.fromRGB(51, 65, 85))
clickMoveBtn.Activated:Connect(function()
	clickMoveCore = not clickMoveCore
	clickMoveBtn.Text = clickMoveCore and "Click Dời Tâm: BẬT" or "Click Dời Tâm: TẮT"
	clickMoveBtn.BackgroundColor3 = clickMoveCore and Color3.fromRGB(234, 88, 12) or Color3.fromRGB(51, 65, 85)
end)

local pullBtn = makeToggleBtn("Lực Hút/Đẩy: TẮT", 352, Color3.fromRGB(51, 65, 85))
pullBtn.Activated:Connect(function()
	pulling = not pulling
	pullBtn.Text = pulling and "Lực Hút/Đẩy: BẬT" or "Lực Hút/Đẩy: TẮT"
	pullBtn.BackgroundColor3 = pulling and Color3.fromRGB(220, 38, 38) or Color3.fromRGB(51, 65, 85)
	if pulling then
		expandSimulationRadius()
	end
end)

local orbitBtn = makeToggleBtn("Kiểu Bay: XOAY 360 ĐỘ", 386, Color3.fromRGB(8, 145, 178))
orbitBtn.Activated:Connect(function()
	orbitMode = not orbitMode
	orbitBtn.Text = orbitMode and "Kiểu Bay: XOAY 360 ĐỘ" or "Kiểu Bay: HÚT THẲNG"
	orbitBtn.BackgroundColor3 = orbitMode and Color3.fromRGB(8, 145, 178) or Color3.fromRGB(71, 85, 105)
end)

local spinDirBtn = makeToggleBtn("Chiều Xoay 360: THUẬN", 420, Color3.fromRGB(14, 116, 144))
spinDirBtn.Activated:Connect(function()
	spinClockwise = not spinClockwise
	spinDirBtn.Text = spinClockwise and "Chiều Xoay 360: THUẬN" or "Chiều Xoay 360: NGƯỢC"
end)

local suctionAllBtn = makeToggleBtn("Hút Hết Vào: TẮT (160)", 454, Color3.fromRGB(71, 85, 105))
suctionAllBtn.Activated:Connect(function()
	suctionAll = not suctionAll
	suctionAllBtn.Text = suctionAll and "Hút Hết Vào: BẬT (160)" or "Hút Hết Vào: TẮT (160)"
	suctionAllBtn.BackgroundColor3 = suctionAll and Color3.fromRGB(234, 88, 12) or Color3.fromRGB(71, 85, 105)
end)

local lookCamBtn = makeToggleBtn("Nhìn Khối: NÚT XOAY", 488, Color3.fromRGB(79, 70, 229))
lookCamBtn.Activated:Connect(function()
	lookFollowCam = not lookFollowCam
	lookCamBtn.Text = lookFollowCam and "Nhìn Khối: THEO CAMERA" or "Nhìn Khối: NÚT XOAY"
	lookCamBtn.BackgroundColor3 = lookFollowCam and Color3.fromRGB(16, 185, 129) or Color3.fromRGB(79, 70, 229)
end)

local powerModeBtn = makeToggleBtn("Mức Lực: SIÊU MẠNH (360)", 522, Color3.fromRGB(185, 28, 28))
powerModeBtn.Activated:Connect(function()
	superPower = not superPower
	powerModeBtn.Text = superPower and "Mức Lực: SIÊU MẠNH (360)" or "Mức Lực: MẠNH (240)"
	powerModeBtn.BackgroundColor3 = superPower and Color3.fromRGB(185, 28, 28) or Color3.fromRGB(71, 85, 105)
end)

local rangeBtn = makeToggleBtn("Tầm Hút: RỘNG (100)", 556, Color3.fromRGB(217, 119, 6))
rangeBtn.Activated:Connect(function()
	wideRange = not wideRange
	rangeBtn.Text = wideRange and "Tầm Hút: RỘNG (100)" or "Tầm Hút: VỪA (50)"
	rangeBtn.BackgroundColor3 = wideRange and Color3.fromRGB(217, 119, 6) or Color3.fromRGB(71, 85, 105)
end)

local trackBtn = makeToggleBtn("Theo Dõi Khối: TẮT", 590, Color3.fromRGB(51, 65, 85))
trackBtn.Activated:Connect(function()
	trackCore = not trackCore
	trackBtn.Text = trackCore and "Theo Dõi Khối: BẬT" or "Theo Dõi Khối: TẮT"
	trackBtn.BackgroundColor3 = trackCore and Color3.fromRGB(14, 165, 233) or Color3.fromRGB(51, 65, 85)
	if not trackCore then
		restoreCamera()
	else
		smoothCamCF = Camera.CFrame
	end
end)

local dirModeBtn = makeToggleBtn("Chiều Lực: HÚT VÀO TÂM", 624, Color3.fromRGB(71, 85, 105))
dirModeBtn.Activated:Connect(function()
	pushMode = not pushMode
	dirModeBtn.Text = pushMode and "Chiều Lực: ĐẨY THEO HƯỚNG NHÌN" or "Chiều Lực: HÚT VÀO TÂM"
end)

local camGuideBtn = makeToggleBtn("Vị Trí Tâm: NÚT BẤM", 658, Color3.fromRGB(124, 58, 237))
camGuideBtn.Activated:Connect(function()
	aimForwardMode = not aimForwardMode
	camGuideBtn.Text = aimForwardMode and "Vị Trí Tâm: THEO CAMERA" or "Vị Trí Tâm: NÚT BẤM"
end)

-- Kéo thả khung bằng thanh tiêu đề
local dragStart, startPos

title.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingTitle = true
		dragStart = input.Position
		startPos = frame.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if draggingTitle and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingTitle = false
	end
end)

-- Click / chạm vào màn hình để dời cầu hút
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if not clickMoveCore or gameProcessed or draggingTitle then
		return
	end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		moveCoreToScreenPoint(input.Position)
	end
end)

local initChar = LocalPlayer.Character
local initRoot = initChar and initChar:FindFirstChild("HumanoidRootPart")
pullCore.Position = initRoot and (initRoot.Position + initRoot.CFrame.LookVector * 10 + Vector3.new(0, 2, 0))
	or (Camera.CFrame.Position + Camera.CFrame.LookVector * 10)
syncPointer()

local simTimer = 0

RunService.Heartbeat:Connect(function(dt)
	pcall(function()
		if not runInBackground and not menuEnabled then return end
		if not pullCore or not pullCore.Parent then return end

		simTimer += dt
		if simTimer >= 0.5 then
			simTimer = 0
			expandSimulationRadius()
		end

		local camCF = Camera.CFrame
		local forward = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z)
		if forward.Magnitude > 0 then forward = forward.Unit end

		local right = Vector3.new(camCF.RightVector.X, 0, camCF.RightVector.Z)
		if right.Magnitude > 0 then right = right.Unit end

		if aimForwardMode then
			pullCore.Position = camCF.Position + camCF.LookVector * 14
		else
			local moveDir = Vector3.zero
			if DirState.Forward then moveDir += forward end
			if DirState.Back then moveDir -= forward end
			if DirState.Left then moveDir -= right end
			if DirState.Right then moveDir += right end
			if DirState.StrafeLeft then moveDir -= right end
			if DirState.StrafeRight then moveDir += right end

			if moveDir.Magnitude > 0 then
				pullCore.Position += moveDir.Unit * moveSpeed * dt
			end
		end

		if lookFollowCam then
			local lookVec = camCF.LookVector
			coreYaw = math.atan2(-lookVec.X, -lookVec.Z)
			corePitch = math.asin(math.clamp(lookVec.Y, -0.95, 0.95))
		else
			if DirState.TurnLeft then coreYaw += turnSpeed * dt end
			if DirState.TurnRight then coreYaw -= turnSpeed * dt end
			if DirState.LookUp then corePitch = math.clamp(corePitch + turnSpeed * 0.8 * dt, -1.2, 1.2) end
			if DirState.LookDown then corePitch = math.clamp(corePitch - turnSpeed * 0.8 * dt, -1.2, 1.2) end
		end

		local coreCF = getCoreLookCF()
		pullCore.CFrame = coreCF
		syncPointer()

		if trackCore and not aimForwardMode and not clickMoveCore then
			Camera.CameraType = Enum.CameraType.Scriptable
			local backDir = -coreCF.LookVector
			local desiredCamPos = pullCore.Position + backDir * trackBackDistance + Vector3.new(0, trackHeightOffset, 0)
			local lookTarget = pullCore.Position + coreCF.LookVector * trackLookAhead
			local desiredCamCF = CFrame.lookAt(desiredCamPos, lookTarget)

			local alpha = math.clamp(dt * trackSmoothSpeed, 0.05, 1)
			smoothCamCF = smoothCamCF and smoothCamCF:Lerp(desiredCamCF, alpha) or desiredCamCF
			Camera.CFrame = smoothCamCF
		end

		if not pulling then return end

		local centerPos = pullCore.Position
		local currentRadius = suctionAll and suctionAllRadius or (wideRange and wideRadius or normalRadius)
		local activeSpeed = superPower and superPullSpeed or basePullSpeed
		local limitCap = suctionAll and suctionAllMaxParts or maxPartsPerStep

		local overlapParams = OverlapParams.new()
		overlapParams.FilterType = Enum.RaycastFilterType.Exclude
		overlapParams.FilterDescendantsInstances = {pullCore, aimPointer}

		local rawParts = workspace:GetPartBoundsInRadius(centerPos, currentRadius, overlapParams)
		local candidates = {}

		for _, part in ipairs(rawParts) do
			if canPullPart(part) then
				local dist = (part.Position - centerPos).Magnitude
				table.insert(candidates, {part = part, dist = dist})
			end
		end

		table.sort(candidates, function(a, b)
			return a.dist < b.dist
		end)

		local limit = math.min(#candidates, limitCap)
		for i = 1, limit do
			local part = candidates[i].part
			local dist = candidates[i].dist
			if dist > 0.5 then
				local offset = part.Position - centerPos
				local radialIn = -offset.Unit
				local liftBoost = (part.Position.Y < centerPos.Y + 1.5) and 28 or 12

				if suctionAll and not pushMode then
					local pullFactor = math.clamp(dist / 5, 1.0, 2.8)
					applyPartVelocity(part, radialIn * (activeSpeed * pullFactor) + Vector3.new(0, liftBoost * 0.6, 0))
				elseif pushMode then
					applyPartVelocity(part, coreCF.LookVector * (activeSpeed * 1.35) + Vector3.new(0, 14, 0))
				elseif orbitMode then
					local horiz = Vector3.new(offset.X, 0, offset.Z)
					local tangent360
					if horiz.Magnitude > 0.05 then
						local hUnit = horiz.Unit
						if spinClockwise then
							tangent360 = Vector3.new(-hUnit.Z, 0, hUnit.X)
						else
							tangent360 = Vector3.new(hUnit.Z, 0, -hUnit.X)
						end
					else
						tangent360 = Vector3.new(1, 0, 0)
					end

					local distError = (dist - orbitRadius) / math.max(orbitRadius, 1)
					local radialVel = radialIn * (activeSpeed * math.clamp(distError * 1.6, -0.4, 2.0))
					local spinVel = tangent360 * (orbit360Speed * (superPower and 1.3 or 1))
					local yVel = math.clamp((centerPos.Y - part.Position.Y) * 5, -25, 42)

					applyPartVelocity(part, radialVel + spinVel + Vector3.new(0, yVel, 0))
				else
					local boost = math.clamp(dist / 8, 1.1, 2.5)
					applyPartVelocity(part, (radialIn * (activeSpeed * boost)) + Vector3.new(0, liftBoost, 0))
				end
			end
		end
	end)
end)
