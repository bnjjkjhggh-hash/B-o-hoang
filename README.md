local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "DepZaiHoang"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.fromOffset(340, 390)
main.Position = UDim2.new(0.5, -170, 0.5, -195)
main.BackgroundColor3 = Color3.fromRGB(25, 20, 42)
main.BorderSizePixel = 0
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 14)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 54)
title.BackgroundColor3 = Color3.fromRGB(103, 55, 170)
title.BorderSizePixel = 0
title.Text = "ĐẸP ZAI HOÀNG 👑👑"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 20
title.Font = Enum.Font.GothamBold
title.Parent = main
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 14)

local sidebar = Instance.new("Frame")
sidebar.Position = UDim2.fromOffset(8, 64)
sidebar.Size = UDim2.fromOffset(112, 316)
sidebar.BackgroundTransparency = 1
sidebar.Parent = main

local content = Instance.new("Frame")
content.Position = UDim2.fromOffset(128, 64)
content.Size = UDim2.new(1, -136, 1, -72)
content.BackgroundTransparency = 1
content.Parent = main

local function clearContent()
    for _, child in ipairs(content:GetChildren()) do
        child:Destroy()
    end
end

local function addActionButton(label, y, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, 0, 0, 42)
    button.Position = UDim2.fromOffset(0, y)
    button.BackgroundColor3 = Color3.fromRGB(75, 51, 116)
    button.BorderSizePixel = 0
    button.Text = label
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 13
    button.Font = Enum.Font.GothamBold
    button.Parent = content
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)
    button.MouseButton1Click:Connect(callback)
    return button
end

local function addInfo(text, y)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 0, 54)
    label.Position = UDim2.fromOffset(0, y)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(230, 220, 255)
    label.TextSize = 13
    label.TextWrapped = true
    label.Font = Enum.Font.Gotham
    label.Parent = content
end

local function showPage(page)
    clearContent()

    if page == "Farm" then
        addInfo("Tính năng Farm mẫu. Cần kết nối với hệ thống trứng của game.", 0)
        addActionButton("Auto Cướp Trứng: OFF", 64, function()
            warn("Chưa kết nối hệ thống trứng của game.")
        end)
        addActionButton("Tự Về Nhà", 114, function()
            warn("Hãy kết nối nút này với căn cứ của người chơi trong game của bạn.")
        end)
        addActionButton("Thu Thập Trứng", 164, function()
            warn("Chưa kết nối hệ thống thu thập trứng.")
        end)

    elseif page == "Thú cưng" then
        addInfo("Quản lý thú cưng trong game của bạn.", 0)
        addActionButton("Mở Trứng", 64, function()
            warn("Chưa kết nối hệ thống mở trứng.")
        end)
        addActionButton("Cho Thú Ăn", 114, function()
            warn("Chưa kết nối hệ thống cho thú ăn.")
        end)
        addActionButton("Tiến Hóa", 164, function()
            warn("Chưa kết nối hệ thống tiến hóa.")
        end)

    elseif page == "Sự kiện" then
        addInfo("Khu vực sự kiện và phần thưởng.", 0)
        addActionButton("Xem Sự Kiện", 64, function()
            warn("Chưa thiết lập sự kiện.")
        end)
        addActionButton("Nhận Quà", 114, function()
            warn("Chưa thiết lập phần thưởng.")
        end)

    elseif page == "Cài đặt" then
        addInfo("Tùy chỉnh giao diện menu.", 0)
        addActionButton("Ẩn Menu", 64, function()
            main.Visible = false
        end)
        addActionButton("Hiện Menu", 114, function()
            main.Visible = true
        end)

    elseif page == "Thông tin" then
        addInfo("ĐẸP ZAI HOÀNG 👑👑\nPhiên bản V1\nMenu dành cho game Roblox Studio của bạn.", 0)
    end
end

local pages = {"Farm", "Thú cưng", "Sự kiện", "Cài đặt", "Thông tin"}

for index, page in ipairs(pages) do
    local button = Instance.new("TextButton")
    button.Name = page
    button.Size = UDim2.new(1, 0, 0, 44)
    button.Position = UDim2.fromOffset(0, (index - 1) * 51)
    button.BackgroundColor3 = Color3.fromRGB(65, 43, 100)
    button.BorderSizePixel = 0
    button.Text = page
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 13
    button.Font = Enum.Font.GothamBold
    button.Parent = sidebar
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

    button.MouseButton1Click:Connect(function()
        showPage(page)
    end)
end

-- Nút nổi để mở lại menu sau khi ẩn.
local reopen = Instance.new("TextButton")
reopen.Name = "OpenMenu"
reopen.Size = UDim2.fromOffset(54, 54)
reopen.Position = UDim2.new(0, 18, 0.5, -27)
reopen.BackgroundColor3 = Color3.fromRGB(103, 55, 170)
reopen.BorderSizePixel = 0
reopen.Text = "👑"
reopen.TextSize = 26
reopen.Parent = gui
Instance.new("UICorner", reopen).CornerRadius = UDim.new(1, 0)
reopen.MouseButton1Click:Connect(function()
    main.Visible = not main.Visible
end)

showPage("Farm")


