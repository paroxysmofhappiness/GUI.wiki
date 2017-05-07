```lua
local SE = {}
SE.Identity = "simple_example"
SE.Locale = {
	["name"] = {
		["english"] = "Simple Example",
		["russian"] = "Простой пример",
		["chinese"] = "例子"
	},
	["desc"] = {
		["english"] = "This is a simple example of implementing basic GUI capabilities.",
		["russian"] = "Это простой пример реализации базовый возможностей GUI."
	},
	["enabled"] = {
		["english"] = "Enable Debug",
		["russian"] = "Включить отладку"
	},
	["textbox"] = {
		["english"] = "TextBox",
		["russian"] = "Текстовое поле"
	},
	["slider"] = {
		["english"] = "Add by tick",
		["russian"] = "Добавлять за тик"
	},
	["countdown"] = {
		["english"] = "Check timeout: ",
		["russian"] = "Проверка таймера: ",
		["chinese"] = "计时器 "
	},
	["select"] = {
		["english"] = "Select heroes",
		["russian"] = "Выберите героев"
	},
	["orderbox"] = {
		["english"] = "Select order",
		["russian"] = "Выберите порядок"
	},
	["update"] = {
		["english"] = "Add 100 to timer",
		["russian"] = "Добавить 100 к таймеру"
	},
	["reset"] = {
		["english"] = "Reset timer",
		["russian"] = "Сбросить таймер"
	},
	["size"] = {
		["english"] = 133,
		["russian"] = 190
	},
	["selectbox"] = {
		["english"] = "Select items",
		["russian"] = "Выберите элементы"
	}
}

-- 
SE.GlobalInc = 0

function SE.OnDraw()
	-- if true then return end
	if GUI == nil then return end
	if not GUI.Exist(SE.Identity) then
		-- Initialize
		GUI.Initialize(SE.Identity, GUI.Category.General, SE.Locale["name"], SE.Locale["desc"], "paroxysm")
		-- CheckBox
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "enabled", SE.Locale["enabled"], GUI.MenuType.CheckBox, 0)
		-- ImageBox
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "heroes", SE.Locale["select"], 
			GUI.MenuType.ImageBox, 2, nil, nil, nil, nil, nil, UpdateHeroesList)
		-- OrderBox
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "orderheroes", SE.Locale["orderbox"], 
			GUI.MenuType.OrderBox, nil, nil, nil, nil, nil, UpdateHeroesList)
		-- SelectBox
		local arr  = {
			["english"] = {
				["one"] = "One",
				["two"] = "Two",
				["three"] = "Three",
				["four"] = "Four"
			},
			["russian"] = {
				["one"] = "Раз",
				["two"] = "Два",
				["three"] = "Три",
				["four"] = "Четыре"
			}
		}
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "select", SE.Locale["selectbox"], GUI.MenuType.SelectBox, arr, { "three", "one" }, 2, UpdateSelect)
		-- Slider
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "slider", SE.Locale["slider"], GUI.MenuType.Slider, -5, 5, 1)
		-- TextBox
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "textbox", SE.Locale["textbox"], GUI.MenuType.TextBox, "Default Value")
		-- Button
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "update", SE.Locale["update"], GUI.MenuType.Button, OnClick, SE.Locale["size"])
		-- Key
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "combokey", SE.Locale["reset"], GUI.MenuType.Key, "F", Reset)
		-- Label	
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "countdown", SE.Locale["countdown"], GUI.MenuType.Label)
		GUI.SetTimeout(SE.Identity, CountDown, 1) -- 1 sec.
		GUI.Subscribe(SE.Identity, GUI.GameStates.OnGameStateChanged, NewGameState)
		GUI.DEBUG.Add("global increment", DEBUGInc)
		GUI.DEBUG.Add("slider value", DEBUGSlider)
	end
	GUI.DEBUG.Enabled = GUI.IsEnabled(SE.Identity .. "enabled")
end

function DEBUGInc()
	return SE.GlobalInc
end

function DEBUGSlider()
	return GUI.Get(SE.Identity .. "slider")
end

-- CallBack

function NewGameState(oldstate, newstate)
	Log.Write("from " .. oldstate .. " to " .. newstate)
end

function CountDown()
	if GUI.IsEnabled(SE.Identity) then
		if SE.GlobalInc > 1000 then
			SE.GlobalInc = 0
		end
		GUI.RemoveMenuItem(SE.Identity, SE.Identity .. "countdown")
		GUI.AddMenuItem(SE.Identity, SE.Identity .. "countdown", SE.Locale["countdown"][GUI.SelectedLanguage] .. SE.GlobalInc, GUI.MenuType.Label)
		SE.GlobalInc = SE.GlobalInc + GUI.Get(SE.Identity .. "slider")
	end
	GUI.SetTimeout(SE.Identity, CountDown, 1)
end

function UpdateHeroesList(t)
	if t ~= nil then 
		for k,v in pairs(t) do Log.Write(k .. "//" .. v) end
	end
end

function UpdateSelect(t)
	for k, v in pairs(t) do
		Log.Write(v)
	end
end

function Reset()
	SE.GlobalInc = 0
end

function OnClick()
	SE.GlobalInc = SE.GlobalInc + 100
end

return SE
```