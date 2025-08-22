-- Script GUI para deixar a cabeça dos players grande
-- Coloque este LocalScript dentro de um TextButton

local button = script.Parent
local Players = game:GetService("Players")

button.Text = "Cabeça Grande"
button.MouseButton1Click:Connect(function()
	for _, player in ipairs(Players:GetPlayers()) do
		if player.Character and player.Character:FindFirstChild("Head") then
			local head = player.Character.Head
			-- Aumenta a cabeça
			head.Size = Vector3.new(5, 5, 5)
			
			-- Reposiciona o Motor6D para não bugar
			local neck = head:FindFirstChild("Neck")
			if neck then
				neck.C0 = CFrame.new(0, -head.Size.Y/2, 0)
			end
		end
	end
end)
