local plr = game.Players.LocalPlayer

local gui = Instance.new("ScreenGui", plr.PlayerGui)
gui.Name = "Hub"

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.fromScale(.3,.4)
frame.Position = UDim2.fromScale(.35,.3)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)

Instance.new("UICorner", frame).CornerRadius = UDim.new(0,12)

local function btn(txt, y, cb)
local b = Instance.new("TextButton", frame)
b.Size = UDim2.fromScale(.8,.15)
b.Position = UDim2.fromScale(.1,y)
b.Text = txt
b.BackgroundColor3 = Color3.fromRGB(50,50,50)
b.TextColor3 = Color3.new(1,1,1)
b.MouseButton1Click:Connect(cb)
end

-- Luz / FullBright
btn("Luz (FullBright)", .25, function()
loadstring(game:HttpGet("https://rawscripts.net/raw/UPD-You-VS-Homer-full-bright-83857"))()
end)

-- Homer ESP
btn("Homer ESP", .45, function()
loadstring(game:HttpGet("https://rawscripts.net/raw/UPD-You-VS-Homer-ESP-Homer-84445"))()
end)
