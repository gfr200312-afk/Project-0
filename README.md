-- Crear ScreenGui y ponerlo en PlayerGui
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Crear un Frame negro pequeño
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 200, 0, 100) -- ancho 200px, alto 100px
frame.Position = UDim2.new(0.5, -100, 0.5, -50) -- centrado en pantalla
frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0) -- negro
frame.BorderSizePixel = 0
frame.Parent = screenGui
# Project-0
