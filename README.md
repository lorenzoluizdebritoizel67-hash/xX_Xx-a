local Players = game:GetService("Players")
local SoundService = game:GetService("SoundService")

local FILE_NAME = "voce-nao-tem-aura.mp3"

if type(getcustomasset) ~= "function" then
	warn("Este executor nao suporta getcustomasset.")
	return
end

if type(isfile) == "function" and not isfile(FILE_NAME) then
	warn("Arquivo nao encontrado na pasta workspace:", FILE_NAME)
	return
end

local okAsset, assetId = pcall(getcustomasset, FILE_NAME)
if not okAsset or not assetId then
	warn("Falha ao gerar custom asset para:", FILE_NAME)
	return
end

local oldSound = SoundService:FindFirstChild("LocalAuraSound")
if oldSound then
	oldSound:Destroy()
end

local sound = Instance.new("Sound")
sound.Name = "LocalAuraSound"
sound.SoundId = assetId
sound.Volume = 1
sound.Looped = false
sound.Parent = SoundService

if not sound.IsLoaded then
	sound.Loaded:Wait()
end

sound:Play()
