-- Brainrot Clicker UI: click counter, coin clicker, phonk shop, and mystery boxes.
-- Clicks come from riding the cow; coins come from clicking and buy mystery boxes.

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterGui = game:GetService("StarterGui")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local remotes = ReplicatedStorage:WaitForChild("BrainrotRemotes")
local clickEvent = remotes:WaitForChild("Click")
local unlockEvent = remotes:WaitForChild("UnlockPhonk")
local playEvent = remotes:WaitForChild("PlayPhonk")
local buyBoxEvent = remotes:WaitForChild("BuyBox")
local buyUpgradeEvent = remotes:WaitForChild("BuyUpgrade")
local buySmileyEvent = remotes:WaitForChild("BuySmileyCar")
local buyGoldenEvent = remotes:WaitForChild("BuyGoldenCar")
local claimDailyEvent = remotes:WaitForChild("ClaimDaily")
local PhonkConfig = require(ReplicatedStorage:WaitForChild("PhonkConfig"))
local UpgradeConfig = require(ReplicatedStorage:WaitForChild("UpgradeConfig"))

local owned = {}
local currentlyPlaying = nil

-- Root GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "BrainrotGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Hide the default leaderboard (top right): all stats live in the bottom-left panel
pcall(function()
	StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.PlayerList, false)
end)

-- Bottom-left stats panel: every stat in one place
local statsPanel = Instance.new("Frame")
statsPanel.Name = "StatsPanel"
statsPanel.Size = UDim2.new(0, 300, 0, 208)
statsPanel.Position = UDim2.new(0, 14, 1, -222)
statsPanel.BackgroundColor3 = Color3.fromRGB(35, 35, 48)
statsPanel.BackgroundTransparency = 0.08
statsPanel.BorderSizePixel = 0
statsPanel.Parent = screenGui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 16)
panelCorner.Parent = statsPanel

local panelGradient = Instance.new("UIGradient")
panelGradient.Rotation = 90
panelGradient.Color = ColorSequence.new(Color3.fromRGB(48, 48, 66), Color3.fromRGB(24, 24, 34))
panelGradient.Parent = statsPanel

local panelStroke = Instance.new("UIStroke")
panelStroke.Color = Color3.fromRGB(255, 200, 60)
panelStroke.Thickness = 2
panelStroke.Transparency = 0.45
panelStroke.Parent = statsPanel

local panelTitle = Instance.new("TextLabel")
panelTitle.Name = "Title"
panelTitle.Size = UDim2.new(1, 0, 0, 34)
panelTitle.Position = UDim2.new(0, 0, 0, 8)
panelTitle.BackgroundTransparency = 1
panelTitle.Text = "📊 YOUR STATS"
panelTitle.TextColor3 = Color3.fromRGB(255, 200, 60)
panelTitle.TextScaled = true
panelTitle.Font = Enum.Font.FredokaOne
panelTitle.Parent = statsPanel

-- One stat row: icon (emoji text or image asset) + value label
local function statRow(order, icon, text, textColor)
	local row = Instance.new("Frame")
	row.Name = "Row" .. order
	row.Size = UDim2.new(1, -24, 0, 30)
	row.Position = UDim2.new(0, 12, 0, 48 + (order - 1) * 38)
	row.BackgroundTransparency = 1
	row.Parent = statsPanel

	if icon:sub(1, 13) == "rbxassetid://" then
		-- Image icon (e.g. the coin)
		local iconImage = Instance.new("ImageLabel")
		iconImage.Size = UDim2.new(0, 28, 0, 28)
		iconImage.Position = UDim2.new(0, 0, 0.5, -14)
		iconImage.BackgroundTransparency = 1
		iconImage.Image = icon
		iconImage.Parent = row
	else
		local iconLabel = Instance.new("TextLabel")
		iconLabel.Size = UDim2.new(0, 28, 0, 28)
		iconLabel.Position = UDim2.new(0, 0, 0.5, -14)
		iconLabel.BackgroundTransparency = 1
		iconLabel.Text = icon
		iconLabel.TextScaled = true
		iconLabel.Font = Enum.Font.FredokaOne
		iconLabel.Parent = row
	end

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -36, 1, 0)
	label.Position = UDim2.new(0, 36, 0, 0)
	label.BackgroundTransparency = 1
	label.Text = text
	label.TextColor3 = textColor
	label.TextScaled = true
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Font = Enum.Font.FredokaOne
	label.Parent = row

	return label
end

local clicksLabel = statRow(1, "🖱️", "Clicks: 0", Color3.fromRGB(255, 255, 255))
local coinsLabel = statRow(2, "rbxassetid://115839615113324", "Coins: 0", Color3.fromRGB(255, 220, 90))
local diamondsLabel = statRow(3, "💎", "Diamonds: 0", Color3.fromRGB(120, 230, 255))
local perClickLabel = statRow(4, "⚡", "+1 coins per meter", Color3.fromRGB(255, 170, 255))

-- Big click button (earns coins)
-- "CLICK ME!" visual label (the actual click detection uses UserInputService below,
-- so right-click camera rotation and all other mouse input stay fully free)
local clickText = Instance.new("TextLabel")
clickText.Name = "ClickText"
clickText.Size = UDim2.new(0, 300, 0, 300)
clickText.Position = UDim2.new(0.5, -150, 1, -400)
clickText.BackgroundTransparency = 1
clickText.Text = "CLICK ME!"
clickText.TextColor3 = Color3.fromRGB(70, 45, 0)
clickText.TextTransparency = 0
local clickTextStroke = Instance.new("UIStroke")
clickTextStroke.Color = Color3.fromRGB(255, 240, 190)
clickTextStroke.Thickness = 2
clickTextStroke.Transparency = 0
clickTextStroke.Parent = clickText
clickText.TextScaled = true
clickText.Font = Enum.Font.FredokaOne
clickText.Parent = screenGui

-- Floating "+N" popup at the click button
local function formatAmount(amount)
	if amount % 1 == 0 then
		return tostring(amount)
	end
	return string.format("%.1f", amount)
end

local function showPopup(amount, screenPos)
	local popup = Instance.new("TextLabel")
	popup.Size = UDim2.new(0, 100, 0, 40)
	if screenPos then
		-- Pop up right where the player tapped/clicked
		popup.Position = UDim2.new(0, screenPos.X - 50, 0, screenPos.Y - 50)
	else
		popup.Position = UDim2.new(0.5, -50, 1, -430)
	end
	popup.BackgroundTransparency = 1
	popup.Text = "+" .. formatAmount(amount)
	popup.TextColor3 = Color3.fromRGB(255, 220, 90)
	popup.TextStrokeTransparency = 0.4
	popup.TextScaled = true
	popup.Font = Enum.Font.FredokaOne
	popup.Rotation = math.random(-15, 15)
	popup.Parent = screenGui

	local tween = TweenService:Create(popup, TweenInfo.new(0.6, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Position = popup.Position - UDim2.new(0, 0, 0, 80),
		TextTransparency = 1,
		TextStrokeTransparency = 1,
	})
	tween:Play()
	tween.Completed:Connect(function()
		popup:Destroy()
	end)
end

-- Box purchase button
local boxButton = Instance.new("TextButton")
boxButton.Name = "BoxButton"
boxButton.Size = UDim2.new(0, 120, 0, 48)
boxButton.Position = UDim2.new(1, -132, 0, 168)
boxButton.BackgroundColor3 = Color3.fromRGB(170, 110, 255)
boxButton.Text = "BUY BOX\n" .. PhonkConfig.BoxCost .. " COINS"
boxButton.TextColor3 = Color3.fromRGB(255, 255, 255)
boxButton.TextScaled = true
boxButton.Font = Enum.Font.FredokaOne
boxButton.Parent = screenGui

local boxCorner = Instance.new("UICorner")
boxCorner.CornerRadius = UDim.new(0, 12)
boxCorner.Parent = boxButton

local function refreshBoxButton()
	local leaderstats = player:FindFirstChild("leaderstats")
	local coinsValue = leaderstats and leaderstats:FindFirstChild("Coins")
	if coinsValue and coinsValue.Value >= PhonkConfig.BoxCost then
		boxButton.BackgroundColor3 = Color3.fromRGB(170, 110, 255)
	else
		boxButton.BackgroundColor3 = Color3.fromRGB(100, 80, 120)
	end
end

-- Shop toggle button
local shopToggle = Instance.new("TextButton")
shopToggle.Name = "ShopToggle"
shopToggle.Size = UDim2.new(0, 120, 0, 48)
shopToggle.Position = UDim2.new(1, -132, 0, 12)
shopToggle.BackgroundColor3 = Color3.fromRGB(255, 200, 60)
shopToggle.Text = "PHONKS"
shopToggle.TextColor3 = Color3.fromRGB(40, 30, 0)
shopToggle.TextScaled = true
shopToggle.Font = Enum.Font.FredokaOne
shopToggle.Parent = screenGui

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 12)
toggleCorner.Parent = shopToggle

-- Shop frame
local shopFrame = Instance.new("Frame")
shopFrame.Name = "ShopFrame"
shopFrame.Size = UDim2.new(0, 360, 0, 420)
shopFrame.Position = UDim2.new(1, -500, 0, 68)
shopFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
shopFrame.BackgroundTransparency = 0.1
shopFrame.BorderSizePixel = 0
shopFrame.Visible = false
shopFrame.Parent = screenGui

local shopCorner = Instance.new("UICorner")
shopCorner.CornerRadius = UDim.new(0, 12)
shopCorner.Parent = shopFrame

local shopTitle = Instance.new("TextLabel")
shopTitle.Size = UDim2.new(1, 0, 0, 40)
shopTitle.BackgroundTransparency = 1
shopTitle.Text = "UNLOCK PHONKS"
shopTitle.TextColor3 = Color3.fromRGB(255, 200, 60)
shopTitle.TextScaled = true
shopTitle.Font = Enum.Font.FredokaOne
shopTitle.Parent = shopFrame

-- One section: all phonks are bought with clicks
local scrollClicks = Instance.new("ScrollingFrame")
scrollClicks.Name = "ClicksList"
scrollClicks.Size = UDim2.new(1, -16, 1, -56)
scrollClicks.Position = UDim2.new(0, 8, 0, 50)
scrollClicks.BackgroundTransparency = 1
scrollClicks.BorderSizePixel = 0
scrollClicks.ScrollBarThickness = 6
scrollClicks.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollClicks.AutomaticCanvasSize = Enum.AutomaticSize.Y
scrollClicks.Parent = shopFrame

local scrollLayout = Instance.new("UIListLayout")
scrollLayout.Padding = UDim.new(0, 6)
scrollLayout.SortOrder = Enum.SortOrder.LayoutOrder
scrollLayout.Parent = scrollClicks

-- Build a shop entry for each phonk, sorted by box chance (most common first)
local entryButtons = {}
local sortedPhonks = table.clone(PhonkConfig.List)
table.sort(sortedPhonks, function(a, b) return a.Chance > b.Chance end)
for index, phonk in sortedPhonks do
	local entry = Instance.new("Frame")
	entry.Name = phonk.Name
	entry.Size = UDim2.new(1, 0, 0, 64)
	entry.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
	entry.BorderSizePixel = 0
	entry.LayoutOrder = index
	entry.Parent = scrollClicks

	local entryCorner = Instance.new("UICorner")
	entryCorner.CornerRadius = UDim.new(0, 10)
	entryCorner.Parent = entry

	local colorSwatch = Instance.new("Frame")
	colorSwatch.Size = UDim2.new(0, 40, 0, 40)
	colorSwatch.Position = UDim2.new(0, 10, 0.5, -20)
	colorSwatch.BackgroundColor3 = phonk.Color
	colorSwatch.BorderSizePixel = 0
	colorSwatch.Parent = entry

	local swatchCorner = Instance.new("UICorner")
	swatchCorner.CornerRadius = UDim.new(1, 0)
	swatchCorner.Parent = colorSwatch

	local nameLabel = Instance.new("TextLabel")
	nameLabel.Size = UDim2.new(1, -170, 0, 30)
	nameLabel.Position = UDim2.new(0, 60, 0, 8)
	nameLabel.BackgroundTransparency = 1
	nameLabel.Text = phonk.Name
	nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	nameLabel.TextScaled = true
	nameLabel.TextXAlignment = Enum.TextXAlignment.Left
	nameLabel.Font = Enum.Font.FredokaOne
	nameLabel.Parent = entry

	local infoLabel = Instance.new("TextLabel")
	infoLabel.Name = "InfoLabel"
	infoLabel.Size = UDim2.new(1, -170, 0, 18)
	infoLabel.Position = UDim2.new(0, 60, 0, 40)
	infoLabel.BackgroundTransparency = 1
	infoLabel.Text = phonk.Cost .. " clicks | +" .. phonk.Power .. " power | " .. phonk.Chance .. "% box chance"
	infoLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
	infoLabel.TextScaled = true
	infoLabel.TextXAlignment = Enum.TextXAlignment.Left
	infoLabel.Font = Enum.Font.FredokaOne
	infoLabel.Parent = entry

	local unlockButton = Instance.new("TextButton")
	unlockButton.Name = "UnlockButton"
	unlockButton.Size = UDim2.new(0, 90, 0, 44)
	unlockButton.Position = UDim2.new(1, -98, 0.5, -22)
	unlockButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
	unlockButton.Text = "UNLOCK"
	unlockButton.TextColor3 = Color3.fromRGB(255, 255, 255)
	unlockButton.TextScaled = true
	unlockButton.Font = Enum.Font.FredokaOne
	unlockButton.Parent = entry

	local unlockCorner = Instance.new("UICorner")
	unlockCorner.CornerRadius = UDim.new(0, 10)
	unlockCorner.Parent = unlockButton

	unlockButton.MouseButton1Click:Connect(function()
		if owned[phonk.Name] then
			playEvent:FireServer(phonk.Name)
		else
			unlockEvent:FireServer(phonk.Name)
		end
	end)

	entryButtons[phonk.Name] = { entry = entry, unlockButton = unlockButton }
end

local function refreshShop()
	local leaderstats = player:FindFirstChild("leaderstats")
	local clicksValue = leaderstats and leaderstats:FindFirstChild("Clicks")
	local coinsValue = leaderstats and leaderstats:FindFirstChild("Coins")
	local clicks = clicksValue and clicksValue.Value or 0

	for _, phonk in PhonkConfig.List do
		local widgets = entryButtons[phonk.Name]
		if widgets then
			local wallet = clicks
			if owned[phonk.Name] then
				if currentlyPlaying == phonk.Name then
					widgets.unlockButton.Text = "PLAYING"
					widgets.unlockButton.BackgroundColor3 = Color3.fromRGB(255, 200, 60)
				else
					widgets.unlockButton.Text = "PLAY"
					widgets.unlockButton.BackgroundColor3 = Color3.fromRGB(85, 170, 255)
				end
				widgets.entry.BackgroundColor3 = Color3.fromRGB(40, 70, 45)
				widgets.unlockButton.Active = true
			else
				widgets.unlockButton.Text = "UNLOCK"
				widgets.unlockButton.Active = true
				if wallet >= phonk.Cost then
					widgets.unlockButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
					widgets.entry.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
				else
					widgets.unlockButton.BackgroundColor3 = Color3.fromRGB(100, 80, 80)
					widgets.entry.BackgroundColor3 = Color3.fromRGB(38, 38, 48)
				end
			end
		end
	end
end

-- Diamond upgrade shop toggle
local upgradeToggle = Instance.new("TextButton")
upgradeToggle.Name = "UpgradeToggle"
upgradeToggle.Size = UDim2.new(0, 120, 0, 48)
upgradeToggle.Position = UDim2.new(1, -132, 0, 220)
upgradeToggle.BackgroundColor3 = Color3.fromRGB(120, 230, 255)
upgradeToggle.Text = "UPGRADES"
upgradeToggle.TextColor3 = Color3.fromRGB(0, 40, 60)
upgradeToggle.TextScaled = true
upgradeToggle.Font = Enum.Font.FredokaOne
upgradeToggle.Parent = screenGui

local upgradeToggleCorner = Instance.new("UICorner")
upgradeToggleCorner.CornerRadius = UDim.new(0, 12)
upgradeToggleCorner.Parent = upgradeToggle

-- ":-)" smiley car purchase button (below the UPGRADES button)
local smileyButton = Instance.new("TextButton")
smileyButton.Name = "SmileyCarButton"
smileyButton.Size = UDim2.new(0, 120, 0, 48)
smileyButton.Position = UDim2.new(1, -132, 0, 272)
smileyButton.BackgroundColor3 = Color3.fromRGB(255, 150, 60)
smileyButton.Text = ":-) CAR\n1000 💎"
smileyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
smileyButton.TextScaled = true
smileyButton.Font = Enum.Font.FredokaOne
smileyButton.Parent = screenGui

local smileyCorner = Instance.new("UICorner")
smileyCorner.CornerRadius = UDim.new(0, 12)
smileyCorner.Parent = smileyButton

local function refreshSmileyButton()
	local leaderstats = player:FindFirstChild("leaderstats")
	local diamondsValue = leaderstats and leaderstats:FindFirstChild("Diamonds")
	local diamonds = diamondsValue and diamondsValue.Value or 0
	if player:GetAttribute("OwnsSmileyCar") then
		smileyButton.Text = ":-) OWNED ✓"
		smileyButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
		smileyButton.Active = false
	else
		smileyButton.Text = ":-) CAR\n1000 💎"
		smileyButton.Active = true
		if diamonds >= 1000 then
			smileyButton.BackgroundColor3 = Color3.fromRGB(255, 150, 60)
		else
			smileyButton.BackgroundColor3 = Color3.fromRGB(100, 80, 120)
		end
	end
end

smileyButton.MouseButton1Click:Connect(function()
	if not player:GetAttribute("OwnsSmileyCar") then
		buySmileyEvent:FireServer()
	end
end)

player:GetAttributeChangedSignal("OwnsSmileyCar"):Connect(refreshSmileyButton)
buySmileyEvent.OnClientEvent:Connect(refreshSmileyButton)
task.spawn(function()
	local leaderstats = player:WaitForChild("leaderstats", 10)
	local diamondsValue = leaderstats and leaderstats:WaitForChild("Diamonds", 10)
	if diamondsValue then
		diamondsValue.Changed:Connect(refreshSmileyButton)
	end
	refreshSmileyButton()
end)

-- Golden cow car purchase button (below the smiley car button)
local goldenButton = Instance.new("TextButton")
goldenButton.Name = "GoldenCarButton"
goldenButton.Size = UDim2.new(0, 120, 0, 48)
goldenButton.Position = UDim2.new(1, -132, 0, 324)
goldenButton.BackgroundColor3 = Color3.fromRGB(255, 200, 40)
goldenButton.Text = "GOLDEN\n10000 💎"
goldenButton.TextColor3 = Color3.fromRGB(60, 40, 0)
goldenButton.TextScaled = true
goldenButton.Font = Enum.Font.FredokaOne
goldenButton.Parent = screenGui

local goldenCorner = Instance.new("UICorner")
goldenCorner.CornerRadius = UDim.new(0, 12)
goldenCorner.Parent = goldenButton

local function refreshGoldenButton()
	local leaderstats = player:FindFirstChild("leaderstats")
	local diamondsValue = leaderstats and leaderstats:FindFirstChild("Diamonds")
	local diamonds = diamondsValue and diamondsValue.Value or 0
	if player:GetAttribute("OwnsGoldenCar") then
		goldenButton.Text = "GOLDEN ✓"
		goldenButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
		goldenButton.Active = false
	else
		goldenButton.Text = "GOLDEN\n10000 💎"
		goldenButton.Active = true
		if diamonds >= 10000 then
			goldenButton.BackgroundColor3 = Color3.fromRGB(255, 200, 40)
		else
			goldenButton.BackgroundColor3 = Color3.fromRGB(100, 90, 60)
		end
	end
end

goldenButton.MouseButton1Click:Connect(function()
	if not player:GetAttribute("OwnsGoldenCar") then
		buyGoldenEvent:FireServer()
	end
end)

player:GetAttributeChangedSignal("OwnsGoldenCar"):Connect(refreshGoldenButton)
buyGoldenEvent.OnClientEvent:Connect(refreshGoldenButton)
task.spawn(function()
	local leaderstats = player:WaitForChild("leaderstats", 10)
	local diamondsValue = leaderstats and leaderstats:WaitForChild("Diamonds", 10)
	if diamondsValue then
		diamondsValue.Changed:Connect(refreshGoldenButton)
	end
	refreshGoldenButton()
end)

-- Car spawn window (upper half of the screen): spawn owned cars next to you.
-- Cars you don't own are shown locked and can't be clicked.
local spawnCarEvent = remotes:WaitForChild("SpawnCar")
local itemDropEvent = remotes:WaitForChild("ItemDrop")
local honkEvent = remotes:WaitForChild("Honk")
local ItemConfig = require(ReplicatedStorage:WaitForChild("ItemConfig"))

-- Car window toggle button (opens/closes the window, like the phonks shop)
local carToggle = Instance.new("TextButton")
carToggle.Name = "CarToggle"
carToggle.Size = UDim2.new(0, 120, 0, 48)
carToggle.Position = UDim2.new(1, -132, 0, 64)
carToggle.BackgroundColor3 = Color3.fromRGB(120, 230, 255)
carToggle.Text = "🚗 CARS"
carToggle.TextColor3 = Color3.fromRGB(10, 40, 55)
carToggle.TextScaled = true
carToggle.Font = Enum.Font.FredokaOne
carToggle.Parent = screenGui

local carToggleCorner = Instance.new("UICorner")
carToggleCorner.CornerRadius = UDim.new(0, 12)
carToggleCorner.Parent = carToggle

local carWindow = Instance.new("Frame")
carWindow.Name = "CarWindow"
carWindow.Size = UDim2.new(0, 300, 0, 118)
carWindow.Position = UDim2.new(0.5, -150, 0, 12)
carWindow.BackgroundColor3 = Color3.fromRGB(20, 35, 45)
carWindow.BackgroundTransparency = 0.1
carWindow.BorderSizePixel = 0
carWindow.Visible = false
carWindow.Parent = screenGui

local carWindowCorner = Instance.new("UICorner")
carWindowCorner.CornerRadius = UDim.new(0, 12)
carWindowCorner.Parent = carWindow

carToggle.MouseButton1Click:Connect(function()
	carWindow.Visible = not carWindow.Visible
end)

local carWindowTitle = Instance.new("TextLabel")
carWindowTitle.Size = UDim2.new(1, 0, 0, 26)
carWindowTitle.Position = UDim2.new(0, 0, 0, 4)
carWindowTitle.BackgroundTransparency = 1
carWindowTitle.Text = "🚗 MY CARS"
carWindowTitle.TextColor3 = Color3.fromRGB(120, 230, 255)
carWindowTitle.TextScaled = true
carWindowTitle.Font = Enum.Font.FredokaOne
carWindowTitle.Parent = carWindow

local carButtonHolder = Instance.new("Frame")
carButtonHolder.Name = "CarButtons"
carButtonHolder.Size = UDim2.new(1, -12, 1, -38)
carButtonHolder.Position = UDim2.new(0, 6, 0, 32)
carButtonHolder.BackgroundTransparency = 1
carButtonHolder.Parent = carWindow

local carButtonLayout = Instance.new("UIListLayout")
carButtonLayout.FillDirection = Enum.FillDirection.Horizontal
carButtonLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
carButtonLayout.Padding = UDim.new(0, 8)
carButtonLayout.SortOrder = Enum.SortOrder.LayoutOrder
carButtonLayout.Parent = carButtonHolder

local CAR_LIST = {
	{id = "cow", emoji = "🐄", label = "COW", color = Color3.fromRGB(255, 150, 60), ownedAttribute = nil},
	{id = "smiley", emoji = "🙂", label = ":-)", color = Color3.fromRGB(255, 150, 60), ownedAttribute = "OwnsSmileyCar"},
	{id = "golden", emoji = "🌟", label = "GOLDEN", color = Color3.fromRGB(255, 200, 40), ownedAttribute = "OwnsGoldenCar"},
}

local carButtons = {}
for index, car in CAR_LIST do
	local button = Instance.new("TextButton")
	button.Name = car.label
	button.Size = UDim2.new(0, 88, 1, 0)
	button.BackgroundColor3 = Color3.fromRGB(35, 55, 65)
	button.TextColor3 = Color3.fromRGB(255, 255, 255)
	button.TextScaled = true
	button.Font = Enum.Font.FredokaOne
	button.LayoutOrder = index
	button.Parent = carButtonHolder

	local buttonCorner = Instance.new("UICorner")
	buttonCorner.CornerRadius = UDim.new(0, 10)
	buttonCorner.Parent = button

	local function refresh()
		local isOwned = car.ownedAttribute == nil or player:GetAttribute(car.ownedAttribute) == true
		if isOwned then
			button.Text = car.emoji .. "\n" .. car.label .. "\nSPAWN"
			button.BackgroundColor3 = car.color
			button.Active = true
		else
			button.Text = "🔒\n" .. car.label .. "\nLOCKED"
			button.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
			button.Active = false
		end
	end

	button.MouseButton1Click:Connect(function()
		if button.Active then
			spawnCarEvent:FireServer(car.id)
		end
	end)

	if car.ownedAttribute then
		player:GetAttributeChangedSignal(car.ownedAttribute):Connect(refresh)
	end
	refresh()
	carButtons[car.id] = {button = button, refresh = refresh}
end

-- Daily reward button (below the golden car button)
local dailyButton = Instance.new("TextButton")
dailyButton.Name = "DailyButton"
dailyButton.Size = UDim2.new(0, 120, 0, 48)
dailyButton.Position = UDim2.new(1, -132, 0, 376)
dailyButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
dailyButton.Text = "DAILY ✓"
dailyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
dailyButton.TextScaled = true
dailyButton.Font = Enum.Font.FredokaOne
dailyButton.Parent = screenGui

local dailyCorner = Instance.new("UICorner")
dailyCorner.CornerRadius = UDim.new(0, 12)
dailyCorner.Parent = dailyButton

local function refreshDailyButton()
	if player:GetAttribute("DailyAvailable") then
		dailyButton.Text = "DAILY\n+25💎 +500🪙"
		dailyButton.BackgroundColor3 = Color3.fromRGB(255, 150, 60)
		dailyButton.Active = true
	else
		dailyButton.Text = "DAILY ✓"
		dailyButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
		dailyButton.Active = false
	end
end

dailyButton.MouseButton1Click:Connect(function()
	if player:GetAttribute("DailyAvailable") then
		claimDailyEvent:FireServer()
	end
end)

player:GetAttributeChangedSignal("DailyAvailable"):Connect(refreshDailyButton)
claimDailyEvent.OnClientEvent:Connect(function(diamonds, coins)
	refreshDailyButton()
	-- Celebration popup for the claimed reward
	local rewardPopup = Instance.new("TextLabel")
	rewardPopup.Size = UDim2.new(0, 300, 0, 60)
	rewardPopup.Position = UDim2.new(0.5, -150, 0.5, -30)
	rewardPopup.BackgroundTransparency = 1
	rewardPopup.Text = "DAILY REWARD!\n+" .. diamonds .. " 💎  +" .. coins .. " coins"
	rewardPopup.TextColor3 = Color3.fromRGB(255, 220, 90)
	rewardPopup.TextStrokeTransparency = 0.3
	rewardPopup.TextScaled = true
	rewardPopup.Font = Enum.Font.FredokaOne
	rewardPopup.ZIndex = 20
	rewardPopup.Parent = screenGui

	local tween = TweenService:Create(rewardPopup, TweenInfo.new(2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Position = UDim2.new(0.5, -150, 0.5, -110),
		TextTransparency = 1,
		TextStrokeTransparency = 1,
	})
	tween:Play()
	tween.Completed:Connect(function()
		rewardPopup:Destroy()
	end)
end)
refreshDailyButton()

-- Diamond upgrade shop frame
local upgradeFrame = Instance.new("Frame")
upgradeFrame.Name = "UpgradeFrame"
upgradeFrame.Size = UDim2.new(0, 360, 0, 420)
upgradeFrame.Position = UDim2.new(1, -500, 0, 68)
upgradeFrame.BackgroundColor3 = Color3.fromRGB(20, 35, 45)
upgradeFrame.BackgroundTransparency = 0.1
upgradeFrame.BorderSizePixel = 0
upgradeFrame.Visible = false
upgradeFrame.Parent = screenGui

local upgradeFrameCorner = Instance.new("UICorner")
upgradeFrameCorner.CornerRadius = UDim.new(0, 12)
upgradeFrameCorner.Parent = upgradeFrame

local upgradeTitle = Instance.new("TextLabel")
upgradeTitle.Size = UDim2.new(1, 0, 0, 40)
upgradeTitle.BackgroundTransparency = 1
upgradeTitle.Text = "DIAMOND UPGRADES"
upgradeTitle.TextColor3 = Color3.fromRGB(120, 230, 255)
upgradeTitle.TextScaled = true
upgradeTitle.Font = Enum.Font.FredokaOne
upgradeTitle.Parent = upgradeFrame

local upgradeScroll = Instance.new("ScrollingFrame")
upgradeScroll.Name = "UpgradeList"
upgradeScroll.Size = UDim2.new(1, -16, 1, -56)
upgradeScroll.Position = UDim2.new(0, 8, 0, 50)
upgradeScroll.BackgroundTransparency = 1
upgradeScroll.BorderSizePixel = 0
upgradeScroll.ScrollBarThickness = 6
upgradeScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
upgradeScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
upgradeScroll.Parent = upgradeFrame

local upgradeLayout = Instance.new("UIListLayout")
upgradeLayout.Padding = UDim.new(0, 6)
upgradeLayout.SortOrder = Enum.SortOrder.LayoutOrder
upgradeLayout.Parent = upgradeScroll

local upgradeButtons = {}
for index, upgrade in UpgradeConfig.List do
	local entry = Instance.new("Frame")
	entry.Name = upgrade.Key
	entry.Size = UDim2.new(1, 0, 0, 64)
	entry.BackgroundColor3 = Color3.fromRGB(35, 55, 65)
	entry.BorderSizePixel = 0
	entry.LayoutOrder = index
	entry.Parent = upgradeScroll

	local entryCorner = Instance.new("UICorner")
	entryCorner.CornerRadius = UDim.new(0, 10)
	entryCorner.Parent = entry

	local icon = Instance.new("Frame")
	icon.Size = UDim2.new(0, 40, 0, 40)
	icon.Position = UDim2.new(0, 10, 0.5, -20)
	icon.BackgroundColor3 = Color3.fromRGB(120, 230, 255)
	icon.BorderSizePixel = 0
	icon.Parent = entry

	local iconCorner = Instance.new("UICorner")
	iconCorner.CornerRadius = UDim.new(1, 0)
	iconCorner.Parent = icon

	local nameLabel = Instance.new("TextLabel")
	nameLabel.Size = UDim2.new(1, -170, 0, 30)
	nameLabel.Position = UDim2.new(0, 60, 0, 8)
	nameLabel.BackgroundTransparency = 1
	nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	nameLabel.TextScaled = true
	nameLabel.TextXAlignment = Enum.TextXAlignment.Left
	nameLabel.Font = Enum.Font.FredokaOne
	nameLabel.Text = upgrade.Name
	nameLabel.Parent = entry

	local infoLabel = Instance.new("TextLabel")
	infoLabel.Size = UDim2.new(1, -170, 0, 18)
	infoLabel.Position = UDim2.new(0, 60, 0, 40)
	infoLabel.BackgroundTransparency = 1
	infoLabel.TextColor3 = Color3.fromRGB(180, 210, 220)
	infoLabel.TextScaled = true
	infoLabel.TextXAlignment = Enum.TextXAlignment.Left
	infoLabel.Font = Enum.Font.FredokaOne
	infoLabel.Text = upgrade.Desc
	infoLabel.Parent = entry

	local buyButton = Instance.new("TextButton")
	buyButton.Name = "BuyButton"
	buyButton.Size = UDim2.new(0, 90, 0, 44)
	buyButton.Position = UDim2.new(1, -98, 0.5, -22)
	buyButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
	buyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
	buyButton.TextScaled = true
	buyButton.Font = Enum.Font.FredokaOne
	buyButton.Text = "BUY"
	buyButton.Parent = entry

	local buyCorner = Instance.new("UICorner")
	buyCorner.CornerRadius = UDim.new(0, 10)
	buyCorner.Parent = buyButton

	buyButton.MouseButton1Click:Connect(function()
		buyUpgradeEvent:FireServer(upgrade.Key)
	end)

	upgradeButtons[upgrade.Key] = { nameLabel = nameLabel, buyButton = buyButton }
end

local function refreshUpgrades()
	local leaderstats = player:FindFirstChild("leaderstats")
	local diamondsValue = leaderstats and leaderstats:FindFirstChild("Diamonds")
	local diamonds = diamondsValue and diamondsValue.Value or 0

	for _, upgrade in UpgradeConfig.List do
		local widgets = upgradeButtons[upgrade.Key]
		if widgets then
			local level = player:GetAttribute("Upgrade_" .. upgrade.Key) or 0
			widgets.nameLabel.Text = upgrade.Name .. "  Lv " .. level .. "/" .. upgrade.MaxLevel
			if level >= upgrade.MaxLevel then
				widgets.buyButton.Text = "MAXED"
				widgets.buyButton.BackgroundColor3 = Color3.fromRGB(70, 90, 100)
				widgets.buyButton.Active = false
			else
				local cost = UpgradeConfig.GetCost(upgrade, level)
				widgets.buyButton.Text = "BUY\n" .. cost .. " DIA"
				widgets.buyButton.Active = true
				if diamonds >= cost then
					widgets.buyButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
				else
					widgets.buyButton.BackgroundColor3 = Color3.fromRGB(100, 80, 80)
				end
			end
		end
	end
end

local function refreshStats()
	local leaderstats = player:FindFirstChild("leaderstats")
	local clicksValue = leaderstats and leaderstats:FindFirstChild("Clicks")
	local coinsValue = leaderstats and leaderstats:FindFirstChild("Coins")
	local diamondsValue = leaderstats and leaderstats:FindFirstChild("Diamonds")
	clicksLabel.Text = "Clicks: " .. (clicksValue and clicksValue.Value or 0)
	coinsLabel.Text = "Coins: " .. (coinsValue and coinsValue.Value or 0)
	diamondsLabel.Text = "Diamonds: " .. (diamondsValue and diamondsValue.Value or 0)
	perClickLabel.Text = "+" .. formatAmount(player:GetAttribute("PerClick") or 1) .. " coins per meter"
	refreshBoxButton()
end

-- Watch for stats changes
local function hookLeaderstats()
	local leaderstats = player:WaitForChild("leaderstats", 10)
	if not leaderstats then return end
	local clicksValue = leaderstats:WaitForChild("Clicks", 10)
	if not clicksValue then return end
	clicksValue.Changed:Connect(function()
		refreshStats()
		refreshShop()
	end)
	local coinsValue = leaderstats:WaitForChild("Coins", 10)
	if coinsValue then
		coinsValue.Changed:Connect(refreshStats)
	end
	local diamondsValue = leaderstats:WaitForChild("Diamonds", 10)
	if diamondsValue then
		diamondsValue.Changed:Connect(refreshUpgrades)
		diamondsValue.Changed:Connect(refreshStats)
	end
	refreshStats()
	refreshShop()
	refreshUpgrades()
end
task.spawn(hookLeaderstats)

player:GetAttributeChangedSignal("PerClick"):Connect(refreshStats)
for _, upgrade in UpgradeConfig.List do
	player:GetAttributeChangedSignal("Upgrade_" .. upgrade.Key):Connect(refreshUpgrades)
end

-- Restore owned phonks after respawn (attributes persist)
local function loadOwned()
	local ownedAttr = player:GetAttribute("OwnedPhonks")
	if ownedAttr then
		for _, name in string.split(ownedAttr, ",") do
			if name ~= "" then
				owned[name] = true
			end
		end
		refreshShop()
	end
end
loadOwned()

unlockEvent.OnClientEvent:Connect(function(phonkName)
	owned[phonkName] = true
	refreshShop()
end)

-- Server tells everyone which phonk is now playing
playEvent.OnClientEvent:Connect(function(phonkName)
	currentlyPlaying = phonkName
	refreshShop()
end)

shopToggle.MouseButton1Click:Connect(function()
	shopFrame.Visible = not shopFrame.Visible
	if shopFrame.Visible then
		upgradeFrame.Visible = false
	end
end)

upgradeToggle.MouseButton1Click:Connect(function()
	upgradeFrame.Visible = not upgradeFrame.Visible
	if upgradeFrame.Visible then
		shopFrame.Visible = false
	end
end)

-- Click handling with button squish animation
-- Listens for left-clicks and mobile taps anywhere on screen via UserInputService.
-- This never blocks other input, so right-click camera rotation keeps working.
-- gameProcessed is true when tapping other UI (shop buttons etc.), so those stay separate.
local UserInputService = game:GetService("UserInputService")
local lastClickTime = 0
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.UserInputType ~= Enum.UserInputType.MouseButton1
		and input.UserInputType ~= Enum.UserInputType.Touch then
		return
	end

	-- Simple anti-autoclicker rate limit (max 20 clicks/second)
	local now = os.clock()
	if now - lastClickTime < 0.05 then return end
	lastClickTime = now

	clickEvent:FireServer()
	showPopup(player:GetAttribute("PerClick") or 1, input.Position)

	-- Hide the "CLICK ME!" hint after the first click so it stops covering the screen
	local activeText = clickText
	if activeText and activeText.Parent then
		clickText = nil
		local hideInfo = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
		TweenService:Create(activeText, hideInfo, { TextTransparency = 1 }):Play()
		local stroke = activeText:FindFirstChildOfClass("UIStroke")
		if stroke then
			TweenService:Create(stroke, hideInfo, { Transparency = 1 }):Play()
		end
		task.delay(0.6, function()
			activeText.Visible = false
		end)
	else
		return
	end

	local squish = TweenService:Create(activeText, TweenInfo.new(0.08, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Size = UDim2.new(0, 260, 0, 260),
		Position = UDim2.new(0.5, -130, 1, -390),
	})
	squish:Play()
	squish.Completed:Connect(function()
		TweenService:Create(activeText, TweenInfo.new(0.12, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
			Size = UDim2.new(0, 300, 0, 300),
			Position = UDim2.new(0.5, -150, 1, -400),
		}):Play()
	end)
end)

-- Mystery box opening overlay
local overlay = Instance.new("Frame")
overlay.Name = "BoxOverlay"
overlay.Size = UDim2.fromScale(1, 1)
overlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
overlay.BackgroundTransparency = 0.4
overlay.Visible = false
overlay.ZIndex = 10
overlay.Parent = screenGui

local panel = Instance.new("Frame")
panel.Size = UDim2.new(0, 340, 0, 240)
panel.Position = UDim2.new(0.5, -170, 0.5, -120)
panel.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
panel.BorderSizePixel = 0
panel.ZIndex = 11
panel.Parent = overlay

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 14)
panelCorner.Parent = panel

local shuffleLabel = Instance.new("TextLabel")
shuffleLabel.Name = "ShuffleLabel"
shuffleLabel.Size = UDim2.new(1, -20, 0, 100)
shuffleLabel.Position = UDim2.new(0, 10, 0, 20)
shuffleLabel.BackgroundTransparency = 1
shuffleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
shuffleLabel.TextScaled = true
shuffleLabel.Font = Enum.Font.FredokaOne
shuffleLabel.Text = "..."
shuffleLabel.ZIndex = 12
shuffleLabel.Parent = panel

local statusLabel = Instance.new("TextLabel")
statusLabel.Name = "StatusLabel"
statusLabel.Size = UDim2.new(1, -20, 0, 40)
statusLabel.Position = UDim2.new(0, 10, 0, 130)
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.fromRGB(255, 200, 60)
statusLabel.TextScaled = true
statusLabel.Font = Enum.Font.FredokaOne
statusLabel.Text = "OPENING..."
statusLabel.ZIndex = 12
statusLabel.Parent = panel

local closeButton = Instance.new("TextButton")
closeButton.Name = "CloseButton"
closeButton.Size = UDim2.new(0, 120, 0, 40)
closeButton.Position = UDim2.new(0.5, -60, 0, 180)
closeButton.BackgroundColor3 = Color3.fromRGB(85, 200, 85)
closeButton.Text = "CLOSE"
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.TextScaled = true
closeButton.Font = Enum.Font.FredokaOne
closeButton.Visible = false
closeButton.ZIndex = 12
closeButton.Parent = panel

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 10)
closeCorner.Parent = closeButton

closeButton.MouseButton1Click:Connect(function()
	overlay.Visible = false
end)

-- Box opening animation: shuffle phonk names, slow down, reveal the result
local function playBoxAnimation(phonkName, isNew)
	overlay.Visible = true
	closeButton.Visible = false
	statusLabel.Text = "OPENING..."

	task.spawn(function()
		-- Shuffle through random phonk names, slowing down over time
		local delay = 0.05
		while delay < 0.3 do
			local randomPhonk = PhonkConfig.List[math.random(#PhonkConfig.List)]
			shuffleLabel.Text = randomPhonk.Name
			shuffleLabel.TextColor3 = randomPhonk.Color
			task.wait(delay)
			delay += 0.022
		end

		-- Reveal the actual result
		local phonk = PhonkConfig.ByName[phonkName]
		shuffleLabel.Text = phonkName
		shuffleLabel.TextColor3 = phonk and phonk.Color or Color3.fromRGB(255, 255, 255)
		if isNew then
			statusLabel.Text = "NEW PHONK UNLOCKED!"
			statusLabel.TextColor3 = Color3.fromRGB(85, 200, 85)
		else
			statusLabel.Text = "DUPLICATE! +" .. PhonkConfig.DuplicateRefund .. " coins back"
			statusLabel.TextColor3 = Color3.fromRGB(255, 170, 60)
		end

		-- Pop animation on the panel
		local pop = TweenService:Create(panel, TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
			Size = UDim2.new(0, 380, 0, 260),
			Position = UDim2.new(0.5, -190, 0.5, -130),
		})
		pop:Play()
		pop.Completed:Connect(function()
			TweenService:Create(panel, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
				Size = UDim2.new(0, 340, 0, 240),
				Position = UDim2.new(0.5, -170, 0.5, -120),
			}):Play()
		end)

		closeButton.Visible = true
	end)
end

buyBoxEvent.OnClientEvent:Connect(playBoxAnimation)

boxButton.MouseButton1Click:Connect(function()
	local leaderstats = player:FindFirstChild("leaderstats")
	local coinsValue = leaderstats and leaderstats:FindFirstChild("Coins")
	if coinsValue and coinsValue.Value >= PhonkConfig.BoxCost then
		buyBoxEvent:FireServer()
	end
end)

-- ===== Item collection =====
-- Items randomly drop while clicking and are listed in one window,
-- opened with a button next to the CARS toggle (like the song button).
local itemCounts = {}

local function parseOwnedItems()
	itemCounts = {}
	local attr = player:GetAttribute("OwnedItems")
	if typeof(attr) == "string" and attr ~= "" then
		for _, entry in string.split(attr, ",") do
			local name, count = string.match(entry, "^(.-):(%d+)$")
			if name then
				itemCounts[name] = tonumber(count) or 1
			end
		end
	end
end

local itemsToggle = Instance.new("TextButton")
itemsToggle.Name = "ItemsToggle"
itemsToggle.Size = UDim2.new(0, 120, 0, 48)
itemsToggle.Position = UDim2.new(1, -132, 0, 116)
itemsToggle.BackgroundColor3 = Color3.fromRGB(255, 150, 200)
itemsToggle.Text = "🎒 ITEMS"
itemsToggle.TextColor3 = Color3.fromRGB(60, 20, 40)
itemsToggle.TextScaled = true
itemsToggle.Font = Enum.Font.FredokaOne
itemsToggle.Parent = screenGui

local itemsToggleCorner = Instance.new("UICorner")
itemsToggleCorner.CornerRadius = UDim.new(0, 12)
itemsToggleCorner.Parent = itemsToggle

local itemsFrame = Instance.new("Frame")
itemsFrame.Name = "ItemsFrame"
itemsFrame.Size = UDim2.new(0, 360, 0, 420)
itemsFrame.Position = UDim2.new(1, -500, 0, 68)
itemsFrame.BackgroundColor3 = Color3.fromRGB(40, 25, 45)
itemsFrame.BackgroundTransparency = 0.1
itemsFrame.BorderSizePixel = 0
itemsFrame.Visible = false
itemsFrame.Parent = screenGui

local itemsFrameCorner = Instance.new("UICorner")
itemsFrameCorner.CornerRadius = UDim.new(0, 12)
itemsFrameCorner.Parent = itemsFrame

local itemsTitle = Instance.new("TextLabel")
itemsTitle.Size = UDim2.new(1, 0, 0, 40)
itemsTitle.BackgroundTransparency = 1
itemsTitle.Text = "🎒 MY COLLECTION"
itemsTitle.TextColor3 = Color3.fromRGB(255, 150, 200)
itemsTitle.TextScaled = true
itemsTitle.Font = Enum.Font.FredokaOne
itemsTitle.Parent = itemsFrame

-- Overall drop chance shown under the title
local itemsSubtitle = Instance.new("TextLabel")
itemsSubtitle.Name = "DropChanceInfo"
itemsSubtitle.Size = UDim2.new(1, 0, 0, 18)
itemsSubtitle.Position = UDim2.new(0, 0, 0, 40)
itemsSubtitle.BackgroundTransparency = 1
itemsSubtitle.Text = "Drop chance: " .. string.format("%.1f", ItemConfig.DropChance * 100) .. "% per click"
itemsSubtitle.TextColor3 = Color3.fromRGB(200, 170, 210)
itemsSubtitle.TextScaled = true
itemsSubtitle.Font = Enum.Font.FredokaOne
itemsSubtitle.Parent = itemsFrame

local itemsScroll = Instance.new("ScrollingFrame")
itemsScroll.Name = "ItemList"
itemsScroll.Size = UDim2.new(1, -16, 1, -74)
itemsScroll.Position = UDim2.new(0, 8, 0, 68)
itemsScroll.BackgroundTransparency = 1
itemsScroll.BorderSizePixel = 0
itemsScroll.ScrollBarThickness = 6
itemsScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
itemsScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
itemsScroll.Parent = itemsFrame

local itemsLayout = Instance.new("UIListLayout")
itemsLayout.Padding = UDim.new(0, 6)
itemsLayout.SortOrder = Enum.SortOrder.LayoutOrder
itemsLayout.Parent = itemsScroll

local itemRows = {}
local totalItemWeight = 0
for _, item in ItemConfig.List do
	totalItemWeight += item.Weight
end
for index, item in ItemConfig.List do
	local row = Instance.new("Frame")
	row.Name = item.Name
	row.Size = UDim2.new(1, 0, 0, 56)
	row.BackgroundColor3 = Color3.fromRGB(55, 35, 60)
	row.BorderSizePixel = 0
	row.LayoutOrder = index
	row.Parent = itemsScroll

	local rowCorner = Instance.new("UICorner")
	rowCorner.CornerRadius = UDim.new(0, 10)
	rowCorner.Parent = row

	local emojiLabel = Instance.new("TextLabel")
	emojiLabel.Size = UDim2.new(0, 36, 0, 36)
	emojiLabel.Position = UDim2.new(0, 10, 0.5, -18)
	emojiLabel.BackgroundTransparency = 1
	emojiLabel.Text = item.Emoji
	emojiLabel.TextScaled = true
	emojiLabel.Font = Enum.Font.FredokaOne
	emojiLabel.Parent = row

	local nameLabel = Instance.new("TextLabel")
	nameLabel.Size = UDim2.new(1, -170, 0, 26)
	nameLabel.Position = UDim2.new(0, 56, 0, 6)
	nameLabel.BackgroundTransparency = 1
	nameLabel.Text = item.Name
	nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	nameLabel.TextScaled = true
	nameLabel.TextXAlignment = Enum.TextXAlignment.Left
	nameLabel.Font = Enum.Font.FredokaOne
	nameLabel.Parent = row

	local rarityLabel = Instance.new("TextLabel")
	rarityLabel.Size = UDim2.new(1, -170, 0, 18)
	rarityLabel.Position = UDim2.new(0, 56, 0, 32)
	rarityLabel.BackgroundTransparency = 1
	rarityLabel.Text = item.Rarity .. " • " .. string.format("%.1f", item.Weight / totalItemWeight * 100) .. "% drop"
	rarityLabel.TextColor3 = item.Color
	rarityLabel.TextScaled = true
	rarityLabel.TextXAlignment = Enum.TextXAlignment.Left
	rarityLabel.Font = Enum.Font.FredokaOne
	rarityLabel.Parent = row

	local countLabel = Instance.new("TextLabel")
	countLabel.Name = "CountLabel"
	countLabel.Size = UDim2.new(0, 90, 0, 36)
	countLabel.Position = UDim2.new(1, -98, 0.5, -18)
	countLabel.BackgroundColor3 = Color3.fromRGB(45, 28, 50)
	countLabel.Text = "0/1"
	countLabel.TextColor3 = item.Color
	countLabel.TextScaled = true
	countLabel.Font = Enum.Font.FredokaOne
	countLabel.Parent = row

	local countCorner = Instance.new("UICorner")
	countCorner.CornerRadius = UDim.new(0, 8)
	countCorner.Parent = countLabel

	itemRows[item.Name] = {row = row, countLabel = countLabel}
end

local function refreshItems()
	parseOwnedItems()
	local uniqueCount = 0
	for name, count in itemCounts do
		local widgets = itemRows[name]
		if widgets then
			widgets.countLabel.Text = count .. "/1"
			widgets.row.BackgroundColor3 = Color3.fromRGB(45, 70, 50)
		end
	end
	for name, widgets in itemRows do
		if not itemCounts[name] then
			widgets.countLabel.Text = "0/1"
			widgets.row.BackgroundColor3 = Color3.fromRGB(55, 35, 60)
		end
	end
	for _ in itemCounts do
		uniqueCount += 1
	end
	itemsToggle.Text = "🎒 " .. uniqueCount .. "/" .. #ItemConfig.List
end

itemsToggle.MouseButton1Click:Connect(function()
	itemsFrame.Visible = not itemsFrame.Visible
	if itemsFrame.Visible then
		shopFrame.Visible = false
		upgradeFrame.Visible = false
	end
end)

player:GetAttributeChangedSignal("OwnedItems"):Connect(refreshItems)
refreshItems()

-- Safety net: re-read the OwnedItems attribute periodically so the counter
-- always stays in sync even if an attribute-changed signal is missed.
task.spawn(function()
	while true do
		task.wait(2)
		refreshItems()
	end
end)

-- Item drop celebration popup
itemDropEvent.OnClientEvent:Connect(function(itemName, newCount)
	refreshItems()
	local item = ItemConfig.ByName[itemName]
	local emoji = item and item.Emoji or "🎁"
	local color = item and item.Color or Color3.fromRGB(255, 255, 255)

	local dropPopup = Instance.new("TextLabel")
	dropPopup.Size = UDim2.new(0, 340, 0, 70)
	dropPopup.Position = UDim2.new(0.5, -170, 0.5, -140)
	dropPopup.BackgroundTransparency = 1
	dropPopup.Text = "ITEM GET! " .. emoji .. " " .. itemName .. " x" .. newCount
	dropPopup.TextColor3 = color
	dropPopup.TextStrokeTransparency = 0.2
	dropPopup.TextScaled = true
	dropPopup.Font = Enum.Font.FredokaOne
	dropPopup.ZIndex = 20
	dropPopup.Parent = screenGui

	local tween = TweenService:Create(dropPopup, TweenInfo.new(2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Position = UDim2.new(0.5, -170, 0.5, -210),
		TextTransparency = 1,
		TextStrokeTransparency = 1,
	})
	tween:Play()
	tween.Completed:Connect(function()
		dropPopup:Destroy()
	end)
end)

-- ===== Car horn =====
-- Press H (or tap the HORN button while driving) to honk.
local hornButton = Instance.new("TextButton")
hornButton.Name = "HornButton"
hornButton.Size = UDim2.new(0, 120, 0, 48)
hornButton.Position = UDim2.new(1, -132, 0, 428)
hornButton.BackgroundColor3 = Color3.fromRGB(255, 220, 90)
hornButton.Text = "📢 HORN (H)"
hornButton.TextColor3 = Color3.fromRGB(70, 50, 0)
hornButton.TextScaled = true
hornButton.Font = Enum.Font.FredokaOne
hornButton.Visible = false
hornButton.Parent = screenGui

local hornCorner = Instance.new("UICorner")
hornCorner.CornerRadius = UDim.new(0, 12)
hornCorner.Parent = hornButton

local function fireHonk()
	honkEvent:FireServer()
end

hornButton.MouseButton1Click:Connect(fireHonk)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.H then
		fireHonk()
	end
end)

-- Show the HORN button only while driving a car
local function watchSeated()
	local character = player.Character or player.CharacterAdded:Wait()
	local humanoid = character:WaitForChild("Humanoid", 10)
	if not humanoid then return end
	local function updateHornVisible()
		hornButton.Visible = humanoid.SeatPart ~= nil
	end
	humanoid:GetPropertyChangedSignal("SeatPart"):Connect(updateHornVisible)
	updateHornVisible()
	player.CharacterAdded:Connect(function(newCharacter)
		local newHumanoid = newCharacter:WaitForChild("Humanoid", 10)
		if newHumanoid then
			newHumanoid:GetPropertyChangedSignal("SeatPart"):Connect(function()
				hornButton.Visible = newHumanoid.SeatPart ~= nil
			end)
			hornButton.Visible = false
		end
	end)
end
task.spawn(watchSeated)

-- Click sound for every on-screen button (existing and future ones)
local clickSound = Instance.new("Sound")
clickSound.SoundId = "rbxassetid://88442833509532"
clickSound.Volume = 0.5
clickSound.Parent = screenGui

local function hookClickSound(button)
	button.Activated:Connect(function()
		clickSound:Play()
	end)
end
for _, descendant in screenGui:GetDescendants() do
	if descendant:IsA("GuiButton") then
		hookClickSound(descendant)
	end
end
screenGui.DescendantAdded:Connect(function(descendant)
	if descendant:IsA("GuiButton") then
		hookClickSound(descendant)
	end
end)
