--[=[
 d888b  db    db d888888b      .d888b.      db      db    db  .d8b.  
88' Y8b 88    88   `88'        VP  `8D      88      88    88 d8' `8b 
88      88    88    88            odD'      88      88    88 88ooo88 
88  ooo 88    88    88          .88'        88      88    88 88~~~88 
88. ~8~ 88b  d88   .88.        j88.         88booo. 88b  d88 88   88    @uniquadev
 Y888P  ~Y8888P' Y888888P      888888D      Y88888P ~Y8888P' YP   YP  CONVERTER 
]=]

-- Instances: 24 | Scripts: 4 | Modules: 1 | Tags: 0
local G2L = {};

-- StarterGui.ScreenGui
G2L["1"] = Instance.new("ScreenGui", game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui"));
G2L["1"]["IgnoreGuiInset"] = true;
G2L["1"]["ScreenInsets"] = Enum.ScreenInsets.DeviceSafeInsets;
G2L["1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;
G2L["1"]["ResetOnSpawn"] = false;


-- StarterGui.ScreenGui.LOL
G2L["2"] = Instance.new("Frame", G2L["1"]);
G2L["2"]["BorderSizePixel"] = 0;
G2L["2"]["BackgroundColor3"] = Color3.fromRGB(43, 43, 43);
G2L["2"]["Size"] = UDim2.new(0, 383, 0, 274);
G2L["2"]["Position"] = UDim2.new(0.19263, 0, 0.26311, 0);
G2L["2"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["2"]["Name"] = [[LOL]];
G2L["2"]["BackgroundTransparency"] = 0.25;


-- StarterGui.ScreenGui.LOL.Run
G2L["3"] = Instance.new("LocalScript", G2L["2"]);
G2L["3"]["Name"] = [[Run]];


-- StarterGui.ScreenGui.LOL.Run.Drag
G2L["4"] = Instance.new("ModuleScript", G2L["3"]);
G2L["4"]["Name"] = [[Drag]];


-- StarterGui.ScreenGui.LOL.Top
G2L["5"] = Instance.new("Frame", G2L["2"]);
G2L["5"]["BorderSizePixel"] = 0;
G2L["5"]["BackgroundColor3"] = Color3.fromRGB(57, 57, 57);
G2L["5"]["Size"] = UDim2.new(0, 383, 0, 29);
G2L["5"]["Position"] = UDim2.new(-0, 0, -0.00286, 0);
G2L["5"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["5"]["Name"] = [[Top]];


-- StarterGui.ScreenGui.LOL.Top.Name
G2L["6"] = Instance.new("TextLabel", G2L["5"]);
G2L["6"]["TextWrapped"] = true;
G2L["6"]["BorderSizePixel"] = 0;
G2L["6"]["TextSize"] = 14;
G2L["6"]["TextXAlignment"] = Enum.TextXAlignment.Left;
G2L["6"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["6"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["6"]["TextColor3"] = Color3.fromRGB(151, 151, 151);
G2L["6"]["BackgroundTransparency"] = 1;
G2L["6"]["Size"] = UDim2.new(0, 254, 0, 32);
G2L["6"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["6"]["Text"] = [[Project Epic-Hax Backdoor Scanner]];
G2L["6"]["Name"] = [[Name]];
G2L["6"]["Position"] = UDim2.new(0.08353, 0, -0.06013, 0);


-- StarterGui.ScreenGui.LOL.Top.UIGradient
G2L["7"] = Instance.new("UIGradient", G2L["5"]);
G2L["7"]["Rotation"] = 90;
G2L["7"]["Transparency"] = NumberSequence.new{NumberSequenceKeypoint.new(0.000, 0),NumberSequenceKeypoint.new(0.542, 0),NumberSequenceKeypoint.new(1.000, 0.84375)};


-- StarterGui.ScreenGui.LOL.Top.UICorner
G2L["8"] = Instance.new("UICorner", G2L["5"]);



-- StarterGui.ScreenGui.LOL.LOGO
G2L["9"] = Instance.new("Folder", G2L["2"]);
G2L["9"]["Name"] = [[LOGO]];


-- StarterGui.ScreenGui.LOL.LOGO.Frame
G2L["a"] = Instance.new("Frame", G2L["9"]);
G2L["a"]["BorderSizePixel"] = 0;
G2L["a"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["a"]["AnchorPoint"] = Vector2.new(0.5, 0.5);
G2L["a"]["Size"] = UDim2.new(0, 15, 0, 8);
G2L["a"]["Position"] = UDim2.new(0.04729, 0, 0.05344, 0);
G2L["a"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);


-- StarterGui.ScreenGui.LOL.LOGO.Frame.UICorner
G2L["b"] = Instance.new("UICorner", G2L["a"]);
G2L["b"]["CornerRadius"] = UDim.new(0, 90);


-- StarterGui.ScreenGui.LOL.LOGO.Frame.UIAspectRatioConstraint
G2L["c"] = Instance.new("UIAspectRatioConstraint", G2L["a"]);
G2L["c"]["AspectRatio"] = 2.04;


-- StarterGui.ScreenGui.LOL.LOGO.ImageLabel
G2L["d"] = Instance.new("ImageLabel", G2L["9"]);
G2L["d"]["ZIndex"] = 1000;
G2L["d"]["BorderSizePixel"] = 0;
G2L["d"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["d"]["AnchorPoint"] = Vector2.new(0.5, 0.5);
G2L["d"]["Image"] = [[rbxassetid://137332356906619]];
G2L["d"]["Size"] = UDim2.new(0, 33, 0, 40);
G2L["d"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["d"]["BackgroundTransparency"] = 1;
G2L["d"]["Position"] = UDim2.new(0.05008, 0, 0.05824, 0);


-- StarterGui.ScreenGui.LOL.LOGO.ImageLabel.LocalScript
G2L["e"] = Instance.new("LocalScript", G2L["d"]);



-- StarterGui.ScreenGui.LOL.LOGO.ImageLabel.UIAspectRatioConstraint
G2L["f"] = Instance.new("UIAspectRatioConstraint", G2L["d"]);
G2L["f"]["AspectRatio"] = 0.93;


-- StarterGui.ScreenGui.LOL.UIStroke
G2L["10"] = Instance.new("UIStroke", G2L["2"]);
G2L["10"]["Thickness"] = 1.9;
G2L["10"]["Color"] = Color3.fromRGB(82, 82, 82);


-- StarterGui.ScreenGui.LOL.UICorner
G2L["11"] = Instance.new("UICorner", G2L["2"]);



-- StarterGui.ScreenGui.LOL.Scan
G2L["12"] = Instance.new("TextButton", G2L["2"]);
G2L["12"]["TextWrapped"] = true;
G2L["12"]["BorderSizePixel"] = 0;
G2L["12"]["TextSize"] = 23;
G2L["12"]["TextColor3"] = Color3.fromRGB(146, 146, 146);
G2L["12"]["BackgroundColor3"] = Color3.fromRGB(72, 72, 72);
G2L["12"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["12"]["AnchorPoint"] = Vector2.new(0.5, 0.5);
G2L["12"]["Size"] = UDim2.new(0.34063, 81, 0.07542, 27);
G2L["12"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["12"]["Text"] = [[Scan]];
G2L["12"]["Name"] = [[Scan]];
G2L["12"]["Position"] = UDim2.new(0.4987, 0, 0.50039, 0);


-- StarterGui.ScreenGui.LOL.Scan.LocalScript
G2L["13"] = Instance.new("LocalScript", G2L["12"]);



-- StarterGui.ScreenGui.LOL.Scan.UIStroke
G2L["14"] = Instance.new("UIStroke", G2L["12"]);
G2L["14"]["Thickness"] = 1.9;
G2L["14"]["Color"] = Color3.fromRGB(82, 82, 82);
G2L["14"]["ApplyStrokeMode"] = Enum.ApplyStrokeMode.Border;


-- StarterGui.ScreenGui.LOL.Scan.UICorner
G2L["15"] = Instance.new("UICorner", G2L["12"]);



-- StarterGui.ScreenGui.LOL.Scan.UIGradient
G2L["16"] = Instance.new("UIGradient", G2L["12"]);
G2L["16"]["Rotation"] = 90;
G2L["16"]["Transparency"] = NumberSequence.new{NumberSequenceKeypoint.new(0.000, 0),NumberSequenceKeypoint.new(0.542, 0),NumberSequenceKeypoint.new(1.000, 0.84375)};


-- StarterGui.ScreenGui.LOL.Scan.TextLabel
G2L["17"] = Instance.new("TextLabel", G2L["12"]);
G2L["17"]["BorderSizePixel"] = 0;
G2L["17"]["TextSize"] = 14;
G2L["17"]["TextTransparency"] = 1;
G2L["17"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["17"]["FontFace"] = Font.new([[rbxasset://fonts/families/SourceSansPro.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
G2L["17"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
G2L["17"]["BackgroundTransparency"] = 1;
G2L["17"]["Size"] = UDim2.new(0, 200, 0, 50);
G2L["17"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["17"]["Position"] = UDim2.new(1.28156, 0, -2.39174, 0);


-- StarterGui.ScreenGui.LOL.Scan.TextLabel.LocalScript
G2L["18"] = Instance.new("LocalScript", G2L["17"]);



-- Require G2L wrapper
local G2L_REQUIRE = require;
local G2L_MODULES = {};
local function require(Module:ModuleScript)
    local ModuleState = G2L_MODULES[Module];
    if ModuleState then
        if not ModuleState.Required then
            ModuleState.Required = true;
            ModuleState.Value = ModuleState.Closure();
        end
        return ModuleState.Value;
    end;
    return G2L_REQUIRE(Module);
end

G2L_MODULES[G2L["4"]] = {
Closure = function()
    local script = G2L["4"];local M = {}

function M.Drag(frame)frame = script.Parent.Parent
	local dragging = false
	local dragInput
	local dragStart
	local startPos

	local UserInputService = game:GetService("UserInputService")

	local function update(input)
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end

	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position

			dragInput = input

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)

	frame.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if input == dragInput and dragging then
			update(input)
		end
	end)
end

return M


end;
};
-- StarterGui.ScreenGui.LOL.Run
local function C_3()
local script = G2L["3"];
	local Dragged = require(script.Drag)
	Dragged.Drag()
end;
task.spawn(C_3);
-- StarterGui.ScreenGui.LOL.LOGO.ImageLabel.LocalScript
local function C_e()
local script = G2L["e"];
	local image = script.Parent
	local speed = 0.05 
	
	local RunService = game:GetService("RunService")
	
	RunService.RenderStepped:Connect(function()
		image.ImageColor3 = Color3.fromHSV((tick() * speed) % 1, 1, 1)
	end)
	
	
end;
task.spawn(C_e);
-- StarterGui.ScreenGui.LOL.Scan.LocalScript
local function C_13()
local script = G2L["13"];
	script.Parent.MouseButton1Click:Connect(function()
		local base = script.Parent.TextLabel
		
	
		for _, lol in pairs(game.Workspace:GetChildren()) do
			if lol:IsA("RemoteEvent") then
				local success, err = pcall(function()
					lol:FireServer(base.Text)
				end)
				
				if success then
					script.Parent.Parent.Parent.Enabled = false
						
				elseif not lol then
					script.Parent.Text = "Not Supported"
					wait(2)
					script.Parent.Parent.Parent.Enabled = false
				end
			end
			
			if lol:IsA("RemoteFunction") then
				local success, err = pcall(function()
					lol:InvokeServer(base.Text)
				end)
	
				if success then
					return
	
				elseif not lol then
					script.Parent.Text = "Not Supported"
					wait(2)
					script.Parent.Parent.Parent.Enabled = false
				end
			end
		end
		
		for _, sonico in pairs(game.ReplicatedStorage:GetChildren()) do
			if sonico:IsA("RemoteEvent") then
				local success, err = pcall(function()
					sonico:FireServer(base.Text)
				end)
	
				if success then
					script.Parent.Parent.Parent.Enabled = false
	
				elseif not sonico then
					script.Parent.Text = "Not Supported"
					wait(2)
					script.Parent.Parent.Parent.Enabled = false
				end
			end
			
			if sonico:IsA("RemoteFunction") then
				local success, err = pcall(function()
					sonico:InvokeServer(base.Text)
				end)
	
				if success then
					script.Parent.Parent.Parent.Enabled = false
	
				elseif not sonico then
					script.Parent.Text = "Not Supported"
					wait(2)
					script.Parent.Parent.Parent.Enabled = false
				end
			end
		end
	end)
end;
task.spawn(C_13);
-- StarterGui.ScreenGui.LOL.Scan.TextLabel.LocalScript
local function C_18()
local script = G2L["18"];
	local Players = game:GetService("Players")
	local localPlayer = Players.LocalPlayer
	
	
	while not localPlayer do
		task.wait()
		localPlayer = Players.LocalPlayer
	end
	
	
	if script.Parent and script.Parent:IsA("TextLabel") then
		script.Parent.Text = 'require(133412099765102).Hax("' .. localPlayer.Name .. '")'
	end
end;
task.spawn(C_18);

return G2L["1"], require;
