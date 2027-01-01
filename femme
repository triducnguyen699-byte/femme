--[[
    FEMME ULTIMATE • PINK EDITION
    Elegant pink GUI for Roblox
    GUI controls + visual performance toggle
]]

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

local FEMME_IMAGE = "rbxassetid://128377740678279"

local Pink = {
    Background = Color3.fromRGB(24, 17, 29),
    Panel = Color3.fromRGB(37, 25, 43),
    PanelLight = Color3.fromRGB(52, 34, 59),
    Pink = Color3.fromRGB(255, 145, 201),
    LightPink = Color3.fromRGB(255, 198, 225),
    Purple = Color3.fromRGB(184, 137, 220),
    White = Color3.fromRGB(255, 241, 249),
    Muted = Color3.fromRGB(177, 151, 174),
    Green = Color3.fromRGB(145, 224, 184)
}

local old = PlayerGui:FindFirstChild("FemmeUltimate")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "FemmeUltimate"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999
gui.Parent = PlayerGui

local function create(class, props, parent)
    local obj = Instance.new(class)
    for k, v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function corner(obj, radius)
    create("UICorner", {
        CornerRadius = UDim.new(0, radius)
    }, obj)
end

local function gradient(obj, c1, c2, rotation)
    create("UIGradient", {
        Color = ColorSequence.new(c1, c2),
        Rotation = rotation or 0
    }, obj)
end

local function tween(obj, time, props)
    local t = TweenService:Create(
        obj,
        TweenInfo.new(time, Enum.EasingStyle.Quint, Enum.EasingDirection.Out),
        props
    )
    t:Play()
    return t
end

local function label(parent, text, size, position, font, color)
    return create("TextLabel", {
        BackgroundTransparency = 1,
        Text = text,
        TextSize = size,
        Position = position,
        Size = UDim2.new(1, 0, 0, size + 12),
        Font = font or Enum.Font.GothamBold,
        TextColor3 = color or Pink.White,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent)
end

-- LOADING SCREEN

local loading = create("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundColor3 = Pink.Background,
    BorderSizePixel = 0
}, gui)

local loadTitle = label(
    loading,
    "FEMME",
    39,
    UDim2.new(0.10, 0, 0.30, 0),
    Enum.Font.GothamBlack,
    Pink.LightPink
)
loadTitle.Size = UDim2.new(0.45, 0, 0, 52)

local loadSub = label(
    loading,
    "ULTIMATE  •  PINK EDITION",
    12,
    UDim2.new(0.105, 0, 0.39, 0),
    Enum.Font.GothamBold,
    Pink.Purple
)

local loadStatus = label(
    loading,
    "ĐANG KHỞI ĐỘNG GIAO DIỆN...",
    11,
    UDim2.new(0.105, 0, 0.55, 0),
    Enum.Font.GothamMedium,
    Pink.Muted
)

local barBack = create("Frame", {
    Position = UDim2.new(0.105, 0, 0.62, 0),
    Size = UDim2.new(0.34, 0, 0, 7),
    BackgroundColor3 = Pink.PanelLight,
    BorderSizePixel = 0
}, loading)
corner(barBack, 10)

local bar = create("Frame", {
    Size = UDim2.new(0, 0, 1, 0),
    BackgroundColor3 = Pink.Pink,
    BorderSizePixel = 0
}, barBack)
corner(bar, 10)
gradient(bar, Pink.Pink, Pink.Purple, 0)

local loadingImage = create("ImageLabel", {
    BackgroundTransparency = 1,
    Image = FEMME_IMAGE,
    ImageTransparency = 1,
    Position = UDim2.new(0.59, 0, 0.08, 0),
    Size = UDim2.new(0.34, 0, 0.84, 0),
    ScaleType = Enum.ScaleType.Fit
}, loading)

tween(loadingImage, 1.2, {ImageTransparency = 0})

task.spawn(function()
    for i = 1, 100 do
        tween(bar, 0.035, {
            Size = UDim2.new(i / 100, 0, 1, 0)
        })
        loadStatus.Text = "ĐANG TẢI GIAO DIỆN...  " .. i .. "%"
        task.wait(0.025)
    end
    task.wait(0.35)
    tween(loading, 0.5, {BackgroundTransparency = 1})
    task.wait(0.55)
    loading:Destroy()
end)

-- MAIN WINDOW

local main = create("Frame", {
    Name = "MainMenu",
    Size = UDim2.new(0, 790, 0, 490),
    Position = UDim2.new(0.5, -395, 0.5, -245),
    BackgroundColor3 = Pink.Background,
    BorderSizePixel = 0,
    Visible = false
}, gui)
corner(main, 20)

local mainGradient = create("UIGradient", {
    Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(42, 26, 49)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(22, 17, 30))
    }),
    Rotation = 35
}, main)

-- Header

local header = create("Frame", {
    Size = UDim2.new(1, 0, 0, 62),
    BackgroundColor3 = Pink.Panel,
    BorderSizePixel = 0
}, main)
corner(header, 20)

local title = label(
    header,
    "  FEMME",
    23,
    UDim2.new(0, 12, 0, 10),
    Enum.Font.GothamBlack,
    Pink.LightPink
)
title.Size = UDim2.new(0, 190, 0, 32)

local edition = label(
    header,
    "ULTIMATE  /  PINK EDITION",
    9,
    UDim2.new(0, 17, 0, 37),
    Enum.Font.GothamBold,
    Pink.Purple
)

local close = create("TextButton", {
    Text = "×",
    TextSize = 27,
    Font = Enum.Font.GothamBold,
    TextColor3 = Pink.White,
    BackgroundColor3 = Color3.fromRGB(104, 53, 82),
    Size = UDim2.fromOffset(36, 36),
    Position = UDim2.new(1, -48, 0, 13),
    BorderSizePixel = 0,
    AutoButtonColor = false
}, header)
corner(close, 12)

-- Character display

local characterPanel = create("Frame", {
    Position = UDim2.new(0, 15, 0, 78),
    Size = UDim2.new(0, 235, 1, -94),
    BackgroundColor3 = Color3.fromRGB(43, 28, 49),
    BorderSizePixel = 0
}, main)
corner(characterPanel, 17)

local character = create("ImageLabel", {
    BackgroundTransparency = 1,
    Image = FEMME_IMAGE,
    Size = UDim2.new(1, -12, 1, -12),
    Position = UDim2.fromOffset(6, 6),
    ScaleType = Enum.ScaleType.Fit
}, characterPanel)

local characterName = label(
    characterPanel,
    "F E M M E",
    15,
    UDim2.new(0, 14, 1, -39),
    Enum.Font.GothamBlack,
    Pink.LightPink
)
characterName.TextXAlignment = Enum.TextXAlignment.Center
characterName.Size = UDim2.new(1, -28, 0, 24)

-- Right side

local right = create("Frame", {
    Position = UDim2.new(0, 265, 0, 78),
    Size = UDim2.new(1, -280, 1, -94),
    BackgroundTransparency = 1
}, main)

local sidebar = create("Frame", {
    Size = UDim2.new(0, 145, 1, 0),
    BackgroundColor3 = Pink.Panel,
    BorderSizePixel = 0
}, right)
corner(sidebar, 15)

local sideTitle = label(
    sidebar,
    "  DANH MỤC",
    10,
    UDim2.new(0, 4, 0, 12),
    Enum.Font.GothamBold,
    Pink.Muted
)

local categoryList = create("ScrollingFrame", {
    Position = UDim2.new(0, 7, 0, 40),
    Size = UDim2.new(1, -14, 1, -48),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 2,
    ScrollBarImageColor3 = Pink.Pink,
    CanvasSize = UDim2.new(0, 0, 0, 0),
    AutomaticCanvasSize = Enum.AutomaticSize.Y
}, sidebar)

local catLayout = create("UIListLayout", {
    Padding = UDim.new(0, 7),
    SortOrder = Enum.SortOrder.LayoutOrder
}, categoryList)

local content = create("Frame", {
    Position = UDim2.new(0, 157, 0, 0),
    Size = UDim2.new(1, -157, 1, 0),
    BackgroundColor3 = Pink.Panel,
    BorderSizePixel = 0
}, right)
corner(content, 15)

local pageTitle = label(
    content,
    "  TỔNG QUAN",
    17,
    UDim2.new(0, 12, 0, 13),
    Enum.Font.GothamBlack,
    Pink.LightPink
)

local pageSubtitle = label(
    content,
    "  Chọn danh mục để xem các tính năng",
    10,
    UDim2.new(0, 13, 0, 43),
    Enum.Font.GothamMedium,
    Pink.Muted
)

local itemScroll = create("ScrollingFrame", {
    Position = UDim2.new(0, 12, 0, 75),
    Size = UDim2.new(1, -24, 1, -88),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = Pink.Pink,
    AutomaticCanvasSize = Enum.AutomaticSize.Y,
    CanvasSize = UDim2.new(0, 0, 0, 0)
}, content)

local itemLayout = create("UIListLayout", {
    Padding = UDim.new(0, 8),
    SortOrder = Enum.SortOrder.LayoutOrder
}, itemScroll)

-- Notification

local function notify(message)
    local toast = create("TextLabel", {
        Text = message,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        TextColor3 = Pink.White,
        BackgroundColor3 = Pink.PanelLight,
        BorderSizePixel = 0,
        Size = UDim2.new(0, 265, 0, 43),
        Position = UDim2.new(1, 15, 1, -65),
        TextWrapped = true
    }, gui)
    corner(toast, 12)
    tween(toast, 0.35, {
        Position = UDim2.new(1, -280, 1, -65)
    })
    task.delay(2.5, function()
        if toast.Parent then
            tween(toast, 0.3, {
                Position = UDim2.new(1, 15, 1, -65),
                BackgroundTransparency = 1,
                TextTransparency = 1
            })
            task.wait(0.35)
            toast:Destroy()
        end
    end)
end

-- Page builder

local function clearItems()
    for _, child in ipairs(itemScroll:GetChildren()) do
        if child:IsA("GuiObject") and child ~= itemLayout then
            child:Destroy()
        end
    end
end

local function addItem(text, description, callback)
    local button = create("TextButton", {
        Size = UDim2.new(1, -3, 0, 59),
        BackgroundColor3 = Pink.PanelLight,
        Text = "",
        AutoButtonColor = false,
        BorderSizePixel = 0
    }, itemScroll)
    corner(button, 12)

    local name = label(
        button,
        text,
        12,
        UDim2.new(0, 13, 0, 8),
        Enum.Font.GothamBold,
        Pink.White
    )
    name.Size = UDim2.new(1, -55, 0, 19)

    local desc = label(
        button,
        description or "Femme Ultimate",
        9,
        UDim2.new(0, 13, 0, 30),
        Enum.Font.GothamMedium,
        Pink.Muted
    )
    desc.Size = UDim2.new(1, -55, 0, 17)

    local arrow = create("TextLabel", {
        Text = "›",
        TextSize = 25,
        Font = Enum.Font.GothamBold,
        TextColor3 = Pink.Pink,
        BackgroundTransparency = 1,
        Size = UDim2.fromOffset(30, 40),
        Position = UDim2.new(1, -36, 0.5, -20)
    }, button)

    button.MouseEnter:Connect(function()
        tween(button, 0.18, {BackgroundColor3 = Color3.fromRGB(77, 43, 72)})
    end)
    button.MouseLeave:Connect(function()
        tween(button, 0.18, {BackgroundColor3 = Pink.PanelLight})
    end)
    button.Activated:Connect(callback)
end

local categories = {
    {
        name = "TỔNG QUAN",
        icon = "✦",
        items = {
            {"FEMME ULTIMATE", "Chào mừng đến với Pink Edition"},
            {"GIAO DIỆN", "Menu phong cách hồng pastel"},
            {"TRẠNG THÁI", "Các tính năng hiển thị trong menu"}
        }
    },
    {
        name = "CÀY CẤP",
        icon = "✧",
        items = {
            {"Auto Farm Level", "Tùy chọn cày cấp"},
            {"Auto Quest", "Tùy chọn nhiệm vụ"},
            {"Auto Mastery", "Tùy chọn mastery"},
            {"Melee", "Ưu tiên võ"},
            {"Blox Fruit", "Ưu tiên trái ác quỷ"},
            {"Sword", "Ưu tiên kiếm"},
            {"Gun", "Ưu tiên súng"},
            {"Skill Z / X / C / V", "Cài đặt phím kỹ năng"}
        }
    },
    {
        name = "VẬT PHẨM",
        icon = "◇",
        items = {
            {"Soul Guitar", "Theo dõi tiến trình vật phẩm"},
            {"Cursed Dual Katana", "Song Kiếm"},
            {"Tushita", "Theo dõi vật phẩm"},
            {"Yama", "Theo dõi vật phẩm"},
            {"Hallow Scythe", "Theo dõi vật phẩm"},
            {"Dark Dagger", "Theo dõi vật phẩm"},
            {"Shark Anchor", "Theo dõi vật phẩm"},
            {"Rengoku", "Theo dõi vật phẩm"},
            {"Valkyrie Helmet", "Theo dõi vật phẩm"},
            {"Mirror Fractal", "Theo dõi vật phẩm"},
            {"God's Chalice", "Theo dõi vật phẩm"}
        }
    },
    {
        name = "RACE V4",
        icon = "♢",
        items = {
            {"Human V4", "Theo dõi race"},
            {"Rabbit V4", "Theo dõi race"},
            {"Shark V4", "Theo dõi race"},
            {"Angel V4", "Theo dõi race"},
            {"Ghoul V4", "Theo dõi race"},
            {"Cyborg V4", "Theo dõi race"},
            {"Blue Gear", "Theo dõi tiến trình"}
        }
    },
    {
        name = "BOSS HUNTER",
        icon = "⚔",
        items = {
            {"Rip Indra", "Theo dõi boss"},
            {"Dough King", "Theo dõi boss"},
            {"Cake Prince", "Theo dõi boss"},
            {"Darkbeard", "Theo dõi boss"},
            {"Soul Reaper", "Theo dõi boss"},
            {"Longma", "Theo dõi boss"},
            {"Elite Hunter", "Theo dõi boss"}
        }
    },
    {
        name = "SEA HUNT",
        icon = "〰",
        items = {
            {"Sea Beast", "Theo dõi sự kiện biển"},
            {"Terrorshark", "Theo dõi sự kiện biển"},
            {"Leviathan", "Theo dõi sự kiện biển"},
            {"Frozen Dimension", "Theo dõi khu vực"},
            {"Ship Raid", "Theo dõi sự kiện"}
        }
    },
    {
        name = "TRÁI ÁC QUỶ",
        icon = "❀",
        items = {
            {"Fruit Finder", "Theo dõi trái xuất hiện"},
            {"Fruit Notifier", "Thông báo trái"},
            {"Fruit Inventory", "Kiểm tra kho trái"},
            {"Fruit Stock", "Theo dõi kho trái"}
        }
    },
    {
        name = "PVP",
        icon = "♡",
        items = {
            {"Bounty Tracker", "Theo dõi bounty"},
            {"Player ESP", "Thông tin người chơi"},
            {"Fruit ESP", "Thông tin trái"},
            {"Chest ESP", "Thông tin rương"},
            {"Combo Practice", "Luyện combo"},
            {"Combo Presets", "Bộ combo mẫu"}
        }
    },
    {
        name = "SERVER HOP",
        icon = "⇄",
        items = {
            {"Boss Hop", "Tùy chọn tìm server"},
            {"Event Hop", "Tùy chọn tìm sự kiện"},
            {"Rejoin Server", "Vào lại server"},
            {"Server Status", "Thông tin server"}
        }
    },
    {
        name = "TIỆN ÍCH",
        icon = "⚙",
        items = {
            {"GIẢM LAG", "Ẩn hiệu ứng hình ảnh chiêu"},
            {"FPS / PING", "Theo dõi hiệu năng"},
            {"ANTI AFK", "Tùy chọn chống đứng yên"},
            {"THÔNG BÁO", "Thông báo trong giao diện"},
            {"ẨN MENU", "Thu nhỏ về nút Femme"}
        }
    }
}

-- Performance mode: hides local visual particle/trail effects.
local lowLag = false
local savedEffects = {}

local function setLowLag(enabled)
    lowLag = enabled
    savedEffects = {}

    if enabled then
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter")
                or obj:IsA("Trail")
                or obj:IsA("Beam")
                or obj:IsA("Fire")
                or obj:IsA("Smoke")
                or obj:IsA("Sparkles") then

                savedEffects[obj] = obj.Enabled
                obj.Enabled = false
            end
        end
        notify("Đã bật chế độ giảm hiệu ứng!")
    else
        for obj, previous in pairs(savedEffects) do
            if obj and obj.Parent then
                obj.Enabled = previous
            end
        end
        savedEffects = {}
        notify("Đã khôi phục hiệu ứng đã thay đổi.")
    end
end

local selectedCategory = 1

local function showCategory(index)
    selectedCategory = index
    local data = categories[index]

    pageTitle.Text = "  " .. data.name
    pageSubtitle.Text = "  FEMME ULTIMATE  •  PINK EDITION"
    clearItems()

    for _, item in ipairs(data.items) do
        addItem(item[1], item[2], function()
            if item[1] == "GIẢM LAG" then
                setLowLag(not lowLag)
            elseif item[1] == "ẨN MENU" then
                main.Visible = false
                floating.Visible = true
            else
                notify(item[1] .. " • Tùy chọn giao diện")
            end
        end)
    end

    for i, child in ipairs(categoryList:GetChildren()) do
        if child:IsA("TextButton") then
            local idx = child:GetAttribute("CategoryIndex")
            tween(child, 0.15, {
                BackgroundColor3 = idx == index
                    and Color3.fromRGB(100, 54, 88)
                    or Pink.PanelLight
            })
        end
    end
end

for index, data in ipairs(categories) do
    local button = create("TextButton", {
        Size = UDim2.new(1, 0, 0, 35),
        BackgroundColor3 = Pink.PanelLight,
        Text = data.icon .. "  " .. data.name,
        TextSize = 9,
        Font = Enum.Font.GothamBold,
        TextColor3 = Pink.White,
        BorderSizePixel = 0,
        AutoButtonColor = false
    }, categoryList)

    button:SetAttribute("CategoryIndex", index)
    corner(button, 9)

    button.Activated:Connect(function()
        showCategory(index)
    end)
end

-- Floating circular Femme button

local floating = create("ImageButton", {
    Name = "FemmeFloatingButton",
    Image = FEMME_IMAGE,
    BackgroundColor3 = Color3.fromRGB(54, 31, 58),
    Size = UDim2.fromOffset(76, 76),
    Position = UDim2.new(1, -100, 0.5, -38),
    Visible = false,
    AutoButtonColor = false,
    ScaleType = Enum.ScaleType.Crop
}, gui)
corner(floating, 100)

create("UIStroke", {
    Color = Pink.Pink,
    Thickness = 2,
    Transparency = 0.15
}, floating)

floating.Activated:Connect(function()
    floating.Visible = false
    main.Visible = true
    main.BackgroundTransparency = 1
    tween(main, 0.25, {BackgroundTransparency = 0})
end)

close.Activated:Connect(function()
    main.Visible = false
    floating.Visible = true
end)

-- Drag main menu

local dragging = false
local dragStart
local startPosition

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- Show menu after loading

task.delay(3.5, function()
    if main.Parent then
        main.Visible = true
        showCategory(1)
    end
end)

notify("FEMME ULTIMATE đã sẵn sàng!")
