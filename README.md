local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local lp = Players.LocalPlayer
while not lp do
	task.wait(0.1)
	lp = Players.LocalPlayer
end

local pg = lp:FindFirstChildOfClass("PlayerGui") or lp:WaitForChild("PlayerGui", 10)
if not pg then return end

for _, name in ipairs({ "SimpleSpeedBotGui", "SmartFollowGui" }) do
	local old = pg:FindFirstChild(name)
	if old then old:Destroy() end
end

local currentSpeed = 32
local speedOn = true
local botOn = false
local targetText = ""
local STOP_DIST = 4.5

local gui = Instance.new("ScreenGui")
gui.Name = "SmartFollowGui"
gui.ResetOnSpawn = false
gui.Parent = pg

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 236, 0, 182)
frame.Position = UDim2.new(0.05, 0, 0.25, 0)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
frame.BorderSizePixel = 0
frame.Parent = gui

local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 26)
titleBar.BackgroundColor3 = Color3.fromRGB(38, 38, 48)
titleBar.BorderSizePixel = 0
titleBar.Parent = frame

local titleLbl = Instance.new("TextLabel")
titleLbl.Size = UDim2.new(1, -10, 1, 0)
titleLbl.Position = UDim2.new(0, 10, 0, 0)
titleLbl.BackgroundTransparency = 1
titleLbl.TextXAlignment = Enum.TextXAlignment.Left
titleLbl.TextColor3 = Color3.fromRGB(240, 240, 245)
titleLbl.Font = Enum.Font.GothamBold
titleLbl.TextSize = 12
titleLbl.Text = "Speed + Bot Follow (Keo thanh nay)"
titleLbl.Parent = titleBar

local speedBox = Instance.new("TextBox")
speedBox.Size = UDim2.new(0, 112, 0, 30)
speedBox.Position = UDim2.new(0, 10, 0, 32)
speedBox.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
speedBox.TextColor3 = Color3.fromRGB(255, 235, 130)
speedBox.Font = Enum.Font.GothamBold
speedBox.TextSize = 14
speedBox.Text = tostring(currentSpeed)
speedBox.Parent = frame

local speedBtn = Instance.new("TextButton")
speedBtn.Size = UDim2.new(0, 94, 0, 30)
speedBtn.Position = UDim2.new(0, 132, 0, 32)
speedBtn.BackgroundColor3 = Color3.fromRGB(46, 160, 67)
speedBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBtn.Font = Enum.Font.GothamBold
speedBtn.TextSize = 12
speedBtn.Text = "Speed: ON"
speedBtn.Parent = frame

local nameBox = Instance.new("TextBox")
nameBox.Size = UDim2.new(0, 216, 0, 30)
nameBox.Position = UDim2.new(0, 10, 0, 68)
nameBox.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
nameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
nameBox.Font = Enum.Font.Gotham
nameBox.TextSize = 12
nameBox.PlaceholderText = "Ten player (trong = gan nhat)"
nameBox.Text = ""
nameBox.Parent = frame

local botBtn = Instance.new("TextButton")
botBtn.Size = UDim2.new(0, 144, 0, 34)
botBtn.Position = UDim2.new(0, 10, 0, 104)
botBtn.BackgroundColor3 = Color3.fromRGB(46, 160, 67)
botBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
botBtn.Font = Enum.Font.GothamBold
botBtn.TextSize = 13
botBtn.Text = "Bot: OFF"
botBtn.Parent = frame

local jumpBtn = Instance.new("TextButton")
jumpBtn.Size = UDim2.new(0, 64, 0, 34)
jumpBtn.Position = UDim2.new(0, 162, 0, 104)
jumpBtn.BackgroundColor3 = Color3.fromRGB(67, 56, 202)
jumpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
jumpBtn.Font = Enum.Font.GothamBold
jumpBtn.TextSize = 12
jumpBtn.Text = "Nhay"
jumpBtn.Parent = frame

local statusLbl = Instance.new("TextLabel")
statusLbl.Size = UDim2.new(0, 216, 0, 32)
statusLbl.Position = UDim2.new(0, 10, 0, 144)
statusLbl.BackgroundTransparency = 1
statusLbl.TextColor3 = Color3.fromRGB(200, 200, 210)
statusLbl.Font = Enum.Font.Gotham
statusLbl.TextSize = 12
statusLbl.TextWrapped = true
statusLbl.TextXAlignment = Enum.TextXAlignment.Left
statusLbl.Text = "San sang"
statusLbl.Parent = frame

do
	local dragging = false
	local dragStart, startPos
	titleBar.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)
end

local function triggerJump(hum)
	if not hum then return end
	hum.Jump = true
	pcall(function()
		hum:ChangeState(Enum.HumanoidStateType.Jumping)
	end)
end

speedBtn.MouseButton1Click:Connect(function()
	speedOn = not speedOn
	speedBtn.Text = speedOn and "Speed: ON" or "Speed: OFF"
	speedBtn.BackgroundColor3 = speedOn and Color3.fromRGB(46, 160, 67) or Color3.fromRGB(210, 55, 55)
end)

speedBox.FocusLost:Connect(function()
	local n = tonumber(speedBox.Text)
	if n then
		currentSpeed = math.clamp(math.floor(n), 1, 200)
	end
	speedBox.Text = tostring(currentSpeed)
end)

nameBox:GetPropertyChangedSignal("Text"):Connect(function()
	targetText = nameBox.Text
end)

jumpBtn.MouseButton1Click:Connect(function()
	local hum = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
	triggerJump(hum)
end)

botBtn.MouseButton1Click:Connect(function()
	botOn = not botOn
	botBtn.Text = botOn and "Bot: ON" or "Bot: OFF"
	botBtn.BackgroundColor3 = botOn and Color3.fromRGB(218, 54, 51) or Color3.fromRGB(46, 160, 67)
	statusLbl.Text = botOn and "Dang bam muc tieu..." or "Da dung"
end)

local function findTarget()
	local char = lp.Character
	local myRoot = char and char:FindFirstChild("HumanoidRootPart")
	if not myRoot then return nil end

	local q = string.lower(string.match(targetText, "^%s*(.-)%s*$") or "")
	if q ~= "" then
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= lp then
				local nMatch = string.find(string.lower(p.Name), q, 1, true)
				local dMatch = string.find(string.lower(p.DisplayName), q, 1, true)
				if nMatch or dMatch then
					return p
				end
			end
		end
		return nil
	end

	local best, bestD = nil, math.huge
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= lp then
			local tc = p.Character
			local r = tc and tc:FindFirstChild("HumanoidRootPart")
			local h = tc and tc:FindFirstChildOfClass("Humanoid")
			if r and h and h.Health > 0 then
				local d = (r.Position - myRoot.Position).Magnitude
				if d < bestD then
					bestD, best = d, p
				end
			end
		end
	end
	return best
end

local function hasObstacleAhead(char, root, targetPos)
	local flatDir = Vector3.new(targetPos.X - root.Position.X, 0, targetPos.Z - root.Position.Z)
	if flatDir.Magnitude < 1 then return false end
	local dir = flatDir.Unit

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = { char }

	local origin = root.Position + Vector3.new(0, -0.5, 0)
	local hit = workspace:Raycast(origin, dir * 3.5, params)
	if hit then
		return true
	end

	local highHit = workspace:Raycast(root.Position + Vector3.new(0, 1.5, 0), dir * 3.0, params)
	return highHit ~= nil
end

local lastStuckPos = nil
local lastStuckTime = os.clock()
local lastJumpTime = 0

RunService.Heartbeat:Connect(function()
	local char = lp.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not hum or not root or hum.Health <= 0 then return end

	if hum.Sit then hum.Sit = false end
	if hum.PlatformStand then hum.PlatformStand = false end
	if root.Anchored then root.Anchored = false end

	if speedOn then
		hum.WalkSpeed = currentSpeed
	end

	if not botOn then return end

	local t = findTarget()
	local tc = t and t.Character
	local tr = tc and tc:FindFirstChild("HumanoidRootPart")
	local th = tc and tc:FindFirstChildOfClass("Humanoid")
	if not t or not tr or not th or th.Health <= 0 then
		statusLbl.Text = "Khong thay muc tieu"
		return
	end

	local targetPos = tr.Position
	local dist = (targetPos - root.Position).Magnitude
	statusLbl.Text = "Bam: " .. t.DisplayName .. " (" .. math.floor(dist) .. "m)"

	if dist <= STOP_DIST then
		hum:MoveTo(root.Position)
		return
	end

	local now = os.clock()
	if hasObstacleAhead(char, root, targetPos) and (now - lastJumpTime) >= 0.45 then
		triggerJump(hum)
		lastJumpTime = now
	end

	if not lastStuckPos then
		lastStuckPos = root.Position
		lastStuckTime = now
	elseif (now - lastStuckTime) >= 0.65 then
		if (root.Position - lastStuckPos).Magnitude < 1.5 and (now - lastJumpTime) >= 0.45 then
			triggerJump(hum)
			lastJumpTime = now
		end
		lastStuckPos = root.Position
		lastStuckTime = now
	end

	hum:MoveTo(targetPos)
end)
