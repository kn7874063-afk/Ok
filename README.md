local Players = game:GetService("Players")
local PathfindingService = game:GetService("PathfindingService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")

local localPlayer = Players.LocalPlayer

-- ================= CẤU HÌNH CHUNG =================
local DEFAULT_SPEED = 16
local MIN_SPEED = 1
local MAX_SPEED = 200
local currentSpeed = 32
local isSpeedEnabled = true

local STOP_DISTANCE = 5
local isBotRunning = false
local targetNameInput = ""

-- ================= CHỌN NƠI CHỨA GUI =================
local function getGuiParent()
	local okCore, core = pcall(function()
		return gethui and gethui() or CoreGui
	end)
	if okCore and core then
		local testGui = Instance.new("ScreenGui")
		local canUse = pcall(function()
			testGui.Parent = core
		end)
		testGui:Destroy()
		if canUse then
			return core
		end
	end
	local pg = localPlayer:FindFirstChildOfClass("PlayerGui")
	return pg or localPlayer:WaitForChild("PlayerGui", 10)
end

local guiParent = getGuiParent()
if not guiParent then
	warn("Khong tim thay noi dat GUI")
	return
end

-- Xóa GUI cũ nếu chạy lại
for _, name in ipairs({ "SpeedMenuSimple", "MobileBotFollowGui", "SpeedAndBotFollowHub" }) do
	local old = guiParent:FindFirstChild(name)
	if old then
		old:Destroy()
	end
end

-- ================= TẠO GIAO DIỆN =================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SpeedAndBotFollowHub"
screenGui.ResetOnSpawn = false
screenGui.DisplayOrder = 999999
screenGui.IgnoreGuiInset = true
screenGui.Parent = guiParent

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 268, 0, 275)
mainFrame.Position = UDim2.new(0.05, 0, 0.18, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 10)
mainCorner.Parent = mainFrame

local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 38)
titleBar.BackgroundColor3 = Color3.fromRGB(38, 38, 48)
titleBar.BorderSizePixel = 0
titleBar.Active = true
titleBar.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 10)
titleCorner.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -48, 1, 0)
titleLabel.Position = UDim2.new(0, 12, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "Speed + Bot Follow"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 15
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = titleBar

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 38, 0, 38)
minBtn.Position = UDim2.new(1, -40, 0, 0)
minBtn.BackgroundTransparency = 1
minBtn.Text = "-"
minBtn.TextColor3 = Color3.fromRGB(230, 230, 230)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 22
minBtn.Parent = titleBar

local contentFrame = Instance.new("Frame")
contentFrame.Size = UDim2.new(1, 0, 1, -38)
contentFrame.Position = UDim2.new(0, 0, 0, 38)
contentFrame.BackgroundTransparency = 1
contentFrame.Parent = mainFrame

-- ---- Phần 1: Speed Menu ----
local speedSectionLabel = Instance.new("TextLabel")
speedSectionLabel.Size = UDim2.new(1, -20, 0, 18)
speedSectionLabel.Position = UDim2.new(0, 10, 0, 8)
speedSectionLabel.BackgroundTransparency = 1
speedSectionLabel.Text = "TỐC ĐỘ DI CHUYỂN"
speedSectionLabel.TextColor3 = Color3.fromRGB(165, 175, 210)
speedSectionLabel.Font = Enum.Font.GothamBold
speedSectionLabel.TextSize = 11
speedSectionLabel.TextXAlignment = Enum.TextXAlignment.Left
speedSectionLabel.Parent = contentFrame

local minusBtn = Instance.new("TextButton")
minusBtn.Size = UDim2.new(0, 48, 0, 36)
minusBtn.Position = UDim2.new(0, 10, 0, 28)
minusBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
minusBtn.TextColor3 = Color3.new(1, 1, 1)
minusBtn.Text = "-5"
minusBtn.Font = Enum.Font.GothamBold
minusBtn.TextSize = 15
minusBtn.Parent = contentFrame

local box = Instance.new("TextBox")
box.Size = UDim2.new(0, 104, 0, 36)
box.Position = UDim2.new(0, 64, 0, 28)
box.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
box.TextColor3 = Color3.fromRGB(255, 235, 130)
box.Text = tostring(currentSpeed)
box.Font = Enum.Font.GothamBold
box.TextSize = 15
box.ClearTextOnFocus = false
box.Parent = contentFrame

local plusBtn = Instance.new("TextButton")
plusBtn.Size = UDim2.new(0, 48, 0, 36)
plusBtn.Position = UDim2.new(0, 174, 0, 28)
plusBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
plusBtn.TextColor3 = Color3.new(1, 1, 1)
plusBtn.Text = "+5"
plusBtn.Font = Enum.Font.GothamBold
plusBtn.TextSize = 15
plusBtn.Parent = contentFrame

local speedToggleBtn = Instance.new("TextButton")
speedToggleBtn.Size = UDim2.new(0, 134, 0, 36)
speedToggleBtn.Position = UDim2.new(0, 10, 0, 70)
speedToggleBtn.BackgroundColor3 = Color3.fromRGB(46, 160, 67)
speedToggleBtn.TextColor3 = Color3.new(1, 1, 1)
speedToggleBtn.Text = "BAT (ON)"
speedToggleBtn.Font = Enum.Font.GothamBold
speedToggleBtn.TextSize = 13
speedToggleBtn.Parent = contentFrame

local resetBtn = Instance.new("TextButton")
resetBtn.Size = UDim2.new(0, 76, 0, 36)
resetBtn.Position = UDim2.new(0, 150, 0, 70)
resetBtn.BackgroundColor3 = Color3.fromRGB(75, 75, 92)
resetBtn.TextColor3 = Color3.new(1, 1, 1)
resetBtn.Text = "Reset 16"
resetBtn.Font = Enum.Font.GothamBold
resetBtn.TextSize = 13
resetBtn.Parent = contentFrame

-- Đường phân cách
local divider = Instance.new("Frame")
divider.Size = UDim2.new(1, -20, 0, 1)
divider.Position = UDim2.new(0, 10, 0, 114)
divider.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
divider.BorderSizePixel = 0
divider.Parent = contentFrame

-- ---- Phần 2: Bot Follow ----
local nameBox = Instance.new("TextBox")
nameBox.Size = UDim2.new(1, -20, 0, 36)
nameBox.Position = UDim2.new(0, 10, 0, 122)
nameBox.BackgroundColor3 = Color3.fromRGB(45, 45, 56)
nameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
nameBox.PlaceholderText = "Tên player (trống = gần nhất)"
nameBox.PlaceholderColor3 = Color3.fromRGB(165, 165, 175)
nameBox.Text = ""
nameBox.Font = Enum.Font.Gotham
nameBox.TextSize = 13
nameBox.ClearTextOnFocus = false
nameBox.Parent = contentFrame

local boxCorner = Instance.new("UICorner")
boxCorner.CornerRadius = UDim.new(0, 8)
boxCorner.Parent = nameBox

local botToggleBtn = Instance.new("TextButton")
botToggleBtn.Size = UDim2.new(1, -20, 0, 38)
botToggleBtn.Position = UDim2.new(0, 10, 0, 164)
botToggleBtn.BackgroundColor3 = Color3.fromRGB(46, 160, 67)
botToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
botToggleBtn.Text = "BẮT ĐẦU (OFF)"
botToggleBtn.Font = Enum.Font.GothamBold
botToggleBtn.TextSize = 14
botToggleBtn.Parent = contentFrame

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(0, 8)
btnCorner.Parent = botToggleBtn

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, -20, 0, 20)
statusLabel.Position = UDim2.new(0, 10, 0, 206)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Trạng thái: Sẵn sàng"
statusLabel.TextColor3 = Color3.fromRGB(190, 190, 200)
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 12
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = contentFrame

-- ================= KÉO THẢ =================
local dragging = false
local dragStart, startPos

titleBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement) then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
	end
end)

-- ================= LOGIC SPEED =================
local function applySpeed(spd)
	pcall(function()
		local char = localPlayer.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if hum and hum.WalkSpeed ~= spd then
			hum.WalkSpeed = spd
		end
	end)
end

local function refreshSpeedUI()
	box.Text = tostring(currentSpeed)
	if isSpeedEnabled then
		speedToggleBtn.Text = "BAT (ON)"
		speedToggleBtn.BackgroundColor3 = Color3.fromRGB(46, 160, 67)
		applySpeed(currentSpeed)
	else
		speedToggleBtn.Text = "TAT (OFF)"
		speedToggleBtn.BackgroundColor3 = Color3.fromRGB(210, 55, 55)
		applySpeed(DEFAULT_SPEED)
	end
end

minusBtn.MouseButton1Click:Connect(function()
	currentSpeed = math.clamp(currentSpeed - 5, MIN_SPEED, MAX_SPEED)
	refreshSpeedUI()
end)

plusBtn.MouseButton1Click:Connect(function()
	currentSpeed = math.clamp(currentSpeed + 5, MIN_SPEED, MAX_SPEED)
	refreshSpeedUI()
end)

resetBtn.MouseButton1Click:Connect(function()
	currentSpeed = DEFAULT_SPEED
	refreshSpeedUI()
end)

speedToggleBtn.MouseButton1Click:Connect(function()
	isSpeedEnabled = not isSpeedEnabled
	refreshSpeedUI()
end)

box.FocusLost:Connect(function()
	local n = tonumber(box.Text)
	if n then
		currentSpeed = math.clamp(math.floor(n), MIN_SPEED, MAX_SPEED)
	end
	refreshSpeedUI()
end)

-- ================= LOGIC BOT FOLLOW =================
local minimized = false
minBtn.MouseButton1Click:Connect(function()
	minimized = not minimized
	contentFrame.Visible = not minimized
	mainFrame.Size = minimized and UDim2.new(0, 268, 0, 38) or UDim2.new(0, 268, 0, 275)
	minBtn.Text = minimized and "+" or "-"
end)

nameBox:GetPropertyChangedSignal("Text"):Connect(function()
	targetNameInput = nameBox.Text
end)

local function ensureHumanoidCanMove(hum, root)
	if not hum or not root then
		return
	end
	if hum.Sit then
		hum.Sit = false
	end
	if hum.PlatformStand then
		hum.PlatformStand = false
	end
	if root.Anchored then
		root.Anchored = false
	end
	if hum.WalkSpeed <= 0 then
		hum.WalkSpeed = isSpeedEnabled and currentSpeed or DEFAULT_SPEED
	end
end

local function getTargetPlayer()
	local myChar = localPlayer.Character
	local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
	if not myRoot then
		return nil
	end

	local trimmed = string.match(targetNameInput, "^%s*(.-)%s*$") or ""
	if trimmed ~= "" then
		local search = string.lower(trimmed)
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= localPlayer then
				if string.find(string.lower(plr.Name), search, 1, true)
					or string.find(string.lower(plr.DisplayName), search, 1, true) then
					return plr
				end
			end
		end
		return nil
	end

	local nearest, minDist = nil, math.huge
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= localPlayer then
			local root = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
			local hum = plr.Character and plr.Character:FindFirstChildOfClass("Humanoid")
			if root and hum and hum.Health > 0 then
				local dist = (root.Position - myRoot.Position).Magnitude
				if dist < minDist then
					minDist = dist
					nearest = plr
				end
			end
		end
	end
	return nearest
end

local currentWaypoints = {}
local currentWaypointIndex = 2
local lastComputedTargetPos = nil
local lastComputeTime = 0
local lastMoveRefreshTime = 0

local COMPUTE_COOLDOWN = 0.35
local TARGET_MOVE_THRESHOLD = 4
local WAYPOINT_REACH_DIST = 4.5
local MOVETO_REFRESH_INTERVAL = 1.5

local function resetPathState()
	currentWaypoints = {}
	currentWaypointIndex = 2
	lastComputedTargetPos = nil
end

botToggleBtn.MouseButton1Click:Connect(function()
	isBotRunning = not isBotRunning
	resetPathState()

	if isBotRunning then
		botToggleBtn.Text = "DỪNG LẠI (ON)"
		botToggleBtn.BackgroundColor3 = Color3.fromRGB(218, 54, 51)
		statusLabel.Text = "Trạng thái: Đang tìm mục tiêu..."
	else
		botToggleBtn.Text = "BẮT ĐẦU (OFF)"
		botToggleBtn.BackgroundColor3 = Color3.fromRGB(46, 160, 67)
		statusLabel.Text = "Trạng thái: Đã dừng"

		local char = localPlayer.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		local root = char and char:FindFirstChild("HumanoidRootPart")
		if hum and root then
			hum:MoveTo(root.Position)
		end
	end
end)

local function recomputePath(fromPos, toPos)
	local path = PathfindingService:CreatePath({
		AgentRadius = 2,
		AgentHeight = 5,
		AgentCanJump = true,
		AgentCanClimb = true,
		WaypointSpacing = 5,
	})

	local ok = pcall(function()
		path:ComputeAsync(fromPos, toPos)
	end)

	if ok and path.Status == Enum.PathStatus.Success then
		local wps = path:GetWaypoints()
		if #wps >= 2 then
			currentWaypoints = wps
			currentWaypointIndex = 2
			lastComputedTargetPos = toPos
			lastComputeTime = os.clock()
			return true
		end
	end

	currentWaypoints = {}
	lastComputedTargetPos = toPos
	lastComputeTime = os.clock()
	return false
end

local function updateBotMovement()
	if not isBotRunning then
		return
	end

	local char = localPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not hum or not root or hum.Health <= 0 then
		statusLabel.Text = "Trạng thái: Chờ nhân vật..."
		return
	end

	ensureHumanoidCanMove(hum, root)

	if isSpeedEnabled and hum.WalkSpeed ~= currentSpeed then
		hum.WalkSpeed = currentSpeed
	end

	local targetPlr = getTargetPlayer()
	local targetRoot = targetPlr and targetPlr.Character and targetPlr.Character:FindFirstChild("HumanoidRootPart")
	local targetHum = targetPlr and targetPlr.Character and targetPlr.Character:FindFirstChildOfClass("Humanoid")

	if not targetPlr or not targetRoot or not targetHum or targetHum.Health <= 0 then
		statusLabel.Text = "Trạng thái: Không thấy mục tiêu"
		return
	end

	local targetPos = targetRoot.Position
	local distToTarget = (targetPos - root.Position).Magnitude
	statusLabel.Text = "Mục tiêu: " .. targetPlr.DisplayName .. " (" .. math.floor(distToTarget) .. "m)"

	if distToTarget <= STOP_DISTANCE then
		hum:MoveTo(root.Position)
		return
	end

	local now = os.clock()
	local needRecompute = false

	if not lastComputedTargetPos then
		needRecompute = true
	elseif (targetPos - lastComputedTargetPos).Magnitude >= TARGET_MOVE_THRESHOLD and (now - lastComputeTime) >= COMPUTE_COOLDOWN then
		needRecompute = true
	elseif #currentWaypoints == 0 and (now - lastComputeTime) >= COMPUTE_COOLDOWN then
		needRecompute = true
	end

	if needRecompute then
		recomputePath(root.Position, targetPos)
	end

	if #currentWaypoints >= 2 and currentWaypointIndex <= #currentWaypoints then
		local wp = currentWaypoints[currentWaypointIndex]
		local wpPos = wp.Position
		local flatDistWp = (Vector3.new(wpPos.X, root.Position.Y, wpPos.Z) - Vector3.new(root.Position.X, root.Position.Y, root.Position.Z)).Magnitude

		if flatDistWp <= WAYPOINT_REACH_DIST then
			currentWaypointIndex += 1
			if currentWaypointIndex <= #currentWaypoints then
				wp = currentWaypoints[currentWaypointIndex]
				wpPos = wp.Position
			else
				wpPos = targetPos
			end
		end

		if wp.Action == Enum.PathWaypointAction.Jump then
			hum.Jump = true
		end

		if (now - lastMoveRefreshTime) >= 0.08 or flatDistWp <= WAYPOINT_REACH_DIST then
			hum:MoveTo(wpPos)
			lastMoveRefreshTime = now
		end
	else
		if (now - lastMoveRefreshTime) >= 0.12 or (now - lastMoveRefreshTime) >= MOVETO_REFRESH_INTERVAL then
			hum:MoveTo(targetPos)
			lastMoveRefreshTime = now
		end
	end
end

local heartbeatConn
heartbeatConn = RunService.Heartbeat:Connect(function()
	if not screenGui.Parent then
		if heartbeatConn then
			heartbeatConn:Disconnect()
		end
		return
	end

	if isSpeedEnabled then
		applySpeed(currentSpeed)
	end

	updateBotMovement()
end)

refreshSpeedUI()
