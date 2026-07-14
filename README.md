# CooldownScript

local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local gui = player:WaitForChild("PlayerGui"):WaitForChild("FBGui")
local frame = gui.Frame.Frame
local cooldownFrame = frame:FindFirstChild("CooldownFrame")
local segundos = cooldownFrame and cooldownFrame:FindFirstChild("Segundos")

local COOLDOWN_TIME = 10
local onCooldown = false

local function hasFireballEquipped()
	local character = player.Character
	if not character then return false end
	for _, tool in ipairs(character:GetChildren()) do
		if tool:IsA("Tool") and tool.Name == "FIREBALL" then
			return true
		end
	end
	return false
end

local function startCooldown()
	if onCooldown then return end
	onCooldown = true

	cooldownFrame.Size = UDim2.new(1, 0, 1, 0)
	cooldownFrame.Visible = true

	local tweenInfo = TweenInfo.new(COOLDOWN_TIME, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut)
	local tween = TweenService:Create(cooldownFrame, tweenInfo, {Size = UDim2.new(0, 0, 1, 0)})
	tween:Play()

	local startTime = tick()
	local connection
	connection = game:GetService("RunService").RenderStepped:Connect(function()
		local elapsed = tick() - startTime
		local remaining = math.ceil(COOLDOWN_TIME - elapsed)
		if remaining < 0 then remaining = 0 end
		segundos.Text = tostring(remaining) .. "s"
		if elapsed >= COOLDOWN_TIME then
			connection:Disconnect()
			cooldownFrame.Visible = false
			cooldownFrame.Size = UDim2.new(1, 0, 1, 0)
			segundos.Text = ""
			onCooldown = false
		end
	end)
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.Z then
		if hasFireballEquipped() then
			startCooldown()
		end
	end
end)
