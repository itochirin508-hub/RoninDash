# RoninDash
-- RONINDASH SCRIPT (LocalScript)
-- Local: StarterPlayer > StarterCharacterScripts

local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

-- Configurações do Dash
local DASH_KEY = Enum.KeyCode.Q
local DASH_SPEED = 120
local DASH_DURATION = 0.2
local COOLDOWN_TIME = 1.5
local isCooldown = false

-- Função para criar o rastro Neon (Futurista)
local function criarRastroNeon()
	local attachment0 = Instance.new("Attachment")
	attachment0.Parent = rootPart
	
	local attachment1 = Instance.new("Attachment")
	attachment1.Position = Vector3.new(0, 1, 0) -- Dá espessura ao rastro
	attachment1.Parent = rootPart

	local trail = Instance.new("Trail")
	trail.Attachment0 = attachment0
	trail.Attachment1 = attachment1
	trail.Lifetime = 0.4
	-- Cores Neon (Ciano e Magenta)
	trail.Color = ColorSequence.new{
		ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 255, 255)), 
		ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 0, 255))
	}
	trail.LightEmission = 1 -- Faz o rastro brilhar
	trail.Transparency = NumberSequence.new{
		NumberSequenceKeypoint.new(0, 0),
		NumberSequenceKeypoint.new(1, 1)
	}
	trail.Parent = rootPart
	
	-- Limpa o rastro depois de um tempo
	task.delay(1, function()
		trail:Destroy()
		attachment0:Destroy()
		attachment1:Destroy()
	end)
end

-- Função para criar o Texto 3D saindo para a direita (➡️)
local function criarTextoHolografico()
	local billboard = Instance.new("BillboardGui")
	billboard.Name = "RoninDashText"
	billboard.Size = UDim2.new(6, 0, 2, 0)
	billboard.StudsOffset = Vector3.new(2, 2, 0) -- Começa um pouco para a direita
	billboard.AlwaysOnTop = true
	billboard.Parent = rootPart

	local textLabel = Instance.new("TextLabel")
	textLabel.Size = UDim2.new(1, 0, 1, 0)
	textLabel.BackgroundTransparency = 1
	textLabel.Text = "RONINDASH ➡️"
	textLabel.TextColor3 = Color3.fromRGB(0, 255, 255) -- Ciano Neon
	textLabel.TextStrokeTransparency = 0
	textLabel.TextStrokeColor3 = Color3.fromRGB(255, 0, 255) -- Contorno Magenta
	textLabel.Font = Enum.Font.FredokaOne -- Fonte futurista/robusta
	textLabel.TextScaled = true
	textLabel.Parent = billboard

	-- Animação: O texto voa para a direita e desaparece
	task.spawn(function()
		local tempoTotal = 0.5
		local tempoPassado = 0
		
		while tempoPassado < tempoTotal do
			local delta = RunService.RenderStepped:Wait()
			tempoPassado += delta
			local progresso = tempoPassado / tempoTotal
			
			-- Move para a direita (eixo X)
			billboard.StudsOffset = billboard.StudsOffset + Vector3.new(delta * 15, 0, 0)
			
			-- Desaparece aos poucos
			textLabel.TextTransparency = progresso
			textLabel.TextStrokeTransparency = progresso
		end
		billboard:Destroy()
	end)
end

-- Função principal do Dash
local function executarDash()
	if isCooldown then return end
	isCooldown = true

	-- Efeitos Visuais
	criarRastroNeon()
	criarTextoHolografico()

	-- Física do Dash
	local direcao = rootPart.CFrame.LookVector
	local novaVelocidade = Instance.new("LinearVelocity")
	
	-- Criar attachment necessário para o LinearVelocity
	local attachmentDash = Instance.new("Attachment")
	attachmentDash.Parent = rootPart
	
	novaVelocidade.Attachment0 = attachmentDash
	novaVelocidade.MaxForce = math.huge
	novaVelocidade.VectorVelocity = direcao * DASH_SPEED
	novaVelocidade.Parent = rootPart
	
	-- Som (opcional - coloque o ID de um som futurista aqui se quiser)
	-- local som = Instance.new("Sound", rootPart)
	-- som.SoundId = "rbxassetid://SEU_ID_AQUI"
	-- som:Play()

	-- Para o dash depois do tempo determinado
	task.delay(DASH_DURATION, function()
		if novaVelocidade then
			novaVelocidade:Destroy()
			attachmentDash:Destroy()
		end
	end)

	-- Tempo de recarga (Cooldown)
	task.delay(COOLDOWN_TIME, function()
		isCooldown = false
	end)
end

-- Detectar o botão
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end -- Se o jogador estiver digitando no chat, ignora
	
	if input.KeyCode == DASH_KEY then
		executarDash()
	end
end)
