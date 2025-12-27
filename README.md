-- Rayfield Loader (OFICIAL)
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

-- Janela
local Window = Rayfield:CreateWindow({
    Name = "Elevador Insano",
    LoadingTitle = "Elevador Insano",
    LoadingSubtitle = "by Levi",
    ConfigurationSaving = {
        Enabled = false
    },
    Discord = {
        Enabled = false
    },
    KeySystem = false
})

-- =========================
-- ABA VIP
-- =========================
local VIPTab = Window:CreateTab("VIP", 4483362458)

VIPTab:CreateButton({
    Name = "Desbloquear Porta VIP",
    Callback = function()
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj.Name == "VIP Door" and obj:IsA("BasePart") then
                obj.CanCollide = false
            end
        end
    end
})

-- =========================
-- ABA ITEMS
-- =========================
local ItemsTab = Window:CreateTab("Items", 4483362458)

-- Função para dar itens
local function GiveItem(itemName)
    local args = {
        itemName
    }

    game:GetService("ReplicatedStorage")
        :WaitForChild("Remotes")
        :WaitForChild("monetization")
        :WaitForChild("giveItem")
        :FireServer(unpack(args))
end

ItemsTab:CreateButton({
    Name = "Conseguir Bloxy",
    Callback = function()
        GiveItem("Bloxy")
    end
})

ItemsTab:CreateButton({
    Name = "Conseguir Ruler",
    Callback = function()
        GiveItem("Ruler")
    end
})

ItemsTab:CreateButton({
    Name = "Conseguir Rádio",
    Callback = function()
        GiveItem("Radio")
    end
})
