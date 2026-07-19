local player = game.Players.LocalPlayer
local gui = script.Parent

-- สร้าง Frame หลัก (เมนู)
local menuFrame = Instance.new("Frame", gui)
menuFrame.Size = UDim2.new(0, 300, 0, 400)
menuFrame.Position = UDim2.new(0.1, 0, 0.2, 0)
menuFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
menuFrame.Active = true -- ทำให้กดแล้วไม่ทะลุไปกดสิ่งของข้างหลัง
menuFrame.Draggable = false -- ป้องกันการย้ายเมนู

-- รายชื่อผู้เล่น (ตัวอย่าง)
local nameLabel = Instance.new("TextLabel", menuFrame)
nameLabel.Text = "Player: " .. player.Name
nameLabel.Size = UDim2.new(1, 0, 0, 50)

-- แสดงพลังชีวิต (Health)
local healthLabel = Instance.new("TextLabel", menuFrame)
healthLabel.Position = UDim2.new(0, 0, 0, 50)
healthLabel.Size = UDim2.new(1, 0, 0, 30)

-- ฟังก์ชันอัปเดตข้อมูลแบบ Real-time
game:GetService("RunService").RenderStepped:Connect(function()
    healthLabel.Text = "HP: " .. math.floor(player.Character.Humanoid.Health)
    
    -- ตรวจสอบไอเทมที่ถือ (ต้องเป็น Tool ใน Backpack)
    local tool = player.Character:FindFirstChildOfClass("Tool")
    if tool then
        -- แสดงชื่อไอเทมในเมนู
    end
end)

-- ปุ่มล็อค (Lock Button)
local lockBtn = Instance.new("TextButton", menuFrame)
lockBtn.Text = "ล็อคเป้าหมาย"
lockBtn.Position = UDim2.new(0.1, 0, 0.7, 0)
lockBtn.Size = UDim2.new(0.8, 0, 0, 50)

lockBtn.MouseButton1Click:Connect(function()
    print("ระบบล็อคทำงาน")
    -- ใส่ Logic ของคุณที่นี่
end)
