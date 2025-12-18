local character = script.Parent
local root = character:WaitForChild("HumanoidRootPart")

-- Attachment
local attachment = Instance.new("Attachment")
attachment.Position = Vector3.new(0, 1, 0)
attachment.Parent = root

-- ParticleEmitter
local confete = Instance.new("ParticleEmitter")
confete.Parent = attachment
confete.Texture = "rbxassetid://241594314" -- textura de confete
confete.Rate = 250
confete.Lifetime = NumberRange.new(1.2, 2)
confete.Speed = NumberRange.new(7, 12)
confete.SpreadAngle = Vector2.new(360, 360)
confete.Rotation = NumberRange.new(0, 360)
confete.RotSpeed = NumberRange.new(-180, 180)

confete.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 0)),
	ColorSequenceKeypoint.new(0.5, Color3.fromRGB(0, 255, 0)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 0, 255))
})

confete.Size = NumberSequence.new({
	NumberSequenceKeypoint.new(0, 0.35),
	NumberSequenceKeypoint.new(1, 0.1)
})

confete.Enabled = true

-- Duração
task.wait(5)
confete.Enabled = false

task.wait(2)
attachment:Destroy()
