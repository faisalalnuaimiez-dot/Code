local Players = game:GetService("Players")
local TextChatService = game:GetService("TextChatService")

local function detectCode(message)
    local lowerMessage = message:lower()

    local startPos = lowerMessage:find("use%s+code%s*:")

    if startPos then
        local codePart = message:sub(startPos)
        local words = {}

        for word in codePart:gmatch("%S+") do
            if word:lower() ~= "use"
                and word:lower() ~= "code:" then
                table.insert(words, word)
            end
        end

        if #words >= 3 then
            local code = table.concat({
                words[1],
                words[2],
                words[3]
            }, " ")

            print("CODE DETECTED: " .. code)
        end
    end
end

TextChatService.MessageReceived:Connect(function(message)
    detectCode(message.Text)
end)

print("Code Detector Started!")
